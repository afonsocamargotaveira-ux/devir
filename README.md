# LexBrasil — versão Next.js (Vercel)

Esta é a mesma ferramenta de pesquisa de legislação do `app.py` original
(Streamlit), reescrita como um app **Next.js** para rodar na **Vercel**.
Streamlit depende de um processo Python de longa duração e não roda em
funções serverless, então a lógica foi portada para:

- **Frontend**: React (App Router do Next.js), reproduzindo o mesmo
  layout (barra lateral verde/dourado, cartões de resultado, etc.).
- **Backend**: duas API routes serverless:
  - `POST /api/buscar` — consulta o Portal de Legislação da Câmara dos
    Deputados e faz o parsing do HTML (equivalente a `buscar_camara()`,
    trocando `requests`/`BeautifulSoup` por `fetch`/`cheerio`).
  - `POST /api/gerar-docx` — gera o arquivo Word de resultados
    (equivalente a `gerar_docx()`, trocando `python-docx` pelo pacote
    `docx` do npm).

Toda a lógica de negócio (sintaxe de busca, parâmetros enviados ao
Portal da Câmara, extração de título/ementa/situação, geração do
`.docx`) foi mantida fiel ao script original — veja os comentários em
`lib/camara.ts` e `lib/gerarDocx.ts` indicando de qual função do
`app.py` cada trecho foi portado.

## Rodando localmente

```bash
npm install
npm run dev
```

Abra http://localhost:3000.

## Publicando na Vercel

1. Crie um repositório Git com esta pasta e envie para o GitHub (ou
   use `vercel` CLI diretamente).
2. Na Vercel, clique em **Add New → Project**, importe o repositório
   (o Next.js é detectado automaticamente — não é necessário nenhuma
   configuração extra).
3. Deploy. Não há variáveis de ambiente obrigatórias.

Ou, via CLI, dentro desta pasta:

```bash
npm i -g vercel
vercel
```

## Diferenças importantes em relação à versão Streamlit

- **Sem `st.session_state`**: o estado da última busca é mantido no
  estado do componente React (`useState`) durante a sessão do
  navegador.
- **Sem `st.cache_data`**: a Vercel não mantém um processo persistente
  entre requisições, então cada busca consulta o Portal da Câmara
  novamente. Se quiser cache, dá para adicionar Vercel KV/Redis mais
  tarde.
- **Limite de tempo das funções serverless**: o slider de "máximo de
  páginas" foi limitado a 8 (em vez de 10) e `maxDuration` das rotas
  foi definido em `route.ts`, para reduzir o risco de timeout em
  buscas grandes. Se seu plano Vercel permitir, esse limite pode ser
  ajustado em `app/api/buscar/route.ts`.
- **Logo**: o `app.py` original tentava carregar `assets/logo.jpg`. Se
  você tiver uma logo, coloque-a em `public/logo.jpg` e adicione
  `<img src="/logo.jpg" />` no cabeçalho de `app/page.tsx`.

## Estrutura

```
lib/constants.ts     -> constantes (tipos de norma, situações, cores)
lib/camara.ts         -> montarTermoBusca() + buscarCamara() (scraping)
lib/gerarDocx.ts       -> geração do .docx
app/api/buscar/route.ts       -> endpoint de busca
app/api/gerar-docx/route.ts   -> endpoint de download do Word
app/page.tsx           -> UI (sidebar + resultados)
app/globals.css        -> estilos (mesma paleta verde/dourado do original)
```
