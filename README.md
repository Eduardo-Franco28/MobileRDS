<p align="center">
  <img src=".github/logo.svg" width="480" alt="Lista de Tarefas">
</p>

# Lista de Tarefas

App mobile de lista de tarefas que consome uma API REST: criar, editar, concluir e remover tarefas, com estados de carregamento, lista vazia e erro.

## Stack

- React Native com Expo e TypeScript

## Arquitetura

- `src/components`: formulário, lista, item, cabeçalho e rodapé
- `src/hooks/useTasks.ts`: estado das tarefas
- `src/service/taskApi.ts`: chamadas à API
- `src/styles` e `src/types`: tema e tipos

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `npm install` | instala as dependências |
| `npm start` | inicia o Expo (abra no Expo Go pelo QR Code) |
| `npm run android` | abre no emulador Android |
| `npm run web` | abre no navegador |
