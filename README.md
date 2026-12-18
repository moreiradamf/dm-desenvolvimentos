# DM Desenvolvimentos

Portfólio em React, TypeScript e Vite, com demonstrações locais e dados fictícios. As interações das demos são descartadas ao fechar ou atualizar a página; não há comunicação com dados reais de clientes.

## Desenvolvimento

```bash
npm install
npm run dev
npm run build
```

## Cloudflare Pages

Conecte este repositório ao Cloudflare Pages. Comando de build: `npm run build`. Diretório de saída: `dist`. Nenhuma variável de ambiente ou banco de dados é necessário.

## Conteúdo

Os projetos do portfólio estão no array `projects` em `src/main.tsx`. Para adicionar uma demonstração, inclua o projeto nesse array e implemente sua interface no componente `Demo`. O link de contato fica na constante `wa` no mesmo arquivo.

Demonstrações são versões simplificadas e não representam dados reais; Íris tem respostas predefinidas e não chama um modelo de IA. Kindora não processa pedidos.
