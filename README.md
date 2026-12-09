# FemmeFin Independente

Tela de visão geral do projeto de Fintech da FIAP, recriada a partir do protótipo da Fase 2. O painel apresenta dados fictícios de outubro de 2026.

## Abrir

Extraia o ZIP inteiro e abra o arquivo `index.html` no navegador. O CSS do Tailwind já está compilado. A página funciona offline e usa HTML e CSS.

O menu permite navegar entre seções do próprio painel. Os demais itens reproduzem a estrutura visual do protótipo.

## Regenerar o CSS do Tailwind

Para editar o HTML no VS Code e recompilar as classes do Tailwind CSS 3.4.19, execute a partir da pasta do projeto:

```bash
npx --yes tailwindcss@3.4.19 -c tailwind/tailwind.config.cjs -i tailwind/entrada.css -o css/tailwind.css --minify
```
