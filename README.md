# Simulação de um Ataque de Brute Force
Vídeo aulas práticas e teóricas de Cibersegurança utilizando Kali Linux e Medusa, simulando ataques de força bruta em ambiente controlado para estudar vulnerabilidades e medidas de proteção.

## 1. Introdução

Este desafio faz parte do Bootcamp Santander Cibersegurança do Zero à Prática, da DIO.

O objetivo foi entender, na prática, como funcionam ataques de força bruta e quais estratégias ajudam a proteger contas e serviços contra tentativas de acesso indevido.

## 2. Ferramentas utilizadas

- Kali Linux
- Metasploitable 2
- VirtualBox
- Nmap
- Medusa
- smbclient
- DVWA
- Enum4linux

Ferramentas complementares estudadas:
- Hydra.
- John the Ripper.
- WPScan.
- Patator.

## 3. Preparação do ambiente

Durante o aprendizado foram utilizadas duas máquinas virtuais:

- Kali Linux: usada para realizar os testes.
- Metasploitable 2: máquina vulnerável usada como alvo.

As duas máquinas ficaram em uma rede isolada garantindo segurança e evitando qualquer impacto na rede externa.

## 4. Reconhecimento com Ping, Nmap e Enum4linux

Primeiro, verificamos se existe comunicação entre as máquinas virtuais.

```bash
ping -c 3 IP_DO_ALVO
```

O comando envia 3 pacotes para verificar se a máquina de destino responde.

Em seguida, usamos o Nmap para verificar portas abertas e identificar serviços na máquina de teste.

```bash
nmap -sV -p 21,22,80,139,445 IP_DO_ALVO
```

Portas verificadas:
- 21: FTP
- 22: SSH
- 80: HTTP
- 139 e 445: SMB

O Enum4linux ajuda a coletar informações sobre serviços SMB, como usuários e compartilhamentos disponíveis.

```bash
enum4linux -a IP_DO_ALVO | tee enum4_output.txt
```

## 5. Criação de wordlists

Wordlists são arquivos com possíveis nomes de usuários e senhas.

Neste projeto, criei com o comando echo os arquivos:
- `users.txt`: lista de usuários.
- `pass.txt`: lista de senhas.

## 6. Testes com Medusa

A ferramenta Medusa foi usada para testar a segurança de senhas em serviços de rede.

Opção que informa o endereço do alvo:

```bash
medusa -h
```

Exemplo de teste em FTP:

```bash
medusa -h IP_DO_ALVO -U users.txt -P pass.txt -M ftp -t 6
```

Teste de Password Spraying em SMB:

```bash
medusa -h IP_DO_ALVO -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Nesse comando:

-U: arquivo com usuários.

-P: arquivo com senhas.

-M smbnt: módulo de autenticação SMB.

-t 2: quantidade de tentativas paralelas por host.

-T 50: quantidade máxima de hosts testados em paralelo.

## 7. Testes com DVWA e SMB

No DVWA, explorei como formulários de login respondem a tentativas automatizadas e como o servidor retorna erros ou confirmações.

No SMB, usei o smbclient para testar acessos e verificar como senhas fracas podem comprometer compartilhamentos.

## 8. Como se proteger

- Usar senhas fortes.
- Ativar autenticação em duas etapas quando disponível.
- Limitar tentativas de login.
- Monitorar acessos suspeitos.
- Desativar serviços que não são utilizados.
- Permitir acesso SMB somente a usuários autorizados.

## 9. Conclusão

Com este projeto, aprendemos como funcionam os testes de força bruta, identificar riscos e conhecer formas de proteger sistemas.
