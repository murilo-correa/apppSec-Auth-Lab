# AppSec Auth Lab: Simulação de Força Bruta, Password Spraying e Mitigação com SDD

Projeto prático desenvolvido no contexto do bootcamp **Cibersegurança do Zero à Prática (DIO + Santander)**, adaptando o desafio de auditoria de autenticação e força bruta com **Kali Linux** e **Medusa** para um estudo aplicado de **AppSec**, **Engenharia de Software Segura** e **Spec-Driven Development (SDD)**.

> [!IMPORTANT]
> **Escopo Ético e Conteúdo do Repositório (`DISCLAIMER.md`):**
> Por responsabilidade ética e boas práticas de segurança, **este repositório não contém código-fonte executável, scripts ofensivos, wordlists ou dados sensíveis**. Aqui estão publicados exclusivamente o relato estruturado da simulação educacional, as respostas esperadas, a especificação de segurança (`specs/`) e os *gates* de revisão de código (`review-gates/`). Todos os testes descritos foram simulados em ambiente local isolado com identificadores fictícios.

---

## 1. Estrutura do Repositório

```text
.
├── DISCLAIMER.md                          # Termo de responsabilidade ética e uso educacional
├── README.md                              # Documentação da arquitetura, simulações e resultados esperados
├── specs/
│   └── auth-security-spec.md              # Especificação de segurança (RF-SEC-01 a RF-SEC-04 e critérios BDD)
└── review-gates/
    ├── pr-checklist.md                    # Checklist obrigatório de Pull Request (OWASP A07 / A09)
    └── security-review-skill.md           # Diretriz de Code Review para prevenção de falhas em Vibe Code
```

---

## 2. Objetivo e Contexto

Em fluxos de autenticação desenvolvidos com velocidade — especialmente quando há geração acelerada de código por IA (*Vibe Coding*) sem especificação prévia de segurança — é comum que o "caminho feliz" funcione, mas falhas críticas passem despercebidas:

* **Enumeração de usuários** por diferença de status HTTP ou mensagem de erro (`404 Usuário não encontrado` vs. `401 Senha incorreta`).
* **Ausência de *rate limiting* e bloqueio/throttling**, permitindo força bruta e *password spraying*.
* **Registro de dados sensíveis em logs** (como senhas em texto claro), violando boas práticas de observabilidade e resposta a incidentes.

Esta documentação apresenta:
1. **A simulação conceitual** de enumeração, força bruta e *password spraying* contra um endpoint de login (`POST /login`) em ambiente isolado.
2. **As respostas esperadas (HTTP e Logs)** antes e depois da aplicação dos controles de segurança.
3. **A correção guiada por especificação** (`specs/auth-security-spec.md`), alinhada ao **OWASP Top 10** (*A07: Identification and Authentication Failures*, *A04: Insecure Design* e *A09: Security Logging and Monitoring Failures*).
4. **A prevenção de recorrência** no ciclo de desenvolvimento via **SDD**, **PR Checklist** e **diretriz de Code Review**.

---

## 3. Arquitetura Conceitual do Laboratório

Na simulação realizada em laboratório local isolado (rede *Host-Only*, sem exposição à internet), duas instâncias lógicas da API são comparadas lado a lado:

* `app-vulnerable` (cenário inicial *Vibe Coded*): sem *rate limit*, com mensagens de erro distintas e log inseguro.
* `app-fixed` (cenário corrigido via SDD): com *rate limit* por IP e por conta, resposta uniforme (`401`) e log sanitizado.

```mermaid
flowchart LR
    subgraph KaliVM["VM Kali Linux (Auditoria em Lab Isolado)"]
        Medusa["Medusa (simulação módulo http)"]
    end

    subgraph HostNet["Rede Isolada Host-Only (Lab Local)"]
        subgraph Host["Ambiente Alvo Simulado"]
            Vuln["app-vulnerable\nSem rate limit / Enumera usuário / Log inseguro"]
            Fixed["app-fixed\nRate limit IP + conta / Resposta uniforme / Log limpo"]
        end
    end

    Medusa -->|"POST /login (Enumeração / Brute Force / Spraying)"| Vuln
    Medusa -->|"Re-teste pós-correção (401 uniforme / 429)"| Fixed
```

---

## 4. Simulação dos Testes e Respostas Esperadas

Os exemplos abaixo utilizam **placeholders genéricos** (`<HOST_LAB>`, `<PORTA>`, `<WORDLIST_USUARIOS>`, `<WORDLIST_SENHAS>`) e dados **100% fictícios** para demonstrar o comportamento observado em cada etapa.

### 4.1. Cenário A — Enumeração de Usuários e Força Bruta (`app-vulnerable`)

**Objetivo educacional:** Demonstrar como respostas HTTP distintas permitem que uma ferramenta automatizada identifique quais contas existem antes mesmo de tentar adivinhar senhas.

**Comando simulado (referência conceitual com Medusa):**

```bash
medusa \
  -h <HOST_LAB> \
  -n <PORTA_VULN> \
  -M http \
  -U <WORDLIST_USUARIOS> \
  -P <WORDLIST_SENHAS> \
  -m AUTH-METHOD:POST \
  -m AUTH-LOGIN:/login \
  -m 'AUTH-FORM-DATA:{"username":"_USER_","password":"_PASS_"}' \
  -m "DENY-CONDITION:Credenciais invalidas" \
  -t 2 \
  -v 6
```

**Respostas HTTP esperadas na simulação (`app-vulnerable`):**

1. **Tentativa com usuário inexistente (`fantasma@lab.local`):**
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "Usuario nao encontrado"
}
```

2. **Tentativa com usuário válido (`usuario.teste@lab.local`) e senha incorreta:**
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Senha incorreta"
}
```

3. **Impacto observado na simulação:**
* Como o status `404` difere de `401`, o auditor consegue filtrar rapidamente apenas os usuários existentes.
* Sem *rate limiting*, todas as combinações da lista são processadas sem bloqueio (`200 OK` ao acertar uma credencial fraca).
* **Log inseguro (simulado):** o registro da aplicação expõe o payload bruto da requisição, incluindo a senha enviada (`password=<VALOR_SENSIVEL_EXPOSTO>`).

---

### 4.2. Cenário B — Password Spraying (`app-vulnerable`)

**Objetivo educacional:** Demonstrar a técnica de testar **uma única senha comum** contra **vários usuários**, evitando bloqueios simples baseados apenas em falhas consecutivas de uma única conta.

**Comando simulado (referência conceitual com Medusa):**

```bash
medusa \
  -h <HOST_LAB> \
  -n <PORTA_VULN> \
  -M http \
  -U <WORDLIST_USUARIOS> \
  -p <SENHA_COMUM_FICTICIA> \
  -m AUTH-METHOD:POST \
  -m AUTH-LOGIN:/login \
  -m 'AUTH-FORM-DATA:{"username":"_USER_","password":"_PASS_"}' \
  -m "DENY-CONDITION:Usuario nao encontrado" \
  -t 1 \
  -v 6
```

**Saída esperada na simulação:**

```text
Medusa (Simulação Educacional)
[INFO] Testando usuário: fantasma@lab.local      -> HTTP 404 (Usuario nao encontrado)
[INFO] Testando usuário: operacao@lab.local      -> HTTP 401 (Senha incorreta)
[INFO] Testando usuário: usuario.teste@lab.local -> HTTP 200 (Sucesso - credencial fraca aceita)
```

> **Conclusão do Cenário B:** A combinação de enumeração + ausência de política de senhas fortes e *rate limiting* por IP viabiliza o comprometimento silencioso de contas com senhas triviais.

---

### 4.3. Cenário C — Re-teste Pós-Correção (`app-fixed` aderente à Spec)

Após aplicar os requisitos `RF-SEC-01` a `RF-SEC-04` definidos em [auth-security-spec.md](specs/auth-security-spec.md), o mesmo fluxo de testes é repetido contra a versão corrigida.

**Comando simulado (referência conceitual com Medusa):**

```bash
medusa \
  -h <HOST_LAB> \
  -n <PORTA_FIXED> \
  -M http \
  -U <WORDLIST_USUARIOS> \
  -P <WORDLIST_SENHAS> \
  -m AUTH-METHOD:POST \
  -m AUTH-LOGIN:/login \
  -m 'AUTH-FORM-DATA:{"username":"_USER_","password":"_PASS_"}' \
  -m "DENY-CONDITION:Credenciais inválidas" \
  -t 4 \
  -v 6
```

**Respostas HTTP esperadas na simulação (`app-fixed`):**

1. **Usuário inexistente (`fantasma@lab.local`) OU usuário existente (`usuario.teste@lab.local`) com senha incorreta (`RF-SEC-01`):**
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Credenciais inválidas"
}
```
*(Status HTTP, corpo JSON e tempo de resposta equivalentes — enumeração mitigada.)*

2. **Excesso de tentativas por IP (> 10 req/min) ou por conta (≥ 5 falhas em 10 min) (`RF-SEC-02`):**
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json

{
  "error": "Muitas tentativas de login. Tente novamente mais tarde."
}
```

3. **Saída esperada da ferramenta na simulação:**
```text
Medusa (Simulação Educacional - Pós-Correção)
[INFO] Requisições 01..05 -> HTTP 401 (Credenciais inválidas) [sem distinção de usuário]
[WARN] Requisições 06..20 -> HTTP 429 (Too Many Requests / Retry-After: 60)
[INFO] Resultado: Ataque automatizado bloqueado antes da verificação de hash no banco.
```

4. **Log estruturado e sanitizado esperado (`RF-SEC-04`):**
```json
{
  "timestamp": "2026-01-01T12:00:00Z",
  "event_type": "auth_rate_limited",
  "source_ip": "192.0.2.10",
  "user_identifier": "usu***@lab.local",
  "status": 429
}
```
*(Nenhum campo de senha, token ou segredo é registrado nos logs.)*

---

## 5. Comparativo: `app-vulnerable` vs. `app-fixed`

| Critério / Vetor | `app-vulnerable` (Vibe Coded) | `app-fixed` (Spec-Driven / OWASP) | Requisito na Spec |
| :--- | :--- | :--- | :--- |
| **Enumeração de usuário** | `404` vs. `401` com mensagens distintas | Resposta unificada `401` (`Credenciais inválidas`) | `RF-SEC-01` |
| **Rate limit por IP** | Ausente | Máximo de `10` req / `60s` (`429` + `Retry-After`) | `RF-SEC-02` |
| **Bloqueio por conta** | Ausente | Bloqueio temporário após `5` falhas em `600s` (`429`) | `RF-SEC-02` |
| **Armazenamento de senha** | Sem validação de complexidade / hash fraco | Mínimo 10 caracteres + `Argon2id` ou `bcrypt` | `RF-SEC-03` |
| **Logs de autenticação** | Registra senha em texto claro | Log estruturado (`ip`, `user` mascarado, `status`) sem segredos | `RF-SEC-04` |

---

## 6. Spec-Driven Development (SDD) e Gates de PR

Para evitar que falhas de autenticação retornem em futuras alterações ou entregas geradas por IA:

1. **Especificação prévia ([auth-security-spec.md](specs/auth-security-spec.md)):** define requisitos verificáveis (`RF-SEC-01` a `RF-SEC-04`) e critérios de aceite em formato BDD antes da codificação.
2. **Checklist de PR ([pr-checklist.md](review-gates/pr-checklist.md)):** exige conferência explícita de enumeração, *rate limiting*, *fail-safe defaults*, higiene de logs e testes negativos antes do *merge*.
3. **Diretriz / Skill de Code Review ([security-review-skill.md](review-gates/security-review-skill.md)):** orienta revisores humanos e assistentes de IA a bloquear padrões inseguros recorrentes em *Vibe Code*.
