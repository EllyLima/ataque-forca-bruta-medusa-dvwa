# Simulação de Ataque de Brute Force de Senhas com Medusa e Kali Linux

Laboratório prático de cibersegurança realizado em ambiente virtualizado isolado utilizando **Kali Linux** como máquina atacante e **Metasploitable 2** (`192.168.56.101`) como alvo.

## Ambiente e Ferramentas
- **Atacante:** Kali Linux
- **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Ferramentas:** `ping`, `nmap`, `medusa`, `ftp`, `smbclient`, Firefox (DevTools / Network) e DVWA

## Etapas Executadas

### 1. Reconhecimento e Enumeração de Serviços
Verificação de conectividade e enumeração de portas e serviços ativos no alvo (`ftp`, `ssh`, `http`, `netbios-ssn` / SMB).

![Reconhecimento com ping e nmap](01-ping-nmap.png)

### 2. Força Bruta em FTP e Validação de Acesso
Criação das listas `users.txt` e `pass.txt`, execução do `medusa` no serviço FTP e confirmação de acesso autenticado com `ftp` e enumeração de compartilhamentos com `smbclient`.

![Força bruta com Medusa no FTP](02-medusa-bruteforce.png)
![Acesso validado via FTP](03-acesso-via-ftp.png)
![Validação de compartilhamentos com smbclient](04-smbclient-validacao.png)

### 3. Análise de Requisições no DVWA (Aba Network)
Acesso à interface do DVWA via `http://192.168.56.101/dvwa/login.php` e inspeção das requisições HTTP (`POST` e `GET`) na aba **Network** das ferramentas do desenvolvedor.

![DVWA com aba Network preparada](05-dvwa-network-login.png)
![Resposta HTTP registrada na aba Network](06-dvwa-network-resposta.png)

### 4. Força Bruta HTTP e Acesso ao Painel do DVWA
Execução do `medusa` contra o alvo e acesso autenticado à aplicação web do DVWA.

![Resultado do Medusa contra o alvo](07-medusa-dvwa-resultado.png)
![Acesso autenticado no DVWA](08-dvwa-login-sucesso.png)

## Aviso Ético
Atividade executada exclusivamente em ambiente de laboratório local e controlado para fins educacionais.
