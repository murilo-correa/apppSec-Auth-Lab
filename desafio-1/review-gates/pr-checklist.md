# Pull Request Checklist — AppSec & OWASP Top 10 Gate

> **Uso:** Obrigatório para qualquer PR que altere fluxos de autenticação, gestão de sessão, controle de acesso ou endpoints públicos — especialmente em código gerado ou acelerado por IA (*Vibe Code*).

## 1. Autenticação e Gestão de Sessão (OWASP A07)
- [ ] **Sem enumeração de contas:** Mensagens de erro e códigos HTTP são idênticos para usuário inexistente e senha incorreta?
- [ ] **Rate Limiting ativo:** Existe proteção contra força bruta (por IP) e *password spraying* (por conta) no endpoint de login/recuperação de senha?
- [ ] **Hashing seguro:** Senhas são processadas com `Argon2id` ou `bcrypt`? Não há uso de MD5/SHA1/SHA256 puro?
- [ ] **Política de senha:** Há validação de tamanho mínimo e bloqueio de credenciais triviais (`admin123`, `123456`, etc.)?

## 2. Prevenção de Armadilhas Comuns de "Vibe Code"
- [ ] **Sem credenciais hardcoded:** Não existem usuários de teste, chaves de API, secrets JWT ou senhas padrão embutidas no código-fonte ou `.env` versionado?
- [ ] **Fail-safe defaults:** Em caso de erro inesperado (ex.: falha no Redis de rate limit ou exceção no banco), o sistema nega o acesso por padrão (`fail-closed`) em vez de liberar?
- [ ] **Validação estrita de entrada:** O payload de entrada passa por schema validation (tipagem, tamanho máximo de string) antes de chegar à regra de negócio?

## 3. Logs, Auditoria e Resposta a Incidentes (OWASP A09)
- [ ] **Zero vazamento de segredos em logs:** Senhas, tokens e cabeçalhos `Authorization` são omitidos/mascarados antes do logging?
- [ ] **Rastreabilidade:** Falhas repetidas de login e bloqueios por `429` geram eventos estruturados úteis para alerta e investigação?

## 4. Evidência de Verificação
- [ ] A implementação está aderente ao documento `specs/auth-security-spec.md`?
- [ ] Foram executados testes negativos (unitários/integração ou re-teste com Medusa) comprovando o bloqueio de força bruta?
