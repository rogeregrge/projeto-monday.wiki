# 🔌 Integração com a monday.com

## SDK Utilizado
`monday-sdk-js`

## Comandos de inicialização
```bash
npx @mondaydotcomorg/monday-cli scaffold run
```

## Permissões necessárias
- boards:read
- users:read
- updates:write (para interações)

## Exemplos de uso
```ts
import mondaySdk from "monday-sdk-js";
const monday = mondaySdk();

monday.api(`query { me { name } }`).then(res => console.log(res));
```

## BoardId via Context
```ts
monday.get("context").then(res => {
  const boardId = res.data.boardId;
});
```