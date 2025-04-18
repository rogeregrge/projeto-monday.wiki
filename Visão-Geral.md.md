# 🧾 Visão Geral

## 📌 Nome do Projeto
Hello World – Integração com monday.com

## 🎯 Objetivo
Este projeto foi criado como parte de um desafio técnico para demonstrar domínio na criação de aplicações conectadas à plataforma monday.com. A proposta envolve o uso do SDK oficial da monday, com leitura de contexto, integração com boards e renderização de views dentro do ambiente da plataforma.

A aplicação serve como base para futuras extensões mais robustas dentro do ecossistema da monday, como automações, widgets, dashboards e formulários personalizados.

## 👨‍💻 Desenvolvedor Responsável
- **Rogério Vidal**  
  GitHub: [@rogeregrge](https://github.com/rogeregrge)

## 🛠️ Tecnologias Utilizadas
- **Frontend**: React + Vite
- **Backend (local)**: Node.js + Express
- **Tunelamento**: ngrok
- **Integração com plataforma**:
  - SDK oficial `monday-sdk-js`
  - API GraphQL da monday

## 📦 Estrutura do Projeto

/src /components → Componentes reutilizáveis React /views → Telas (ex: MainView, SettingsView) /utils → Funções auxiliares para integração index.tsx → Ponto de entrada da aplicação

## 🔗 Funcionalidades Implementadas
- Leitura do contexto atual (ex: `boardId`, `itemId`)
- Query de dados via GraphQL
- Comunicação com o iframe da monday
- Configuração e estruturação usando `monday-cli scaffold`

## 📚 Próximos Passos
- Estender para uma automação customizada
- Adicionar escrita de dados nos boards
- Criar exemplo com formulário dinâmico baseado no schema da coluna
