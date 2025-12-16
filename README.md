# Trabalho Acadêmico – Lista de Tarefas com Elixir e Phoenix LiveView

**Aluno:** Daniel Lindoso Penha  
**Disciplina:** Programação Funcional / Desenvolvimento Web  
**Tecnologia:** Elixir + Phoenix LiveView  

## 1. Introdução
Este trabalho apresenta o desenvolvimento de uma aplicação web simples de lista de tarefas (Todo List),
utilizando a linguagem Elixir e o framework Phoenix com LiveView.

O objetivo é demonstrar conceitos de programação funcional, gerenciamento de estado em memória
e interfaces reativas sem uso direto de JavaScript.

## 2. Tecnologias Utilizadas
- Elixir
- Phoenix Framework
- Phoenix LiveView
- HTML + TailwindCSS (gerado pelo Phoenix)

## 3. Funcionamento da Aplicação
A aplicação permite:
- Visualizar uma lista inicial de tarefas
- Digitar uma nova tarefa
- Adicionar tarefas dinamicamente sem recarregar a página

Toda a lógica é feita em memória utilizando LiveView.

## 4. Estrutura do Projeto
- `lib/elixir_todo_list_web/live/todo_live.ex` – Lógica principal do LiveView
- `config/` – Configurações do projeto
- `mix.exs` – Dependências e configuração do projeto

## 5. Como Executar o Projeto
```bash
mix deps.get
mix phx.server
```
Acesse: http://localhost:4000

## 6. Conclusão
O projeto demonstra com sucesso o uso do Phoenix LiveView para criação de aplicações web reativas
utilizando programação funcional, atendendo aos objetivos propostos para o trabalho.

---
