# Pickle Rick — TryHackMe Walkthrough


## Visão Geral

A room **Pickle Rick** é uma máquina introdutória que reforça um fluxo muito comum em cenários de pentest e laboratórios ofensivos:

1. **Reconhecimento inicial**
2. **Enumeração web**
3. **Descoberta de credenciais expostas**
4. **Acesso autenticado**
5. **Execução remota de comandos**
6. **Escalação de privilégio por má configuração**
7. **Coleta dos artefatos/flags**


---

## Objetivo

Obter os três “ingredients” escondidos no host explorando falhas de configuração e exposição indevida de informações.

---

## Escopo Técnico

### Serviços identificados
- **22/tcp** — SSH
- **80/tcp** — HTTP (Apache 2.4.41)

### Vetor principal utilizado
- **Aplicação web**

### Tipos de fraquezas exploradas neste fluxo
- **Configuration mishandling / misconfiguration**
- **Password exposure / unsecured credentials**
- **Authenticated remote command execution**
- **Privilege escalation via sudo misconfiguration**

---

# 1. Reconhecimento Inicial

## Comando executado

```bash
nmap -sV -Pn -sC -p 80,22 <IP>
```

## Por que essa ferramenta foi usada

O **Nmap** foi utilizado para realizar a enumeração inicial do host e responder perguntas básicas:

- Quais portas estão abertas?
- Quais serviços estão rodando?
- Qual superfície de ataque vale investigar primeiro?
- Existe aplicação web exposta?

## O que cada parâmetro faz

- `-sV` → detecta versões dos serviços
- `-Pn` → assume que o host está ativo, sem depender de ping
- `-sC` → executa scripts padrão do NSE
- `-p 80,22` → limita o scan às portas 80 e 22

## Resultado observado

- **22/tcp open** → SSH
- **80/tcp open** → Apache HTTP Server 2.4.41
- O título da página retornava algo como: **Rick is sup4r cool**

## Leitura técnica

Nesse momento, o SSH foi apenas identificado, mas o **vetor web** se mostrou mais promissor para continuidade, já que a página apresentava pistas e provavelmente esconderia artefatos úteis.

## MITRE ATT&CK relacionado

### T1595 — Active Scanning
Uso de varredura ativa para coletar informações do alvo.

### T1046 — Network Service Discovery
Descoberta de serviços de rede expostos, incluindo portas e serviços que possam ser exploráveis.

---

# 2. Enumeração Web

Após identificar a porta 80, a próxima etapa foi enumerar manualmente e com wordlist o conteúdo da aplicação.

---

## 2.1 Inspeção do código-fonte

### Ação realizada

Na página inicial, foi feita inspeção do source code via navegador:

```text
Ctrl + U
```

## Por que isso foi usado

Inspecionar o código-fonte é uma técnica simples, mas muito útil para encontrar:

- comentários esquecidos
- usernames hardcoded
- endpoints ocultos
- pistas em HTML/JS
- lógica ou informações deixadas no front-end

## Resultado

A página fornecia contexto adicional e reforçava que a enumeração manual era o melhor próximo passo antes de qualquer tentativa mais agressiva.

## Ferramenta / Técnica usada
- Navegador
- Inspeção manual do HTML

## Valor técnico
Essa etapa mostra que **nem toda enumeração depende de ferramenta pesada**. Muitas vezes, informações sensíveis estão expostas diretamente no cliente.

---

## 2.2 Descoberta de diretórios e arquivos

### Técnica utilizada

Foi realizada enumeração de conteúdo web com ferramenta do tipo brute-force de diretórios, como:

```bash
gobuster dir -u http://<IP>/ -w <wordlist>
```

ou alternativa equivalente como `dirb`.

## Por que essa ferramenta foi usada

Ferramentas como **Gobuster** são úteis para identificar:

- diretórios escondidos
- painéis administrativos
- páginas de login
- arquivos esquecidos
- artefatos expostos indevidamente

## Resultado encontrado

Durante a enumeração, foi identificado o arquivo:

```text
/robots.txt
```

Esse arquivo continha informação sensível útil para o próximo passo.

## Leitura técnica

O `robots.txt` deveria servir apenas como orientação para crawlers, não como local de armazenamento de segredos. Quando um artefato assim expõe informação útil de autenticação, isso configura um caso claro de **exposição indevida de credenciais/informação sensível**.

## MITRE ATT&CK relacionado

### T1595.003 — Wordlist Scanning
Uso de wordlists para identificar caminhos, arquivos e endpoints expostos.

### T1552.001 — Unsecured Credentials: Credentials In Files
Credenciais ou segredos armazenados de forma insegura em arquivos acessíveis.

---

# 3. Descoberta de Credenciais e Acesso ao Painel

## Recurso encontrado

Foi identificada a página de autenticação:

```text
http://<IP>/login.php
```

## Credenciais utilizadas

- **Usuário:** `R1ckRul3s`
- **Senha:** obtida a partir do `robots.txt`

## Observação sobre brute force

Tentativas com ferramentas como **Hydra** podem gerar falsos positivos quando a aplicação não possui uma string de falha bem definida ou quando a resposta HTTP não diferencia corretamente sucesso e erro.

Neste caso, o caminho correto foi **enumeração + leitura do ambiente**, e não brute force real.

## Por que isso é importante

Essa etapa demonstra um ponto clássico em segurança ofensiva e defensiva:

> muitas vezes o problema não é uma senha fraca descoberta por força bruta, mas sim uma senha válida **exposta por erro operacional**.

## MITRE ATT&CK relacionado

### T1552.001 — Credentials In Files
A senha estava essencialmente exposta em um arquivo acessível.

### T1078 — Valid Accounts
Após obter credenciais legítimas, foi feito uso de uma conta válida para obter acesso à aplicação.

---

# 4. Execução de Comandos no Painel

Depois do login, o acesso ao **Command Panel** permitiu interação com o sistema operacional.

## Contexto

O painel executava comandos no backend com o contexto do usuário do servidor web, normalmente:

```text
www-data
```

## Enumeração inicial

```bash
ls -la
```

## Resultado

Foi identificado um arquivo `.txt` na raiz web, em algo equivalente a:

```text
/var/www/html/
```

Leitura com:

```bash
cat <arquivo>
```
porém, cat nessa situação estava bloqueado.

então, utilizei:

```bash
less <arquivo>
```

permitiu recuperar a **primeira flag**.

## Por que isso funcionou

O painel administrativo fornecia uma capacidade efetiva de **execução remota de comandos autenticada**, permitindo ao usuário autenticado interagir diretamente com o sistema.

## Vulnerabilidade explorada aqui

- **Remote Command Execution (RCE)** no contexto da aplicação
- **Funcionalidade perigosa exposta sem controles adequados**
- **Quebra do princípio do menor privilégio**

## MITRE ATT&CK relacionado

### T1190 — Exploit Public-Facing Application
Exploração de uma aplicação exposta publicamente para conseguir acesso/execução.

### T1059.004 — Command and Scripting Interpreter: Unix Shell
Execução de comandos em shell Unix/Linux através da aplicação.

> Observação: mesmo quando o acesso ao painel depende de login, o problema de segurança continua sendo severo se a funcionalidade permite execução arbitrária de comandos no sistema.

---

# 5. Enumeração Local após RCE

Com execução de comandos disponível, a próxima etapa foi expandir a enumeração para o sistema de arquivos.

## Comandos utilizados

```bash
ls -la /home
ls -la /home/rick
```

## Resultado

Foi possível localizar o arquivo da **segunda flag**, em algo como:

```text
/home/rick/second_ingredient.txt
```

Leitura:

```bash
cat /home/rick/second_ingredient.txt
```

## Por que essa etapa importa

Depois que um atacante obtém execução de comandos, a prioridade normalmente passa a ser:

- identificar usuários locais
- mapear permissões
- localizar segredos
- verificar vetores de privilege escalation
- coletar arquivos interessantes

## MITRE ATT&CK relacionado

### T1083 — File and Directory Discovery
Descoberta de diretórios e arquivos relevantes no sistema comprometido.

### T1059.004 — Unix Shell
Os comandos foram executados via shell no host comprometido.

---

# 6. Privilege Escalation

A etapa decisiva foi verificar privilégios sudo disponíveis para o usuário que executava o painel.

## Comando utilizado

```bash
sudo -l
```

## Resultado

Foi identificado que o usuário corrente (`www-data`) podia executar comandos como root sem senha, em um cenário equivalente a:

```text
NOPASSWD: ALL
```

## Interpretação

Isso significa que o usuário de serviço do servidor web possuía **capacidade total de elevação para root**, o que representa uma falha grave de hardening.

## Exploração

Enumeração do diretório root:

```bash
sudo ls -la /root
```

Leitura do arquivo final:

```bash
sudo less /root/3rd.txt
```

ou

```bash
sudo cat /root/3rd.txt
```

Isso permitiu recuperar a **terceira flag**.

## Vulnerabilidade explorada

- **Sudo misconfiguration**
- **Excesso de privilégio concedido a conta de serviço**
- **Violação severa do princípio do menor privilégio**

## MITRE ATT&CK relacionado

### T1548.003 — Abuse Elevation Control Mechanism: Sudo and Sudo Caching
Uso indevido de permissões sudo/sudoers para elevação de privilégio.

---

# 7. Resumo do Fluxo de Exploração

## Caminho seguido

1. **Nmap** para identificar serviços expostos
2. Enumeração manual da aplicação
3. Descoberta de **robots.txt**
4. Obtenção de credenciais expostas
5. Login em `/login.php`
6. Uso do **Command Panel** para enumeração local
7. Recuperação da primeira flag no web root
8. Enumeração de `/home/rick`
9. Recuperação da segunda flag
10. `sudo -l` para análise de privilégios
11. Elevação para root via **sudo misconfigured**
12. Recuperação da terceira flag em `/root`

---

# 8. Mapeamento Ferramentas → Finalidade → Resultado

| Ferramenta / Técnica | Finalidade | Resultado prático |
|---|---|---|
| Nmap | Descobrir portas e serviços | Identificação de SSH e HTTP |
| Browser / View Source | Enumeração passiva | Pistas úteis no código-fonte |
| Gobuster / Dirb | Enumeração de diretórios/arquivos | Descoberta de `robots.txt` e superfície web relevante |
| Credenciais expostas | Acesso autenticado | Login bem-sucedido no painel |
| Command Panel | Execução remota de comandos | Enumeração do host como `www-data` |
| `ls`, `cat`, `less` | Enumeração local e leitura de arquivos | Coleta da 1ª e 2ª flag |
| `sudo -l` | Verificar privilégios sudo | Descoberta de elevação para root |
| `sudo cat` / `sudo less` | Acesso privilegiado | Coleta da 3ª flag |

---

# 9. Mapeamento das Falhas Exploradas

## 1. Exposição de informação sensível
Credencial armazenada em local acessível (`robots.txt`).

### Impacto
Permitiu autenticação sem necessidade de exploração complexa.

---

## 2. Funcionalidade insegura no painel
O painel permitia execução de comandos no sistema operacional.

### Impacto
Comprometimento do host no contexto do usuário do servidor web.

---

## 3. Privilégios excessivos via sudo
A conta de serviço possuía capacidade de executar qualquer comando como root sem senha.

### Impacto
Comprometimento total do sistema.

---

# 10. MITRE ATT&CK — Mapeamento Consolidado

| Etapa | Técnica ATT&CK | Descrição |
|---|---|---|
| Reconhecimento com Nmap | **T1595** | Active Scanning |
| Enumeração de serviços | **T1046** | Network Service Discovery |
| Descoberta de caminhos com wordlist | **T1595.003** | Wordlist Scanning |
| Senha exposta em arquivo | **T1552.001** | Credentials In Files |
| Uso das credenciais obtidas | **T1078** | Valid Accounts |
| Abuso da aplicação web | **T1190** | Exploit Public-Facing Application |
| Execução de comandos Linux | **T1059.004** | Unix Shell |
| Enumeração de arquivos locais | **T1083** | File and Directory Discovery |
| Elevação via sudo | **T1548.003** | Sudo and Sudo Caching |

---

# 11. Lições de Segurança

## Para Blue Team / Hardening

- Nunca armazenar credenciais em arquivos públicos ou previsíveis
- `robots.txt` não deve conter informação sensível
- Painéis administrativos não devem expor execução arbitrária de comandos
- Contas de serviço web não devem possuir permissões amplas
- Revisar regularmente regras do `sudoers`
- Aplicar **princípio do menor privilégio**
- Restringir interfaces administrativas e registrar auditoria de uso

---

# 12. Conclusão

A exploração dessa room não dependeu de exploit complexo nem de malware.  
O comprometimento aconteceu por uma cadeia simples, mas muito realista:

- **enumeração correta**
- **credenciais expostas**
- **funcionalidade insegura**
- **má configuração de privilégios**

Esse tipo de fluxo reforça uma lição importante:

> em muitos ambientes, o maior risco não está em uma falha “sofisticada”, mas em **erros operacionais básicos**, permissões mal definidas e exposição indevida de informação.

---

# 13. Referências Técnicas

- TryHackMe — [Pickle Rick](tryhackme.com/room/picklerick)
- [MITRE ATT&CK](attack.mitre.org)
- [Nmap](https://nmap.org/)
- [Gobuster](github.com/OJ/gobuster)
