# Detectando Usuário Adicionado ao Grupo sudo com Wazuh

Laboratório de SOC / Blue Team, segundo caso do meu portfólio. No [primeiro](https://github.com/marcospaulotheodoro/soc-lab-wazuh-ssh-bruteforce) eu vi alguém tentando forçar a porta com brute force SSH. Neste, a ideia é o passo seguinte: **e se a pessoa já entrou e está tentando virar administradora da máquina?**

![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success) ![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14-005571) ![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1098.007-b30000)

> **Ambiente controlado.** Fui eu mesmo que simulei tudo, em máquinas minhas. Nenhum sistema real ou de terceiros foi envolvido.

---

## Ambiente do laboratório

| Máquina | Papel | SO | IP (rede interna) |
|---|---|---|---|
| `server01` | Servidor monitorado (agente Wazuh 4.14.11) | Ubuntu Server 26.04 | `192.168.0.1` |
| `wazuh` | SIEM (manager + indexer + dashboard) | Ubuntu Server 24.04 | `192.168.0.10` |

- É o mesmo lab do primeiro projeto, no VirtualBox, com a rede interna `REDE_SANDBOX`.
- Como montei o Wazuh, e os problemas que apareceram no caminho, está no [LAB-SETUP.md do projeto 1](https://github.com/marcospaulotheodoro/soc-lab-wazuh-ssh-bruteforce/blob/main/LAB-SETUP.md).

---

## 1. O cenário

No Linux, quem está no grupo `sudo` pode fazer praticamente tudo na máquina. É como criar um crachá novo na empresa e, logo depois, dar a ele a chave mestra do prédio.

Um invasor pode fazer isso para continuar com acesso: cria uma conta com nome comum e dá poder de administrador a ela. Escolhi o nome `estagiario` porque é o tipo de conta que passa batido.

## 2. Simulação

Primeiro criei a conta:

```bash
sudo adduser estagiario
```

Conferi com `id` e era um usuário normal, sem nenhum poder especial:

![Antes: conta sem sudo](prints/01-antes.png)

Depois coloquei a conta no grupo `sudo`:

```bash
sudo usermod -aG sudo estagiario
```

Agora aparece `27(sudo)` na lista de grupos. Com um único comando, a conta virou administradora:

![Depois: conta com sudo](prints/02-depois.png)

## 3. Detecção no Wazuh

Fui no painel, pesquisei por `estagiario` e a história estava toda lá:

| Regra | Nível | Descrição |
|---|---|---|
| `5902` | 8 | Novo usuário adicionado ao sistema |
| `5555` | 3 | Senha do usuário alterada |
| `5402` | 3 | Sudo para root executado com sucesso |
| `2947` | **5** | **Usuário adicionado ao grupo sudo** |

![Alertas no Wazuh](prints/03-wazuh-alertas.png)

**O que me chamou a atenção:** criar um usuário comum gerou nível 8, mas dar poder de administrador a ele gerou só nível 5. Se eu olhasse só os alertas mais altos, podia deixar passar justo o mais importante.

Abrindo o alerta 2947:

- **Máquina** (`agent.name`): `server01`
- **Conta afetada** (`data.dstuser`): `estagiario`
- **Grupo** (`data.group`): `sudo`
- **MITRE ATT&CK** marcado pelo Wazuh: T1136 (Create Account)

![Detalhe do alerta](prints/03b-wazuh-detalhe.png)

O alerta 2947 aparece duas vezes, mas a ação foi uma só. O `usermod` grava duas linhas no log, uma para o grupo e outra para o "shadow group", e cada uma virou um alerta.

## 4. Investigação no host (auth.log)

O alerta diz o que aconteceu. Para saber quem fez e de onde, fui direto no log do servidor:

```bash
sudo grep -a estagiario /var/log/auth.log
```

> Na primeira tentativa, o `grep` só respondeu "binary file matches". Com o `-a`, ele trata o arquivo como texto e mostra as linhas. (No print, o `tail` do final deu erro porque digitei `- n` com espaço, mas as linhas apareceram.)

![auth.log](prints/04-authlog.png)

As perguntas que eu quis responder:

- **O que mudou?** A conta `estagiario` entrou no grupo `sudo`.
- **Quem fez?** O usuário `marcos.theodoro` (eu), usando `sudo`.
- **De onde?** Do `tty1`, o console da própria máquina. Ou seja, não foi por acesso remoto.
- **Era esperado?** Aqui sim, era a simulação. Em um caso real, eu procuraria um chamado ou uma mudança aprovada e falaria com o responsável antes de concluir qualquer coisa.

## 5. Contenção

Tirei a conta do grupo `sudo` e bloqueei a senha:

```bash
sudo gpasswd -d estagiario sudo
sudo usermod -L estagiario
```

Depois conferi: no `id` o grupo `sudo` sumiu, e o `passwd -S` mostra `L`, de senha bloqueada (locked).

![Contenção](prints/05-contencao.png)

Não apaguei a conta de propósito, porque em um incidente ela também é evidência.

**Um limite disso:** bloquear a senha não derruba uma sessão que já esteja aberta nem impede a entrada por chave SSH. Em um caso real, eu olharia essas duas coisas também.

---

## Linha do tempo do incidente (horário de Brasília)

O log do servidor está em UTC, então são 3 horas a menos aqui.

| Horário | Fonte | Evento |
|---|---|---|
| 17:05:14 | server01 | Conta `estagiario` criada |
| 17:05:14 | Wazuh | Alerta 5902 (nível 8) |
| 17:05:22 | server01 | Senha definida |
| 17:07:33 | server01 | Conta adicionada ao grupo `sudo` |
| 17:07:35 | Wazuh | Alerta 2947 (nível 5) |
| (contenção) | server01 | Conta fora do `sudo` e senha bloqueada |

Da criação da conta até ela virar administradora foram **2 minutos e 19 segundos**.

## O que aprendi

- **O nível do alerta não conta a história toda.** O evento mais perigoso daqui não foi o de nível mais alto.
- **A sequência vale mais que o alerta sozinho.** Criar conta é normal, dar sudo também pode ser. Os dois em pouco mais de 2 minutos já merecem uma olhada.
- **O Wazuh mostra o que aconteceu, e o log ajuda a explicar.** Foi no `auth.log` que achei quem fez e de onde.
- **Fuso horário confunde.** O painel mostra o horário de Brasília e o servidor grava em UTC. Sem converter, a linha do tempo não fecha.

## Recomendações de hardening

- Revisar de tempos em tempos quem está no grupo `sudo` (`getent group sudo`).
- Dar sudo só a quem precisa e, se possível, só para os comandos necessários.
- Exigir chamado ou aprovação para criar conta de administrador.

## Mapeamento MITRE ATT&CK

| Tática | Técnica | Onde apareceu |
|---|---|---|
| Persistence | T1136.001 — Create Account: Local Account | Criação da conta, alerta 5902 |
| Persistence / Privilege Escalation | T1098.007 — Account Manipulation: Additional Local or Domain Groups | Entrada no grupo `sudo`, alerta 2947 |

O Wazuh marcou o 2947 como T1136. Para a entrada no grupo, achei a T1098.007 mais certeira, por isso coloquei as duas.

## Próximos passos

- Criar uma **regra customizada** para aumentar o nível do alerta 2947 (ainda não fiz).
- Testar uma regra que junte "conta criada" e "entrou no sudo" em um alerta só.
- Próximo caso: vigiar uma pasta sensível com o monitoramento de arquivos (FIM) do Wazuh.
