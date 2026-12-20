# Skill / Diretriz de Code Review: Detector de Vulnerabilidades de Autenticação (Anti-Vibe Code)

## Propósito
Atuar como revisor técnico de AppSec em Pull Requests, identificando padrões inseguros frequentemente introduzidos por código gerado por IA sem especificação de segurança prévia.

## Regras de Inspeção Automatizada / Humana

1. **Detecção de Vazamento de Existência de Usuário (User Enumeration)**
   * **Padrão suspeito:** Blocos `if not user: return "Usuário não encontrado"` seguidos de `if not check_password: return "Senha incorreta"`, ou retorno de status HTTP distintos (`404` vs `401`).
   * **Ação exigida:** Bloquear a PR e exigir resposta unificada (`401 Unauthorized` com mensagem genérica).

2. **Detecção de Endpoint de Login Desprotegido**
   * **Padrão suspeito:** Rotas `/login`, `/auth`, `/token` ou `/reset-password` sem middleware/decorator de *rate limiting* ou mecanismo de *throttling*.
   * **Ação exigida:** Bloquear a PR e exigir controle de taxa por IP e por identificador de conta conforme `specs/auth-security-spec.md`.

3. **Detecção de Credenciais Hardcoded ou Fallback Inseguro**
   * **Padrão suspeito:** Strings literais como `JWT_SECRET = "secret"`, `admin / admin123`, ou `os.getenv("SECRET_KEY", "default-insecure-key")`.
   * **Ação exigida:** Bloquear a PR e exigir injeção obrigatória via variáveis de ambiente sem fallback inseguro.

4. **Detecção de Logging Sensível**
   * **Padrão suspeito:** `logger.info(f"Login failed for {request.json}")` ou registro completo do corpo da requisição em rotas de autenticação.
   * **Ação exigida:** Bloquear a PR e exigir sanitização explícita do campo `password`.
