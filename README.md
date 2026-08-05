# Essenza Estética — site portfólio

Site estático demonstrativo da Vitrine Beleza Digital, pronto para GitHub e Vercel.

## Estrutura

- `index.html`: página inicial.
- `servicos/index.html`: página de serviços e valores.
- `assets/images/`: seis imagens WebP otimizadas.
- `vercel.json`: URLs limpas, barra final e cache das imagens.

O projeto não usa WordPress nem banco de dados. O Vite é usado somente para prévia local e para gerar a pasta final de publicação.

## Publicar no GitHub

1. Crie um repositório vazio no GitHub.
2. Envie todos os arquivos e pastas deste pacote para a raiz do repositório.
3. Confirme que `index.html`, `servicos`, `assets`, `package.json` e `vercel.json` aparecem na raiz.

## Publicar na Vercel

1. Entre em `vercel.com` e escolha **Add New > Project**.
2. Importe o repositório do GitHub.
3. A Vercel reconhecerá o Vite e preencherá automaticamente o comando `npm run build` e a pasta `dist`.
4. Mantenha o diretório raiz como `./` e clique em **Deploy**.

A página principal abrirá em `/` e os serviços em `/servicos/`.

## Personalização rápida

Nos dois arquivos HTML, procure por `CONFIGURAÇÃO RÁPIDA`.

Na página inicial é possível alterar em um único bloco:

- nome da marca e da profissional;
- cidade, dias e horários de atendimento;
- WhatsApp e mensagem automática;
- Instagram e Google Maps;
- cores e nomes dos arquivos de imagem.

Na página de serviços, o mesmo bloco centraliza marca, WhatsApp, cores e imagens.

O WhatsApp atual é `5511965125105`. Cursos e Mentoria não fazem parte deste projeto.

## Abrir e testar no computador

Com Node.js instalado, execute na pasta do projeto:

```bash
npm install
npm run dev
```

Para gerar a mesma versão de produção usada pela Vercel:

```bash
npm run build
```

## Trocar as imagens

Substitua os arquivos dentro de `assets/images` mantendo os mesmos nomes:

- `essenza-hero.webp`
- `essenza-sobre.webp`
- `essenza-espaco.webp`
- `essenza-facial.webp`
- `essenza-corpo.webp`
- `essenza-sobrancelha.webp`

Use WebP para manter o carregamento leve.
