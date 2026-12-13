# Painel de inglês · demonstração

Aplicativo independente de estudo de inglês em português, com cartões de exemplo, gramática, expressões, revisão em três blocos, leitura, escrita, tradução, speaking, listening, cenas de ditado e pistas animadas de vocabulário C1.

Baixe e extraia [`7-1-painel-ingles-demo-source.zip`](7-1-painel-ingles-demo-source.zip) para obter todo o código e os arquivos de mídia. Abra a pasta extraída no terminal:

```sh
npm ci
npm run dev
```

Use Node.js 22 ou mais recente. `npm run build` gera o site estático em `dist/`; `npm run preview` serve o build para teste local. As rotas usam `#`, então o build também funciona em uma subpasta. O projeto não inclui configuração de deploy.

Não há conta, servidor, rastreamento, baralhos pessoais ou progresso importado. Marcações desta demo ficam no armazenamento local do navegador. A demo não acessa o Anki.

## Créditos

- [VOA Learning English](https://learningenglish.voanews.com/p/6861.html), *Let's Learn English*. Imagens e trechos editados para os exercícios. Os créditos de cada lição aparecem na aba Cenas. O áudio de shadowing vem da mesma coleção.
- [U.S. Geological Survey](https://www.usgs.gov/media/videos/may-18-1980-mount-st-helens-eruption-stories-usgs-scientists), depoimentos sobre a erupção do Monte Santa Helena. A fonte indica domínio público. Trechos editados para o ditado.
- [Cambridge Dictionary](https://dictionary.cambridge.org/) é a referência para os sentidos marcados como C1. As frases e animações são próprias.

Os créditos não indicam patrocínio ou aprovação das fontes.
