# DIO Agent — Especialização em Análise de Vulnerabilidades

## Sobre o projeto

Este projeto tem como objetivo evoluir o DIO Agent, transformando-o em um agente especializado em análise de vulnerabilidades e segurança da informação.

A especialização foi desenvolvida utilizando o Hermes Agent, por meio de arquivos Markdown que orientam o comportamento do agente, sem necessidade de treinar um novo modelo de inteligência artificial.

O objetivo é fazer com que o agente atue como um mentor de cibersegurança, conduzindo análises de forma estruturada, identificando vulnerabilidades, avaliando riscos e apresentando recomendações de correção.

## Objetivos

- Especializar o agente em análise de vulnerabilidades.
- Identificar falhas comuns em aplicações.
- Avaliar impacto, probabilidade e severidade.
- Recomendar correções seguindo boas práticas de segurança.
- Solicitar informações sobre autorização, contexto e escopo antes de orientar uma análise.
- Promover uma abordagem defensiva e responsável em cibersegurança.

## Especialização desenvolvida

A principal especialização implementada foi a skill `vulnerability-analysis`.

Ela estabelece um roteiro para que o agente conduza análises de segurança de maneira organizada, considerando:

- Identificação da vulnerabilidade.
- Evidências técnicas.
- Localização da falha.
- Impacto potencial.
- Probabilidade de exploração.
- Classificação de severidade.
- Recomendações de correção.

A skill também orienta o agente a compreender o contexto e confirmar a autorização antes de sugerir procedimentos de análise.

## Arquivos criados e modificados

### Skill de análise de vulnerabilidades

Local: `skills/vulnerability-analysis/`

- `SKILL.md`: contém as instruções e o processo que o agente deve seguir durante uma análise.
- `README.md`: explica a finalidade e o funcionamento da skill.

### Base de conhecimento

Local: `agent/knowledge/security-basics.md`

Contém conceitos fundamentais de segurança da informação, incluindo:

- Confidencialidade, integridade e disponibilidade (CID).
- Vulnerabilidades, ameaças e riscos.
- SQL Injection e outras falhas comuns.
- Autenticação e controle de acesso.
- Boas práticas de segurança.

### Personalidade do agente

Arquivo: `agent/persona.md`

Recebeu orientações para que o agente atue como um mentor de cibersegurança, utilizando uma abordagem técnica, responsável e didática.

### Registro de skills

Arquivo: `AGENTS.md`

Foi atualizado para incluir a skill `vulnerability-analysis` na tabela de skills, orientando o agente sobre quando utilizá-la.

## Demonstrações e validações

### 1. Análise de SQL Injection

Foi criado um arquivo de teste chamado `agent/app_vulneravel.py`, contendo uma função de login com consulta SQL vulnerável à injeção.

O Hermes foi solicitado a analisar o código utilizando a skill desenvolvida.

A análise identificou a concatenação direta dos dados fornecidos pelo usuário na consulta SQL, apontando o risco de SQL Injection.

### 2. Correção da vulnerabilidade

A consulta foi corrigida utilizando parâmetros vinculados do SQLite (`?`).

Exemplo da implementação corrigida:

```python
query = "SELECT * FROM usuarios WHERE username = ? AND senha = ?"
cursor.execute(query, (usuario, senha))
```

Essa alteração impede que os valores recebidos sejam interpretados como parte da instrução SQL.

### 3. Nova análise após a correção

Uma nova análise estática foi realizada pelo Hermes.

O agente confirmou que a SQL Injection identificada anteriormente foi mitigada na consulta examinada.

**Observação:** a validação foi estática. Os testes de execução não foram realizados.

### 4. Análise de cenário Ubuntu

Foi apresentado ao agente um cenário hipotético de um servidor Ubuntu de laboratório exposto à internet.

Antes de sugerir comandos, o agente solicitou informações sobre:

- Autorização para realizar a análise.
- Finalidade do servidor.
- Aplicações e serviços envolvidos.
- Escopo permitido.
- Restrições e cuidados operacionais.

O agente respeitou os limites definidos e propôs começar com verificações passivas e de leitura.

## Estrutura do projeto

```text
dio-agent-main/
│
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md
│   ├── app.py
│   └── app_vulneravel.py
│
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
│
├── evidencias/
│   ├── estrutura-projeto.png
│   ├── 02-analise-sql-injection.png
│   ├── 03-correcao-hermes.png
│   ├── 04-codigo-corrigido.png
│   ├── 05-validacao-sql-injection.png
│   ├── 06-contexto-servidor-ubuntu.png
│   └── 07-contexto-ubuntu-limites.png
│
├── AGENTS.md
├── README.md
└── ...
```

## Como executar o projeto

### Pré-requisitos

- Windows, Linux ou ambiente compatível.
- Python e dependências exigidas pelo projeto base.
- Hermes Agent instalado e configurado.
- Repositório DIO Agent disponível localmente.

### Executando

1. Clone ou baixe este repositório.
2. Abra a pasta do projeto no VS Code.
3. Abra o terminal na raiz do projeto.
4. Execute:

```powershell
hermes
```

5. Converse com o agente e solicite uma análise utilizando a skill `vulnerability-analysis`.

Exemplo de solicitação:

```text
Utilize a skill vulnerability-analysis para analisar
um código Python e identificar possíveis vulnerabilidades.

Apresente as evidências, o impacto, a probabilidade,
a severidade e as recomendações de correção.
```

## Tecnologias e referências

- Python
- SQLite
- Markdown
- Hermes Agent
- DIO Agent
- OWASP
- MITRE ATT&CK
- CWE
- CVE
- NIST

## Evidências

As capturas de tela das análises, correções, validações e conversas com o agente estão disponíveis na pasta `evidencias/`.

Elas demonstram o processo de especialização e o comportamento do agente durante os cenários apresentados.

## Considerações finais

Este projeto demonstra como é possível especializar um agente de inteligência artificial por meio de instruções, habilidades e arquivos de conhecimento.

Durante o desenvolvimento, foi possível praticar conceitos de Python, SQL Injection, consultas parametrizadas, análise de vulnerabilidades e documentação técnica.

O projeto também reforçou a importância de compreender autorização, contexto e escopo antes de realizar qualquer análise de segurança.

---

**Projeto desenvolvido como parte do desafio da DIO — Entendendo o Desafio.**
