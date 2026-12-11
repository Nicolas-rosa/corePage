# Core Page

Template front-end em React para montar sites institucionais e landing pages. A estrutura separa páginas e componentes reutilizáveis dos textos e dados de exemplo, facilitando adaptar o ponto de partida a diferentes projetos.

> Este repositório contém uma base de interface, não um produto pronto. Substitua os textos, imagens, contatos e conteúdos legais de exemplo antes de publicar. O formulário não possui integração com backend.

## O que inclui

- Páginas de início, sobre, itens/serviços, conteúdo, FAQ, contato e privacidade
- Componentes reutilizáveis em `src/components/`
- Conteúdo de demonstração centralizado em `src/data/siteContent.js`
- Estilos e tokens visuais em `src/styles.css` e `src/tokens/tokens.css`

## Tecnologias

React, Vite, JavaScript e CSS.

## Executar localmente

Requisitos: Node.js 18+ e npm.

```bash
git clone https://github.com/Nicolas-rosa/corePage.git
cd corePage
npm install
npm run dev
```

Abra `http://localhost:5173`.

Para gerar e visualizar a versão de produção:

```bash
npm run build
npm run preview
```

## Personalizar

Comece por `src/data/siteContent.js`, atualizando a identidade, navegação, serviços, artigos, FAQ e contato. Em seguida, ajuste os tokens e estilos da interface conforme a identidade visual do projeto. As rotas atuais estão definidas em `src/App.jsx`.

A integração de formulários, a política de privacidade definitiva e outros serviços de backend precisam ser implementados para cada uso real.