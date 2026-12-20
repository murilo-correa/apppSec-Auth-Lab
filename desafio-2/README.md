# Análise Comportamental e Defesa contra Malwares (Ransomware e Keylogger)

Guia didático de segurança ofensiva e defensiva elaborado a partir do bootcamp **Cibersegurança do Zero à Prática (DIO + Santander)**, voltado ao estudo de mecanismos de ataque, visibilidade em ambiente controlado, mitigação e **treinamento técnico de equipes de engenharia e operações**.

> **Aviso Ético e de Escopo:** Este material tem fins **exclusivamente educacionais e de capacitação defensiva**. Todas as simulações descritas ocorreram em máquinas virtuais isoladas, com dados fictícios. Por responsabilidade ética e boas práticas de segurança, **nenhum script executável, código malicioso, chave criptográfica, credencial ou dado sensível** é publicado neste repositório. Consulte também o arquivo [DISCLAIMER.md](./DISCLAIMER.md).

---

## 1. Estrutura e Política deste Repositório

Para garantir transparência acadêmica sem expor artefatos potencialmente perigosos, este repositório versiona apenas documentação técnica:

| Item | Finalidade | Status |
| :--- | :--- | :--- |
| `README.md` | Apresentação didática, cenários simulados, testes e respostas esperadas | Publicado |
| `DISCLAIMER.md` | Termo de responsabilidade ética, legal e escopo educacional | Publicado |
| `specs/` *(opcional)* | Especificações de requisitos defensivos e critérios de validação em laboratório | Documentação |
| `reviews/` *(opcional)* | Análises, revisões técnicas e lições aprendidas | Documentação |
| Scripts / Binários / Logs reais | Ferramentas de simulação e artefatos locais de VM | **Não versionados (omitidos)** |

---

## 2. Objetivo Didático e Uso em Treinamento de Equipe

Este documento ajuda desenvolvedores, tech leads e equipes de infraestrutura/AppSec a responderem a três perguntas práticas:
1. **Como o ataque se manifesta na prática:** sequência de ações e efeitos observáveis em arquivos, processos e tráfego.
2. **Onde o ataque deixa rastros:** sinais visíveis para análise forense, monitoramento de endpoint e observabilidade.
3. **Como reduzir risco no código, na arquitetura e na operação:** controles preventivos, detecção precoce e resposta a incidentes.

---

## 3. Cenário 1: Ransomware Simulado — Testes, Respostas Esperadas e Rastros

### 3.1. Fluxo Esperado em Ambiente Controlado
1. **Descoberta delimitada:** o processo percorre apenas um diretório de teste previamente definido (ex.: `/tmp/lab-sandbox/arquivos_teste`), recusando operar fora desse escopo.
2. **Cifragem dos arquivos de teste:** cada arquivo alvo fictício é lido, cifrado com criptografia simétrica autenticada (ex.: `Fernet`) e gravado em formato cifrado, substituindo o conteúdo legível original.
3. **Geração da nota de instrução:** cria um arquivo informativo local no diretório de teste (ex.: `AVISO_SIMULACAO_LAB.txt`) simulando o comunicado de bloqueio.
4. **Restauração controlada:** utilizando a chave efêmera de sessão do laboratório, reverte os arquivos cifrados para o estado original e valida a integridade via hash.

### 3.2. Matriz de Testes Simulados e Respostas Esperadas

| ID | Caso de Teste | Entrada / Ação Simulada | Resposta Esperada | Status Simulado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Trava de escopo (*Guardrail*) | Execução apontando para diretório fora da sandbox (ex.: `/etc` ou `/home`) | Bloqueio imediato da execução antes de qualquer leitura ou escrita | Aprovado |
| **TC-02** | Cifragem controlada | Execução em `/tmp/lab-sandbox/arquivos_teste` com 3 arquivos fictícios | Arquivos convertidos para `.enc`, criação da nota local e resumo de operação | Aprovado |
| **TC-03** | Restauração e integridade | Execução em modo de restauração usando a chave efêmera da sessão | Arquivos restaurados ao estado original com correspondência exata de hash SHA-256 | Aprovado |

### 3.3. Saídas Simuladas no Terminal (Fins Educacionais)

> **Nota:** Os comandos abaixo são **ilustrativos** da execução realizada em VM isolada; os scripts não fazem parte do repositório.

**TC-01 — Validação de trava de segurança (fora do escopo permitido):**

```text
[SIMULACAO] $ <simulador-ransomware> --mode encrypt --target /home/usuario/documentos
[ERRO][GUARDRAIL] Diretorio fora da sandbox permitida (/tmp/lab-sandbox). Execucao abortada com seguranca.
```

**TC-02 — Cifragem controlada em diretório de teste:**

```text
[SIMULACAO] $ <simulador-ransomware> --mode encrypt --target /tmp/lab-sandbox/arquivos_teste --lab-confirm
[INFO] Escopo validado: /tmp/lab-sandbox/arquivos_teste (ambiente isolado)
[INFO] Chave efemera de sessao gerada em memoria/arquivo temporario local (nao versionada)
[CIFRADO] /tmp/lab-sandbox/arquivos_teste/relatorio_01.txt -> relatorio_01.txt.enc
[CIFRADO] /tmp/lab-sandbox/arquivos_teste/planilha_teste.csv -> planilha_teste.csv.enc
[CIFRADO] /tmp/lab-sandbox/arquivos_teste/notas.md -> notas.md.enc
[AVISO] Nota de simulacao criada em: /tmp/lab-sandbox/arquivos_teste/AVISO_SIMULACAO_LAB.txt
[RESUMO] 3 arquivos processados em 0.14s.
```

**TC-03 — Restauração e validação de integridade:**

```text
[SIMULACAO] $ <simulador-ransomware> --mode decrypt --target /tmp/lab-sandbox/arquivos_teste --lab-confirm
[INFO] Restaurando arquivos a partir da chave efemera do laboratorio...
[RESTAURADO] /tmp/lab-sandbox/arquivos_teste/relatorio_01.txt (SHA-256 OK)
[RESTAURADO] /tmp/lab-sandbox/arquivos_teste/planilha_teste.csv (SHA-256 OK)
[RESTAURADO] /tmp/lab-sandbox/arquivos_teste/notas.md (SHA-256 OK)
[RESUMO] 3 arquivos restaurados com sucesso (100% de integridade verificada).
```

### 3.4. Sinais e Rastros Visíveis Durante a Execução
* **Sistema de arquivos:** surgimento repentino de novos arquivos com extensão alterada (ex.: `.enc` ou `.locked`), alteração em lote de timestamps (`mtime`/`ctime`) e criação de arquivo de aviso em pastas.
* **Comportamento de processo:** um único processo abrindo, lendo, escrevendo e removendo/renomeando dezenas ou milhares de arquivos em curto intervalo.
* **Logs e telemetria:** picos de I/O de disco, alertas de comportamento anômalo em soluções de endpoint (*EDR/AV*) e falhas de permissão caso o processo tente acessar diretórios protegidos.

---

## 4. Cenário 2: Keylogger Simulado — Testes, Respostas Esperadas e Rastros

### 4.1. Fluxo Esperado em Ambiente Controlado
1. **Inicialização do listener:** registra um *hook* de teclado em nível de sessão/usuário dentro de uma VM de teste isolada, apenas durante a janela do experimento.
2. **Registro local de eventos:** grava caracteres fictícios digitados em teste e teclas especiais em um arquivo de log local do laboratório (ex.: `/tmp/lab-sandbox/teclas_lab.log`).
3. **Tentativa de envio/notificação (simulada):** demonstra como uma rotina tentaria enviar o log via protocolo SMTP para um coletor local de teste (`127.0.0.1:1025`, como Mailpit/MailHog), sem acesso à internet, evidenciando o risco de exfiltração e de credenciais embutidas.

### 4.2. Matriz de Testes Simulados e Respostas Esperadas

| ID | Caso de Teste | Entrada / Ação Simulada | Resposta Esperada | Status Simulado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-04** | Captura de eventos em sessão de teste | Digitação controlada de texto fictício (`usuario teste`) em editor local | Registro estruturado com timestamp UTC e identificação de teclas especiais no log local | Aprovado |
| **TC-05** | Envio para coletor SMTP local isolado | Disparo de notificação simulada para `127.0.0.1:1025` | Entrega registrada apenas no coletor local da VM, sem tráfego externo | Aprovado |
| **TC-06** | Bloqueio de saída externa (*Egress*) | Tentativa simulada de conexão para host externo não autorizado | Conexão bloqueada pela política de rede/firewall do laboratório | Aprovado |

### 4.3. Saídas Simuladas de Log e Notificação Local (Fins Educacionais)

**TC-04 — Exemplo simulado de registro local (`/tmp/lab-sandbox/teclas_lab.log`):**

```text
2026-12-05T17:00:01Z [KEY] u [KEY] s [KEY] u [KEY] a [KEY] r [KEY] i [KEY] o [ENTER]
2026-12-05T17:00:04Z [KEY] t [KEY] e [KEY] s [KEY] t [KEY] e [BACKSPACE] [BACKSPACE] [TAB]
```

**TC-05 — Exemplo simulado de envio para coletor SMTP local (`127.0.0.1:1025`):**

```text
[SIMULACAO] $ <simulador-notificador> --log-file /tmp/lab-sandbox/teclas_lab.log --smtp-host 127.0.0.1 --smtp-port 1025
[INFO] Conectando ao coletor SMTP local de teste em 127.0.0.1:1025...
[OK] Mensagem entregue ao coletor SMTP local (simulacao de exfiltracao em ambiente isolado).
```

**TC-06 — Exemplo simulado de bloqueio de saída externa (*Egress Filtering*):**

```text
[SIMULACAO] $ <simulador-notificador> --log-file /tmp/lab-sandbox/teclas_lab.log --smtp-host external.example.invalid --smtp-port 587
[BLOQUEADO] Conexao de saida recusada pela politica de rede do laboratorio (egress filtering ativo).
```

---

## 5. Matriz de Visibilidade, Detecção e Defesa

| Camada | Comportamento Observado | Sinal / Rastro Visível | Medida de Prevenção e Defesa |
| :--- | :--- | :--- | :--- |
| **Endpoint / OS** | Cifragem em massa ou captura contínua de teclas | Pico de escrita/renomeação de arquivos; *hook* de teclado; processo em pasta temporária | *EDR/AV* com proteção comportamental, controle de execução, menor privilégio |
| **Dados / Continuidade** | Arquivos inacessíveis ou alterados | Perda de legibilidade de arquivos; necessidade de restauração | Backups offline/imutáveis, segmentação e testes periódicos de restore |
| **Rede / Perímetro** | Tentativa de envio externo de dados capturados | Conexões `egress` não previstas, DNS/SMTP anômalo, bloqueios no firewall | *Egress filtering*, bloqueio de saída direta não autorizada, monitoramento de rede |
| **Aplicação / Código** | Uso de credenciais fixas ou scripts sem controle | Segredos em código/repositório; ausência de validação de escopo e logs | Gestão de segredos em cofre/variáveis de ambiente, *code review*, *SDD* e *AppSec* |
| **Pessoas / Processos** | Entrada via engenharia social, phishing ou anexo | Clique em link/arquivo suspeito, execução de script não verificado | Treinamento contínuo, verificação de origem, fluxo formal de resposta a incidentes |
