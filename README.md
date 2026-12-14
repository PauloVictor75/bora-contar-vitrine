# Bora Contar

**Finanças pessoais e familiares no painel web e no WhatsApp, com IA que entende texto e áudio.**

"Gastei 35 na tapioca e 22 de Uber", por mensagem ou nota de voz, vira dois lançamentos na
categoria certa. "Me manda um gráfico dos gastos" volta como imagem, com os mesmos números do
painel. Projeto individual, do produto à infraestrutura, **em produção e com uso real**.

> O código fica em repositório privado. Este repositório mostra o que o sistema faz e como foi
> construído. Acesso ao código para recrutadores: é só pedir pelo meu perfil.

---

## O que faz

| No WhatsApp | No painel |
|---|---|
| Lança despesas e receitas por texto ou áudio, várias numa frase | Visão do mês: entrou, saiu, sobrou e comparação com o período anterior |
| Responde perguntas: saldo, resumo, gastos por categoria, maiores gastos, extrato | Gráficos de categorias, evolução mês a mês e projeção de saldo |
| Manda gráficos como imagem (categorias, resumo, mês a mês, orçamento, saldo) | Orçamento por categoria com alerta de "perto do limite" e "passou" |
| Avisa quando um gasto estoura o orçamento | Contas, lançamentos com filtros, transferências |
| "Desfazer" cancela o que a última mensagem lançou | Grupo familiar: responsável vê os gastos de todos, por pessoa |
| Confirma antes de lançar valores altos | Convites por link e administração de usuários |

## Gráficos que o bot manda no WhatsApp

Gerados no servidor a partir dos dados do sistema (dados de demonstração abaixo):

| | |
|---|---|
| ![Gastos por categoria](imagens/grafico-categorias.png) | ![Resumo do mês](imagens/grafico-resumo.png) |
| ![Orçamento](imagens/grafico-orcamento.png) | ![Saldo até o fim do mês](imagens/grafico-projecao.png) |

## Painel web

![Navegando pelo painel](imagens/painel-tour.gif)

| | |
|---|---|
| ![Início: entrou, saiu, sobrou e contas](imagens/painel-inicio.jpg) | ![Gráficos: distribuição e saldo até o fim do mês](imagens/painel-graficos.jpg) |
| ![Para onde foi o dinheiro e maiores saídas](imagens/painel-gastos.jpg) | ![Orçamento por categoria com alertas](imagens/painel-orcamento.jpg) |

![Lançamentos agrupados por dia, com busca e filtros](imagens/painel-lancamentos.jpg)

*Telas e gráficos com dados fictícios de demonstração.*

## Arquitetura

![Arquitetura do Bora Contar](imagens/arquitetura.png)

Camadas no backend: `api → services → repositories → models`, com o domínio (entidades, regras,
exceções) no centro e sem dependência de framework.

## Decisões técnicas que valem a conversa

- **A IA escolhe, o Python calcula.** O modelo só decide *qual* ferramenta chamar e com quais
  argumentos (validados com Pydantic). Todo valor da resposta vem dos serviços, já formatado em
  R$. O prompt proíbe número que não veio de ferramenta: a IA não tem como inventar saldo.
- **Leitor de frases antes da IA.** Mensagens inequívocas ("gastei 85 no mercado", "saldo")
  são resolvidas por um parser determinístico, de graça e na hora. Só o resto vai para o
  modelo; se o provedor cair, o parser segue respondendo.
- **Dinheiro sem `float`.** `Decimal` no Python, `NUMERIC(14,2)` no banco, arredondamento
  bancário só nas bordas. Lançamento nunca é apagado: é cancelado, com auditoria de antes e
  depois.
- **Idempotência por mensagem.** Cada mensagem do WhatsApp tem ID único no banco: se o n8n
  reenviar, a resposta é a mesma e nada é lançado duas vezes.
- **Gráfico desenhado no servidor.** matplotlib sem tela, ~0,1–0,3 s por imagem. A imagem vai
  direto para o WhatsApp, não passa pelo modelo. Se o desenho falhar, a resposta em texto chega
  igual.
- **Áudio** é transcrito com vocabulário do domínio ("saldo", "orçamento") e segue o mesmo
  caminho do texto.
- **Isolamento por usuário** em toda consulta, com testes de acesso cruzado. O gráfico e os
  dados da família só aparecem para o responsável do grupo.

As decisões ficam registradas em ADRs (Architecture Decision Records) no repositório privado.

## Qualidade

- **409 testes automatizados:** 302 no backend (unitários com repositórios em memória e
  integração com PostgreSQL real) e 107 no painel (Vitest + Testing Library).
- **CI no GitHub Actions** em todo pull request: ruff (lint e formatação) e mypy estrito,
  pytest com cobertura, bandit e pip-audit, contrato OpenAPI × tipos do front, ESLint,
  TypeScript, build e npm audit, e build das imagens Docker.
- **Agente testado sem rede:** um provedor de IA roteirizado devolve chamadas de ferramenta
  pré-definidas, então o loop do agente é determinístico nos testes.
- **Operação:** backup diário do banco com verificação e retenção (14 diários, 6 mensais),
  restauração testada em banco de rascunho; deploy em Docker Compose atrás de proxy com HTTPS.

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python 3.13, FastAPI, Pydantic, SQLAlchemy 2.0, Alembic, PostgreSQL 17 |
| IA | OpenAI (tool calling e transcrição), por HTTP com provedor plugável |
| Gráficos | matplotlib (servidor), ECharts (painel) |
| Frontend | React, TypeScript, Vite, React Router, TanStack Query, CSS Modules |
| Mensageria | WhatsApp via Evolution API, orquestração no n8n |
| Infra | Docker, Docker Compose, VPS Linux, HTTPS |
| Qualidade | pytest, Hypothesis, Vitest, ruff, mypy, ESLint, bandit, pip-audit, GitHub Actions |

## Como foi construído

Sete sprints, cada uma com plano escrito, critérios de aceite e deploy:

1. Fundação: domínio, banco, API, autenticação, CI
2. Contas, lançamentos, transferências e auditoria
3. Painel React com indicadores e gráficos
4. WhatsApp com leitor de frases, orçamento e grupos familiares
5. Agente de IA com ferramentas e áudio
6. Operação: backup automático e restauração testada
7. Gráficos do sistema como imagem no WhatsApp

## Números

~8,6 mil linhas de Python na aplicação, ~4,6 mil de testes e ~9,2 mil de TypeScript no painel.

---

Feito em Fortaleza por **Paulo Victor**.
