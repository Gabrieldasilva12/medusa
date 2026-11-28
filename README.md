# medusa
Relatório prático de Ethical Hacking (DIO) sobre auditoria de credenciais SMB com Kali Linux e Medusa.
# trabalho
Relatório prático de Ethical Hacking (DIO) sobre auditoria de credenciais SMB com Kali Linux e Medusa.
[trabalho-final.docx](https://github.com/user-attachments/files/35554067/trabalho-final.docx)
# Análise de Credenciais SMB com Kali Linux e Medusa

Desafio prático de **Ethical Hacking** desenvolvido durante o bootcamp de Cibersegurança da **DIO**.

## Objetivo
Estudar como credenciais fracas podem expor compartilhamentos de arquivos em redes corporativas utilizando um ambiente virtual isolado com **Kali Linux** (máquina de auditoria) e **Metasploitable 2** (alvo vulnerável), explorando o protocolo SMB com as ferramentas **Medusa** e **smbclient**.

## Ambiente do Laboratório
* **Host:** Windows 10 + VirtualBox 7.2.22
* **Atacante / Auditoria:** Kali Linux (`192.168.10.20/24`)
* **Alvo:** Metasploitable 2 (`192.168.10.10/24`)

## Principais Tópicos Abordados
* Preparação de rede isolada e reconhecimento com `ip addr`, `ifconfig` e `ping`.
* Criação de wordlists controladas de usuários e senhas.
* Procedimento demonstrativo de auditoria SMB com `medusa` e validação com `smbclient`.
* Análise de limitações técnicas, falsos positivos e medidas de mitigação (senhas fortes, bloqueio de tentativas, desativação de SMBv1 e MFA).
* O documento completo com todas as seções detalhadas está disponível neste repositório no arquivo [`trabalho-final.docx`](./trabalho-final.docx).
