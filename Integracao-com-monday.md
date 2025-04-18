# 🔌 Integração com a monday.com

## SDK Utilizado
[`monday-sdk-js`](https://github.com/mondaycom/monday-sdk-js)

## Instalação do SDK
```bash
npm install monday-sdk-js
```

## Permissões necessárias (configuradas no ambiente de desenvolvedor)
- `boards:read`
- `users:read`
- `updates:write`

## Exemplos de uso
```ts
import mondaySdk from "monday-sdk-js";
const monday = mondaySdk();

monday.api(`query { me { name } }`).then(res => {
  console.log(res);
});
```

## Leitura do boardId via Context
```ts
monday.get("context").then(res => {
  const boardId = res.data.boardId;
});
```

## Observações
- A aplicação foi criada manualmente, sem uso do `monday-cli scaffold`.
- A integração é feita via **iframe** utilizando o SDK da monday para comunicação entre o front-end e a plataforma.
- Todas as configurações (URLs, permissões, visualizações) foram ajustadas diretamente no painel de desenvolvedor da monday.com.