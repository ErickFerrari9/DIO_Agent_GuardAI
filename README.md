# 🛡️ GuardAI — DIO Agent Especializado em Cibersegurança e Análise de Vulnerabilidades

> Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para o desafio **GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades** (DIO).

> ⚠️ **Aviso de uso ético:** Este projeto tem finalidade estritamente educacional e defensiva. Todos os testes, códigos vulneráveis de exemplo e cenários de infraestrutura devem ser executados **apenas em ambiente próprio de laboratório**. Nunca utilize análises ou testes contra sistemas de terceiros sem autorização expressa.

---

## 🎯 Sobre a Especialização (e o porquê)

Por padrão, o **DIO Agent** atua como mentor geral de estudos em tecnologia. Neste projeto, ele foi especializado como **GuardAI**, um mentor de **AppSec e Cibersegurança Defensiva**.

**Nenhum modelo de IA foi treinado ou ajustado:** todo o comportamento do agente vem do que está documentado nos arquivos Markdown do repositório (`AGENTS.md`, persona, base de conhecimento e skills).

O objetivo da especialização é resolver um problema comum ao usar chats genéricos em segurança: em vez de despejar comandos prontos sem conhecer o ambiente, o **GuardAI**:

1. **Coleta o contexto primeiro** (sistema, exposição, dados envolvidos, quem acessa e controles existentes) antes de sugerir qualquer comando;
2. **Avalia risco com método**, separando **Impacto**, **Probabilidade** e **Severidade**;
3. **Mantém postura 100% defensiva**, explicando causa raiz, técnica do MITRE ATT&CK (quando aplicável), correção e validação.

---

## 📂 Arquivos Criados e Alterados

| Ação | Caminho | Papel na especialização |
| :--- | :--- | :--- |
| **Criado** | [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | Roteiro em 7 etapas com regras defensivas, tabela de critérios de severidade e formato fixo de relatório. |
| **Criado** | [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | Documentação humana explicando o propósito, o processo, as regras e exemplos da skill. |
| **Criado** | [`skills/vulnerability-analysis/templates/relatorio.md`](skills/vulnerability-analysis/templates/relatorio.md) | **Melhoria escolhida:** modelo fixo de relatório com 8 seções padronizadas para comparar casos. |
| **Criado** | [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Base de conhecimento sobre vulnerabilidade, ameaça, risco, tríade CIA, boas práticas, OWASP Top 10 e MITRE ATT&CK. |
| **Alterado** | [`agent/persona.md`](agent/persona.md) | Adicionada a seção de especialização GuardAI (mentor de AppSec: contexto antes de ação, foco em risco e defesa). |
| **Alterado** | [`AGENTS.md`](AGENTS.md) | Registrada a base `security-basics.md` e adicionada a skill `vulnerability-analysis` na tabela oficial de skills. |
| **Criado** | [`examples/vulnerable/app.py`](examples/vulnerable/app.py) | Login local em SQLite com SQL Injection intencional (somente laboratório). |
| **Criado** | [`examples/fixed/app.py`](examples/fixed/app.py) | Versão corrigida utilizando consulta parametrizada (`?`). |
| **Criado** | [`docs/exemplos.md`](docs/exemplos.md) | Roteiros de teste prontos para execução e coleta de prints de evidência. |
| **Criado** | [`docs/img/README.md`](docs/img/README.md) | Guia dos prints de evidência esperados na pasta `docs/img/`. |

---

## ✨ Melhoria Escolhida: Análise Sempre no Mesmo Formato

Entre as evoluções sugeridas pelo desafio, foi implementada a **padronização estrutural dos relatórios de análise**:

- **Modelo fixo** em [`skills/vulnerability-analysis/templates/relatorio.md`](skills/vulnerability-analysis/templates/relatorio.md), garantindo que toda análise concluída tenha exatamente as mesmas 8 seções:
  1. `Contexto`
  2. `Vulnerabilidade`
  3. `Impacto`
  4. `Probabilidade`
  5. `Severidade`
  6. `MITRE ATT&CK`
  7. `Correção`
  8. `Validação`
- **Tabela de critérios de severidade** (`Crítica`, `Alta`, `Média` e `Baixa`) incorporada na própria [`SKILL.md`](skills/vulnerability-analysis/SKILL.md), cruzando Impacto × Probabilidade para facilitar a comparação entre diferentes vulnerabilidades e cenários.

---

## 🚀 Como Rodar o Agente no Harness (Hermes)

### 1. Instale o Hermes
Siga a documentação oficial do harness para instalar e configurar na sua máquina:
- **Hermes:** https://hermes-agent.nousresearch.com/docs

> `<!-- TODO: Se quiser, documente aqui o provedor/modelo e a versão exata do Hermes que você usou na sua máquina após instalar. -->`

*(O GuardAI também segue o padrão aberto de `AGENTS.md` e pode ser aberto em outros harnesses compatíveis listados no DIO Agent original, como Google Antigravity, Claude Code, Codex e OpenCode.)*

### 2. Clone o repositório
*(Sugestão de nome para o seu repositório no GitHub: `guardai-dio-agent` — minúsculas e sem acento.)*

```bash
git clone https://github.com/SEU-USUARIO/guardai-dio-agent.git
cd guardai-dio-agent
```

### 3. Abra o terminal NA PASTA DO PROJETO e rode o Hermes
> ⚠️ **Atenção:** o terminal **precisa** estar aberto na pasta raiz do projeto (a pasta onde está o arquivo `AGENTS.md`). Se você executar o comando em outro diretório, o harness não encontrará `AGENTS.md`, `agent/` nem `skills/`.

```bash
hermes
```

### 4. Teste os exemplos locais em Python (opcional, sem dependências externas)
Os dois scripts usam apenas a biblioteca padrão do Python (`sqlite3` em memória):

```bash
python examples/vulnerable/app.py
python examples/fixed/app.py
```

---

## 🧩 Skills Disponíveis no Agente

| Skill | Para que serve | Arquivo |
| :--- | :--- | :--- |
| **Análise de vulnerabilidades (GuardAI)** | Analisa código (AppSec) e cenários de laboratório com coleta de contexto, avaliação de risco, MITRE ATT&CK e relatório padronizado | [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) |
| Plano de estudos | Organiza o que estudar, em que ordem e em quanto tempo | [`skills/study-plan/SKILL.md`](skills/study-plan/SKILL.md) |
| Destravar desafio | Conduz até a solução de um desafio, sem dar resposta pronta | [`skills/unblock-challenge/SKILL.md`](skills/unblock-challenge/SKILL.md) |
| Explicar conceito | Explica conceitos de forma simples, com analogias e exemplos | [`skills/explain-concept/SKILL.md`](skills/explain-concept/SKILL.md) |
| Pesquisa na web | Responde dúvidas atuais com fontes citadas | [`skills/web-search/SKILL.md`](skills/web-search/SKILL.md) |
| Revisão de portfólio | Dá feedback sobre portfólio e GitHub antes de buscar vagas | [`skills/portfolio-review/SKILL.md`](skills/portfolio-review/SKILL.md) |
| Caminho AI Builder | Ajuda a escolher o próximo passo na Carreira AI Builder | [`skills/ai-builder-path/SKILL.md`](skills/ai-builder-path/SKILL.md) |

---

## 📸 Evidências de Teste

Os prompts exatos e o comportamento esperado de cada cenário estão documentados em [`docs/exemplos.md`](docs/exemplos.md). As imagens serão armazenadas em [`docs/img/`](docs/img/README.md):

1. **Análise do `examples/vulnerable/app.py`:** `TODO` — adicionar `docs/img/01-analise-vulneravel.png`
2. **Nova varredura no `examples/fixed/app.py` (mitigação confirmada):** `TODO` — adicionar `docs/img/02-validacao-corrigido.png`
3. **Cenário servidor Ubuntu de laboratório (perguntas de contexto antes de comandos):** `TODO` — adicionar `docs/img/03-cenario-ubuntu-contexto.png`
4. **Comparação com chat genérico *(opcional)*:** `TODO` — adicionar `docs/img/04-comparacao-chat-generico.png`

---

## 🗂️ Estrutura do Repositório

```text
dio-agent/
├── README.md                                  Documentação principal do GuardAI
├── AGENTS.md                                  Definição do agente e tabela de skills
├── CLAUDE.md                                  Atalho de compatibilidade para Claude Code
├── agent/
│   ├── persona.md                             Personalidade do DIO Agent + perfil GuardAI
│   └── knowledge/
│       ├── dio-platform.md                    Contexto sobre a plataforma DIO
│       ├── learning-experiences.md            Experiências educacionais da DIO
│       └── security-basics.md                 Fundamentos de cibersegurança (GuardAI)
├── skills/
│   ├── README.md                              Como funcionam e como criar skills
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md                           Roteiro defensivo em 7 etapas + matriz de severidade
│   │   ├── README.md                          Guia humano da skill
│   │   └── templates/
│   │       └── relatorio.md                   Modelo fixo de relatório padronizado
│   ├── ai-builder-path/
│   ├── explain-concept/
│   ├── portfolio-review/
│   ├── study-plan/
│   ├── unblock-challenge/
│   └── web-search/
├── examples/
│   ├── vulnerable/
│   │   └── app.py                             Login SQLite vulnerável (somente estudo local)
│   └── fixed/
│       └── app.py                             Login SQLite corrigido (consulta parametrizada)
└── docs/
    ├── exemplos.md                            Roteiros de teste para gerar evidências
    ├── glossary.md                            Glossário de termos do DIO Agent
    ├── youcom-mcp.md                          Guia de integração com You.com MCP
    └── img/
        └── README.md                          Guia dos prints de evidência
```
# DIO_Agent_-GuardAI
# DIO_Agent_-GuardAI
# DIO_Agent_GuardAI
