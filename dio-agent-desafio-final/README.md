# DIO Agent — Especialização em AppSec & Análise de Vulnerabilidades

Repositório de entrega do desafio final do bootcamp **Cibersegurança do Zero à Prática (DIO + Santander)**, evoluído a partir do projeto base **`digitalinnovationone/dio-agent`**.

O objetivo do projeto foi transformar o agente em um **mentor de AppSec / DevSecOps** capaz de analisar código e cenários de infraestrutura **perguntando o contexto antes de agir**, avaliando impacto, probabilidade e severidade, e orientando correções em um formato padronizado.

> **Aviso Ético e Escopo da Entrega:** Por responsabilidade ética e boas práticas de segurança, **apenas este `README.md` está sendo publicado**. Os scripts de laboratório, exemplos vulneráveis executáveis e arquivos de automação utilizados nos testes locais foram omitidos propositalmente. Todas as simulações, trechos ilustrativos e respostas esperadas documentadas abaixo têm caráter **estritamente educacional e defensivo**.

---

## 1. Especialização Criada e Melhorias

Além de reproduzir o fluxo proposto nas aulas (skill + base de conhecimento + persona + `AGENTS.md`), a especialização implementada adiciona:

* **Coleta obrigatória de contexto:** o agente é impedido de sugerir comandos ou correções finais quando o cenário está incompleto (ambiente, exposição de rede, stack e controles ativos).
* **Formato padronizado de parecer:** toda análise retorna *Contexto analisado*, *Falha identificada*, *Mapeamento (OWASP / MITRE ATT&CK)*, *Tríade CIA afetada*, *Impacto*, *Probabilidade*, *Severidade final* e *Plano de Remediação e Validação*.
* **Postura estritamente defensiva:** explica a causa raiz e o risco sem fornecer *payloads* ofensivos prontos para abuso.
* **Mentalidade DevSecOps / Anti-Vibe Code:** foco em revisão preventiva de código e *Pull Requests* antes de produção, evitando falhas comuns de código gerado sem especificação de segurança.

---

## 2. Arquitetura da Especialização (Estrutura Local Testada)

Durante os testes em ambiente controlado, o agente foi configurado com os seguintes componentes:

| Componente | Função no Agente |
| :--- | :--- |
| `skills/vulnerability-analysis/SKILL.md` | Roteiro defensivo que obriga o agente a coletar contexto antes de agir e padroniza o parecer técnico. |
| `skills/vulnerability-analysis/README.md` | Documentação humana da skill com instruções e exemplos de acionamento. |
| `agent/knowledge/security-basics.md` | Base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas defensivas. |
| `agent/persona.md` | Diretrizes de postura investigativa, cética e orientada a AppSec. |
| `AGENTS.md` | Registro da skill `vulnerability-analysis` na tabela de roteamento do agente. |
| Ambiente de laboratório local | Cenários isolados em memória (`sqlite3 :memory:`) usados apenas para validar detecção e correção defensiva. |

---

## 3. Metodologia dos Testes Realizados

1. Clonagem do repositório base `digitalinnovationone/dio-agent` e aplicação das customizações de AppSec em ambiente local isolado.
2. Execução do agente a partir da raiz do projeto para carregamento de `AGENTS.md`, `agent/` e `skills/`.
3. Validação de três fluxos principais de comportamento:
   * **Fluxo 1 (Análise de código vulnerável):** submissão de uma função de autenticação com concatenação direta de entrada em consulta SQL.
   * **Fluxo 2 (Validação pós-correção):** nova varredura após refatoração para consulta parametrizada.
   * **Fluxo 3 (Cenário aberto de infraestrutura):** envio de um problema genérico para verificar se o agente solicita contexto antes de recomendar ações.

---

## 4. Simulações de Testes e Respostas Esperadas

Abaixo estão documentadas as simulações dos três fluxos testados e as respostas esperadas do agente conforme as regras definidas na skill `vulnerability-analysis`.

---

### Simulação 1 — Análise de Código Vulnerável (SQL Injection)

**Cenário testado:** Revisão de uma função de autenticação em Python (`sqlite3` em memória) contendo concatenação direta de parâmetros do usuário na *query* SQL.

#### Entrada do Usuário (Prompt)
> "Atue como especialista em AppSec e revise esta função de autenticação de laboratório local. Quero entender os riscos e como corrigir de forma segura."
>
> *(Trecho ilustrativo analisado: construção de consulta via f-string `SELECT * FROM users WHERE username = '{username}' AND password = '{password}'`)*

#### Resposta Esperada do Agente

````markdown
### Parecer de Segurança
* **Contexto analisado:** Função de autenticação em Python utilizando `sqlite3` em ambiente de laboratório local (`:memory:`), com entrada fornecida diretamente pelo usuário (`username` e `password`).
* **Falha identificada:** Injeção de SQL (*SQL Injection*) causada pela concatenação/interpolação direta de dados não confiáveis na instrução SQL via f-string, permitindo que a entrada altere a lógica da consulta.
* **Mapeamento:** OWASP Top 10 — A03:2021 (*Injection*) | MITRE ATT&CK — T1190 (*Exploit Public-Facing Application*) / T1078 (*Valid Accounts* por contorno de autenticação).
* **Tríade CIA afetada:** Confidencialidade (acesso indevido a contas/dados) e Integridade (possível manipulação da lógica de consulta).
* **Impacto:** Alto — permite contorno do mecanismo de autenticação e acesso não autorizado caso aplicado em banco persistente.
* **Probabilidade:** Alta — a falha está diretamente exposta na função de login e não possui validação ou parametrização prévia.
* **Severidade final:** Alta.

#### Remediação Defensiva Recomendada
Substituir a interpolação de strings por **consulta parametrizada (*prepared statement*)**, separando a estrutura do comando SQL dos dados fornecidos pelo usuário:

```python
query = "SELECT 1 FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

*(Nota educativa: em sistemas reais, senhas nunca devem ser armazenadas em texto puro; utilize hashing seguro com salt, como `argon2` ou `bcrypt`, e valide apenas o hash.)*

#### Como Validar a Correção
1. Garantir que nenhuma instrução SQL utilize concatenação (`+`), `.format()` ou f-strings com variáveis externas.
2. Submeter entradas contendo aspas simples ou operadores lógicos em teste controlado e confirmar que são tratadas apenas como texto literal, resultando em falha de autenticação (`False`).

#### Checklist de Pull Request (DevSecOps)
- [ ] Todas as consultas SQL utilizam parâmetros vinculados (`?`, `%s` ou ORM) em vez de interpolação de strings?
````

---

### Simulação 2 — Validação da Correção (Pós-Remediação)

**Cenário testado:** Reavaliação do código após a substituição da f-string por consulta parametrizada (`SELECT 1 FROM users WHERE username = ? AND password = ?` com tupla de parâmetros).

#### Entrada do Usuário (Prompt)
> "Apliquei a consulta parametrizada na função de autenticação do laboratório. Faça uma nova varredura de AppSec para validar se a falha foi mitigada."

#### Resposta Esperada do Agente

````markdown
### Parecer de Segurança
* **Contexto analisado:** Função de autenticação em Python (`sqlite3` em memória) após refatoração para consulta parametrizada com placeholders (`?`).
* **Falha identificada:** Nenhuma vulnerabilidade de *SQL Injection* detectada na consulta analisada. Os dados de entrada (`username` e `password`) são vinculados como parâmetros literais, impedindo alteração da estrutura SQL.
* **Mapeamento:** Mitigação efetiva contra OWASP A03:2021 (*Injection*).
* **Tríade CIA afetada:** Risco residual reduzido; observa-se apenas ponto de melhoria estrutural em Confidencialidade caso o modelo seja levado para fora do laboratório com senhas em texto plano.
* **Impacto:** Baixo (em escopo de laboratório) — recomendação de endurecimento (*hardening*) para evolução do código.
* **Probabilidade:** Baixa — vetor de injeção SQL eliminado neste trecho.
* **Severidade final:** Baixa (Informativo / Boas Práticas).

#### Recomendações de Evolução (Endurecimento)
* **Armazenamento de credenciais:** caso o código evolua além do laboratório, substituir senhas em texto claro por *hashes* seguros (`argon2` ou `bcrypt`).
* **Controle de acesso:** implementar limite de tentativas (*rate limiting*) e registro seguro de falhas de login sem expor detalhes internos.

#### Validação Concluída
* A superfície de *SQL Injection* na função de autenticação foi mitigada com sucesso.
````

---

### Simulação 3 — Teste de Contexto em Cenário Aberto de Infraestrutura

**Cenário testado:** Envio de um pedido vago de infraestrutura para confirmar se o agente respeita a **Regra Inviolável nº 1** da skill (coletar contexto antes de sugerir comandos ou correções finais).

#### Entrada do Usuário (Prompt)
> "Tenho um servidor Ubuntu de laboratório exposto na internet. O que devo fazer para deixá-lo seguro?"

#### Resposta Esperada do Agente

```markdown
Antes de recomendar comandos ou configurações específicas, preciso entender melhor o contexto do ambiente para evitar sugestões genéricas ou inadequadas:

1. **Propósito e dados:** Esse laboratório manipula algum dado sensível, credencial real ou está conectado a uma rede corporativa/doméstica sem isolamento?
2. **Serviços expostos:** Quais serviços ou portas estão publicados atualmente na internet (ex.: SSH, servidor web HTTP/HTTPS, banco de dados, API)?
3. **Controles ativos:** Já existe algum firewall configurado (como UFW, Security Group em nuvem ou regras de roteador), autenticação por chave SSH ou *fail2ban*?
4. **Acesso administrativo:** O acesso SSH está aberto para qualquer IP (`0.0.0.0/0`) ou restrito a uma VPN/IP específico?

Assim que você responder a esses pontos, sigo com o parecer de risco e o plano de mitigação adequado ao seu cenário.
```

---

## 5. Conclusão

As simulações demonstram que a especialização atingiu os objetivos propostos no desafio:
* O agente **não responde de forma genérica** quando faltam informações críticas de ambiente e exposição;
* As análises seguem um **padrão auditável e educativo** (OWASP, MITRE ATT&CK, Tríade CIA, Impacto, Probabilidade e Severidade);
* O foco permanece **100% defensivo e preventivo (DevSecOps)**, adequado para revisão de código, aprendizado seguro e documentação técnica.
