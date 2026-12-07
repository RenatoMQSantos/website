# website

Landing page no estilo agência, baseada no tema [Agency do Start Bootstrap](https://startbootstrap.com/theme/agency), portada para React com Create React App.

Projeto de estudo (2020). A estrutura de páginas (`PageWrapper`) e a seção inicial (`Home`) estão em React. CSS, JavaScript e imagens do tema ficam em `public/`.

## Estrutura

- `src/App.js`: monta a página.
- `src/components/PageWrapper.js`: cabeçalho, navegação e rodapé.
- `src/components/Pages/Home.js`: seção de abertura (masthead).
- `public/`: arquivos estáticos do tema (Bootstrap, jQuery, CSS, imagens).

## Como rodar

Requer Node.js.

```bash
npm install
npm start      # http://localhost:3000
npm run build  # gera a versão de produção em build/
```
