# Especificação de Segurança: Fluxo de Autenticação (`POST /api/login`)

## 1. Contexto e Objetivo
Esta especificação define os requisitos obrigatórios de segurança e os critérios de aceite para o endpoint de autenticação da aplicação. O objetivo é prevenir falhas clássicas introduzidas por desenvolvimento rápido ou geração assistida por IA (*Vibe Coding*), alinhando o comportamento do sistema ao **OWASP Top 10** (especialmente *A07: Identification and Authentication Failures* e *A04: Insecure Design*).

---

## 2. Requisitos Funcionais de Segurança (RF-SEC)

### RF-SEC-01: Prevenção de Enumeração de Usuários
* **Regra:** O sistema não deve revelar, direta ou indiretamente, se um identificador (e-mail, CPF ou username) existe na base de dados.
* **Comportamento esperado:**
  * Usuário inexistente e senha incorreta devem retornar exatamente o mesmo status HTTP (`401 Unauthorized`), o mesmo payload de erro (`{"error": "Credenciais inválidas"}`) e tempo de resposta equivalente.

### RF-SEC-02: Proteção contra Força Bruta e Password Spraying
* **Regra:** O endpoint de login deve aplicar controle de taxa (*Rate Limiting*) em duas dimensões:
  1. **Por origem (IP):** Máximo de 10 tentativas por minuto por IP.
  2. **Por identificador (Conta):** Máximo de 5 falhas consecutivas para o mesmo usuário em uma janela de 10 minutos, aplicando bloqueio temporário ou *backoff* exponencial.
* **Comportamento esperado:** Ao atingir o limite, a API deve responder com `429 Too Many Requests` e cabeçalho `Retry-After`, sem derrubar a disponibilidade geral da aplicação.

### RF-SEC-03: Política de Credenciais e Armazenamento
* **Regra:** Senhas devem respeitar complexidade mínima (mínimo de 10 caracteres, bloqueio de senhas comuns/vazadas de wordlist padrão) e ser armazenadas exclusivamente com algoritmo de hash resistente a GPU/força bruta (`Argon2id` ou `bcrypt` com custo adequado).
* **Proibição:** Nunca armazenar senhas em texto puro, MD5, SHA-1 ou SHA-256 simples sem salt/key-stretching.

### RF-SEC-04: Auditoria e Observabilidade Segura
* **Regra:** Toda tentativa de autenticação (sucesso ou falha) e todo acionamento de bloqueio/rate limit devem gerar log estruturado contendo `timestamp`, `event_type`, `source_ip`, `user_identifier` (mascarado/normalizado) e `status`.
* **Proibição:** Nunca registrar a senha enviada (nem mesmo em falhas de validação) ou tokens de sessão nos logs.

---

## 3. Critérios de Aceite (BDD / Verificação)

* **Cenário 1 — Enumeração bloqueada:**
  * **Dado** um usuário cadastrado `admin@lab.local` e um inexistente `fantasma@lab.local`
  * **Quando** ambos recebem uma requisição de login com senha inválida
  * **Então** o status HTTP, o corpo JSON e os headers de resposta devem ser idênticos.

* **Cenário 2 — Mitigação de Força Bruta / Password Spraying (Teste com Medusa):**
  * **Dado** uma sequência automatizada de 20 tentativas de login via Medusa contra um ou múltiplos usuários
  * **Quando** o limite de taxa configurado for ultrapassado
  * **Então** as requisições excedentes devem ser rejeitadas com `429 Too Many Requests` antes de validar credenciais no banco.

* **Cenário 3 — Higiene de Logs:**
  * **Dado** uma tentativa de login com falha
  * **Quando** o evento for gravado no log da aplicação
  * **Então** o registro deve identificar o IP e o motivo genérico da falha, sem conter a senha submetida em texto claro.
