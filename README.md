# Acervo Vivo — Museu Digital da Memória Afro-Brasileira

Site autoral desenvolvido como trabalho acadêmico, a partir da leitura do artigo
**“The Dilemmas of Digital Patrimonialization: The Digital Museum of African and
Afro-Brazilian Memory”**, de Livio Sansone (*History in Africa*, v. 40, 2013, p. 257–273), e da
análise do [Museu Afro Digital da UFBA](https://museuafrodigital.ufba.br/).

O site trata da história e da cultura afro-brasileira pelo ângulo dos **registros históricos**:
como se forma um acervo, quem autoriza a exibição de uma imagem e por que a Lei nº 10.639/2003
não se cumpre sem documentos digitalizados e acessíveis.

> **Aviso.** *Acervo Vivo* não é uma instituição real e não reproduz o museu da UFBA. É um
> exercício acadêmico de interpretação. Todas as “peças do acervo” são gráficos SVG autorais
> criados para este projeto — **nenhuma fotografia de terceiros foi utilizada**.

---

## Conceito

O artigo de Sansone descreve quatro políticas de formação de acervo — **repatriação digital**,
**doação digital**, **etnografia digital** e **generosidade digital** — e um impasse central: o
dever de preservar a memória coletiva contra o direito de cada pessoa de controlar a própria
imagem.

O site traduz isso em uma decisão de projeto: o elemento visual que se repete em todas as páginas
é a **ficha catalográfica**. Toda peça aparece acompanhada dos campos que a tornam recuperável —
proveniência, suporte, resolução e, sobretudo, **situação de direitos**. A tese da home é que
*o que não é indexado não é lembrado*: os termos que os arquivos brasileiros historicamente não
usaram (raça, cor, racismo, negro, África) aparecem marcados em ocre como acréscimos ao índice.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Apresentação, o problema do índice, os quatro modos de formar acervo, destaques e exposições |
| `acervo.html` | 8 registros catalogados por tipo de suporte, com ficha completa em modal e índice geral em tabela |
| `linha-do-tempo.html` | Cronologia 1838–2013 da memória afro-brasileira pelo ângulo do arquivo |
| `exposicoes.html` | Três exposições virtuais e as perguntas de curadoria que elas levantam |
| `lei-10639.html` | O que a lei determina, o que mudou em 2008 e como usar o acervo em sala |
| `participe.html` | Doação digital, código de conduta, formulário, sobre o projeto e referências |

## Tecnologias

- **HTML5 semântico** — `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`,
  hierarquia de títulos, `lang="pt-BR"`, `alt` descritivo em todas as imagens.
- **CSS3 autoral** (`css/estilo.css`) — sistema de tokens em custom properties, tematização do
  Bootstrap pela sua própria API de variáveis, grid CSS nas fichas, `clamp()` na escala
  tipográfica, `@media` de impressão e de movimento reduzido.
- **Bootstrap 5.3.3** — grid responsivo e componentes, com **cópia local** em
  `vendor/bootstrap/`.
- **SVG autoral** — 12 gráficos criados para o projeto (marca, padrão de fundo e 11
  “digitalizações”).

Não há JavaScript autoral no projeto. O único script carregado é o `bootstrap.bundle.min.js`
oficial, necessário para os componentes acionados por atributos `data-bs-*`.

**O site funciona inteiramente offline.** Bootstrap e fontes estão versionados em `vendor/`, sem
nenhuma requisição a CDN — verificado renderizando as páginas com o acesso à rede bloqueado.

### Componentes do Bootstrap utilizados

Grid responsivo (`container`, `row`, `col-*`, `row-cols-*`, `offset-*`), navbar com `collapse` e
`dropdown`, cards, modal, accordion, carousel, offcanvas, tabelas responsivas, formulários,
alerts, badges, list group, breadcrumb, pagination, progress e utilitários de espaçamento,
flexbox, cor, borda e visibilidade.

### Personalização do tema

O tema não usa as cores padrão do framework. As variáveis do Bootstrap são redefinidas em
`css/estilo.css`:

```css
:root {
  --bs-body-bg:       var(--mad-papel);   /* branco-frio de mesa de scanner */
  --bs-primary:       #1d3fa8;            /* anil de azulejo */
  --bs-border-radius: 0;
  --bs-body-font-family: var(--mad-corpo);
}
```

Os componentes são customizados pela API de custom properties do próprio Bootstrap
(`--bs-btn-*`, `--bs-accordion-*`, `--bs-nav-pills-*`, `--bs-card-*`), sem sobrescritas com
`!important`.

**Tipografia:** `Archivo` (grotesca condensada) nos títulos, `Spectral` (serifa de tela) no corpo
e `IBM Plex Mono` nos metadados — a inversão do par habitual é proposital: os títulos funcionam
como rótulo de caixa de arquivo e o corpo é otimizado para leitura longa.

## Estrutura

```
museu-digital-afro/
├── index.html
├── acervo.html
├── linha-do-tempo.html
├── exposicoes.html
├── lei-10639.html
├── participe.html
├── css/
│   └── estilo.css
├── img/
│   ├── marca-acervo-vivo.svg
│   ├── favicon.svg
│   ├── padrao-trama.svg
│   └── scan-01.svg … scan-11.svg
├── vendor/
│   ├── bootstrap/
│   │   ├── bootstrap.min.css
│   │   └── bootstrap.bundle.min.js
│   └── fontes/
│       ├── fontes.css
│       └── *.woff2            (16 arquivos, subsets latin e latin-ext)
└── README.md
```

## Como abrir localmente

O projeto é estático: basta abrir `index.html` no navegador. Não há build, dependências a
instalar nem necessidade de conexão com a internet — o Bootstrap e as fontes estão na pasta
`vendor/`.

Para servir por HTTP (opcional):

```bash
python -m http.server 8000     # ou
npx serve .
```

## Publicar no GitHub Pages

1. Faça o push do repositório (ver abaixo).
2. No GitHub, vá em **Settings → Pages**.
3. Em *Source*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
4. Salve. O site fica disponível em `https://<usuario>.github.io/<repositorio>/`.

## Enviar para o GitHub

O repositório local já está inicializado e com os commits feitos. Para publicar:

```bash
# 1. Crie um repositório vazio em github.com/new (sem README, sem .gitignore)
# 2. No diretório do projeto:
git remote add origin https://github.com/<usuario>/<repositorio>.git
git branch -M main
git push -u origin main
```

## Acessibilidade

Atalho “pular para o conteúdo”, marcos ARIA na navegação, `aria-current` na página ativa, foco
visível em ocre, contraste mínimo AA, imagens com texto alternativo descritivo, tabelas com
`caption` e `scope`, e respeito a `prefers-reduced-motion`.

## Referências

- SANSONE, Livio. “The Dilemmas of Digital Patrimonialization: The Digital Museum of African and
  Afro-Brazilian Memory”. *History in Africa*, v. 40, 2013, p. 257–273.
  [doi:10.1017/hia.2013.4](https://doi.org/10.1017/hia.2013.4)
- SANSONE, Livio. *Blackness Without Ethnicity: Creating Race in Brazil*. Nova York: Palgrave, 2003.
- SANTOS, Myrian Sepúlveda dos. “Museums Without a Past: The Brazilian Case”.
  *International Journal of Cultural Studies*, v. 6, n. 2, 2003, p. 180–201.
- SCHWARCZ, Lilia Moritz. *The Spectacle of the Races*. Nova York: Farrar, Straus and Giroux, 1996.
- WILLIAMS, Daryle. *Culture Wars in Brazil: The First Vargas Regime, 1930–1945*. Duke University Press, 2001.
- BRASIL. *Lei nº 10.639, de 9 de janeiro de 2003*; *Lei nº 11.645, de 10 de março de 2008*.
- [Museu Afro Digital — UFBA](https://museuafrodigital.ufba.br/)

A lista completa está em `participe.html#referencias`.

## Licença

Conteúdo textual e gráficos SVG autorais sob
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-BR) — citar é necessário, pagar
não.

Software de terceiros incluído em `vendor/`, redistribuído sob suas respectivas licenças:

| Componente | Licença |
|---|---|
| Bootstrap 5.3.3 | MIT — © 2011–2024 The Bootstrap Authors |
| Archivo, Spectral, IBM Plex Mono | SIL Open Font License 1.1 |
