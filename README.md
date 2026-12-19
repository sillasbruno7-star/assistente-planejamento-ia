# Assistente de Planejamento com IA e Notion

Projeto final do bootcamp da DIO utilizando um assistente de planejamento com IA e um Planner relacional no Notion.

## 1. O Problema e o Diferencial
Muitas pessoas abandonam metas de médio e longo prazo por não conseguirem transformar um objetivo amplo em tarefas práticas e revisáveis. Este assistente resolve esse problema unindo **um Planner relacional no Notion** (para centralizar plano de ação, obstáculos e revisões) com **habilidades reutilizáveis de IA** (instruções prontas que padronizam o método sem precisar reescrever prompts a cada conversa).

## 2. Recursos Utilizados e Por Que
- **Notion (Plano gratuito):** usado para construir as quatro bases de dados relacionais com Rollup de progresso automático (`Tarefas` → `Status` → percentual concluído).
- **IA Generativa (Gemini / ChatGPT):** usada para executar as habilidades de planejamento, esclarecer objetivos vagos e sugerir ajustes práticos com base nas respostas do usuário.

## 3. Estrutura do Planner no Notion
- **Objetivos:** metas, `Status`, `Prazo Final`, `Data de Revisao` e Rollup `Progresso` (calculado automaticamente a partir das tarefas vinculadas).
- **Tarefas:** ações práticas vinculadas ao objetivo (`Etapa`, `Prioridade`, `Status`, `Data de Inicio` e `Prazo`).
- **Obstáculos:** mapeamento de bloqueios potenciais com `Impacto`, `Plano B` e relação com `Objetivos`.
- **Revisões:** registro periódico (`Data`, `Avanços`, `Travamentos`, `Próximo Ajuste` e relação com `Objetivos`).

## 4. Habilidades e Instruções Aplicadas

### Habilidade 1: `clarificar-objetivo`
- **O que faz:** transforma um objetivo vago em uma meta mensurável, com escopo, critério de sucesso e data de revisão, antes de gerar qualquer plano de estudos.
- **Instruções aplicadas:**
  > Atue como um assistente de planejamento. Antes de gerar qualquer plano de ação completo, faça no máximo 4 perguntas estratégicas para definir: (1) nível atual e foco/escopo, (2) critério concreto de sucesso, (3) prazo e disponibilidade semanal realista e (4) data de revisão.

### Habilidade 2: `revisar-progresso`
- **O que faz:** analisa o avanço registrado no Planner, identifica travamentos e propõe um único ajuste prático para o próximo ciclo.
- **Instruções aplicadas:**
  > Com base nas tarefas concluídas, nos obstáculos enfrentados e no percentual de progresso atual, resuma os avanços da semana, aponte o principal travamento e sugira um único ajuste concreto e realista para a próxima semana.

## 5. Demonstração Prática (Caso Fictício)
**Objetivo:** *Certificação de inglês B2 em 6 meses para entrevistas tech.*

### Planner no Notion (`planner.png`)
![Print do Planner no Notion](planner.png)

### Teste da habilidade `clarificar-objetivo` (`habilidade.png`)
![Print da habilidade respondendo](habilidade.png)
