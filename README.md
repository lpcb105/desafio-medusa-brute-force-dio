# 🛡️ Estudo Técnico: Ataques de Força Bruta e Password Spraying com Medusa e Kali Linux

![Badge Status](https://shields.io)
![Badge Security](https://shields.io)
![Badge Tools](https://shields.io)

> **⚠️ Aviso Legal (Disclaimer):** Este material tem caráter estritamente educacional e documenta a arquitetura, sintaxe e contramedidas relacionadas a auditorias de credenciais em ambientes controlados. Nunca execute testes de intrusão sem autorização formal e explícita.

---

## 📋 Sobre o Projeto

Este repositório apresenta a documentação técnica e o estudo prático da metodologia de **Ataques de Força Bruta (Brute Force)** e **Password Spraying** utilizando a ferramenta **Medusa** no **Kali Linux**. 

O projeto detalha o planejamento de um laboratório virtualizado (baseado em **Metasploitable 2** e **DVWA**), a sintaxe dos comandos para auditoria nos protocolos **FTP**, **HTTP (Web)** e **SMB**, além de um plano completo de mitigação e defesa.

### 📁 Estrutura do Repositório
```text
├── wordlists/
│   ├── users.txt       # Lista de usuários alvo para enumeração e testes
│   └── passwords.txt   # Lista de senhas comuns e padrões vulneráveis
└── README.md           # Documentação técnica e guia de implementação
```

---

## 🏗️ Arquitetura do Ambiente Planejado

Para garantir o isolamento completo do tráfego de rede durante testes ofensivos, a arquitetura baseia-se em uma rede interna (*Host-Only*) no VirtualBox:

* **Rede Virtual:** Host-Only Network (`192.168.56.0/24`) com DHCP habilitado.
* **Máquina Atacante (Kali Linux):** `192.168.56.102` — Responsável pelo reconhecimento e disparo das requisições paralelas.
* **Máquina Alvo (Metasploitable 2):** `192.168.56.101` — Sistema intencionalmente vulnerável hospedando serviços legados e a aplicação web DVWA.

---

## 🔍 Fase 1: Reconhecimento e Mapeamento (Nmap)

O primeiro passo de qualquer auditoria consiste em identificar quais portas estão abertas e quais serviços estão escutando no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

* **`-sV`:** Enumera as versões exatas dos serviços ativos.
* **`-p`:** Direciona a varredura para as portas críticas deste estudo:
  * `21/tcp` (FTP - *vsftpd 2.3.4*)
  * `80/tcp` (HTTP - *Apache / DVWA*)
  * `139/tcp` e `445/tcp` (SMB - *Samba*)

---

## ⚔️ Fase 2: Metodologia e Comandos de Auditoria (Medusa)

O **Medusa** destaca-se pela velocidade e modularidade, permitindo testar múltiplas combinações simultaneamente através de *threads* paralelas.

### 1. Força Bruta no Protocolo FTP
O protocolo FTP transmite credenciais em texto claro e, por padrão, não possui bloqueio nativo contra tentativas sucessivas.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4
```

* **Análise dos Parâmetros:**
  * `-h`: IP do host alvo.
  * `-U` / `-P`: Caminho para as wordlists de usuários e senhas.
  * `-M ftp`: Define o módulo correspondente ao serviço FTP.
  * `-t 4`: Executa 4 tentativas simultâneas (*threads*).
* **Validação:** Após identificar a credencial (`msfadmin:msfadmin`), a validação ocorre via cliente nativo (`ftp 192.168.56.101`).

---

### 2. Automação em Formulário Web (DVWA)
Diferente de serviços de rede, formulários HTTP retornam o código de status `200 OK` mesmo quando o login falha. Para evitar **falsos-positivos**, é obrigatório mapear a resposta HTML da aplicação.

```bash
medusa -h 192.168.56.101 -u admin -P wordlists/passwords.txt -M http \
-m DIR:/dvwa/login.php \
-m FORM:username,password \
-m DENY-SIGNAL:"Login failed" \
-m FORM-DATA:post
```

* **Análise dos Parâmetros:**
  * `-m DIR`: Caminho exato da página de login.
  * `-m FORM`: Nomes dos campos (`input name`) no código-fonte HTML.
  * `-m DENY-SIGNAL`: String de texto exibida pela página quando o acesso é negado, permitindo ao Medusa descartar tentativas falhas com precisão.
* **Limitações em Ambientes Modernos:** Aplicações atuais mitigam esse ataque utilizando **Tokens Anti-CSRF** dinâmicos a cada requisição, **CAPTCHAs** e bloqueios por **WAF (Web Application Firewall)**.

---

### 3. Enumeração e Password Spraying no SMB
Em ambientes corporativos (como Active Directory), testar dezenas de senhas em um único usuário bloqueia a conta rapidamente. A técnica de **Password Spraying** inverte a lógica: testa **uma única senha comum** contra **vários usuários**.

1. **Enumeração prévia de usuários válidos:**
   ```bash
   enum4linux -U 192.168.56.101
   ```
2. **Execução do Password Spraying:**
   ```bash
   medusa -h 192.168.56.101 -U wordlists/users.txt -p msfadmin -M smbnt
   ```
   *(Nota: O parâmetro `-p` minúsculo define uma senha única, enquanto `-U` maiúsculo lê a lista completa de usuários).*
3. **Validação de Compartilhamentos:**
   ```bash
   smbclient -L //192.168.56.101 -U msfadmin
   ```

---

## 🛡️ Fase 3: Plano de Mitigação e Defesa

Para proteger infraestruturas reais contra os vetores analisados, recomendam-se as seguintes camadas de segurança:

| Camada / Protocolo | Vulnerabilidade Explorada | Medida de Mitigação Recomendada |
| :--- | :--- | :--- |
| **Política de Senhas** | Uso de credenciais padrão ou previsíveis (`msfadmin`, `123456`). | Exigir senhas longas (12+ caracteres) e bloquear palavras-chave presentes em listas de vazamentos conhecidos. |
| **Controle de Acesso** | Tentativas ilimitadas de autenticação automatizada. | Implementar **Account Lockout** (bloqueio temporário após 5 falhas) e **Rate Limiting** nas requisições. |
| **Autenticação** | Dependência exclusiva de usuário e senha. | Habilitar **MFA (Autenticação Multifator)** em todos os serviços externos, VPNs e painéis administrativos. |
| **Serviços de Rede** | Exposição de protocolos legados ou inseguros (FTP / SMBv1). | Substituir FTP por **SFTP/FTPS**, desativar o SMBv1 e restringir o acesso ao SMB apenas via Firewall interno. |
| **Monitoramento** | Falta de visibilidade sobre varreduras e falhas de login. | Utilizar ferramentas como **Fail2Ban** para banir IPs ofensores automaticamente e enviar logs para um **SIEM**. |

---

## 🧠 Conclusão e Aprendizados

O estudo demonstra que ataques baseados em credenciais continuam sendo um dos vetores mais eficientes em incidentes reais. Mesmo com o avanço da Inteligência Artificial na detecção de anomalias e a popularização do MFA, compreender o funcionamento interno de ferramentas como o **Medusa** permite ao profissional de segurança identificar sistemas legados mal configurados, ajustar regras de detecção (como evitar falsos-positivos em aplicações web) e construir defesas resilientes.

---

## 👨‍💻 Autor

* **GitHub:** [@lpcb105](https://github.com)
