# Design systems de referência — portfólio de fisioterapia

Extraído em 16/12/2026 a partir dos estilos computados (viewport 1440×900) e do CSS publicado de
[physioasten.at](https://physioasten.at/) e [kins.com](https://kins.com/). Ambos são sites Webflow.

Os dois apontam para direções opostas: **PhysioAsten** é editorial/brutalista (tipo gigante, linhas
pretas, zero arredondamento); **Kins** é acolhedor/produto (tons creme, cantos arredondados, cards
suaves). A seção 3 compara e a seção 4 traz tokens prontos para cada um.

---

## 1. PhysioAsten — "editorial suíço com verde-limão"

### 1.1 Cores

| Token (nome original) | Hex | Uso |
|---|---|---|
| `--dark` | `#1C1C1C` | Texto, linhas do grid, seção escura ("Ablauf") |
| `--bright` | `#FFFFFF` | Fundo padrão, texto sobre foto/verde/escuro |
| `--green` | `#96C11F` | Cor de marca: títulos, links, fundo da seção "Therapien", círculo gigante |
| `--hellgrau` | `#E1E1E1` | Cinza claro de apoio (raro) |
| `--grey` | `#252525` | Variação do escuro |
| `--alpha-dark` | `#1C1C1C26` | Escuro a 15% (overlays) |
| `--alphawhite` | `#FFFFFF40` | Branco a 25% |
| `--fakedark` / `--fakewight` | `#84A81E` / `#B0D157` | Verde mais escuro / mais claro (estados sobre fundo verde) |
| `--crimson`, `--flashy-green`, `--sky-blue` | `#FF0037`, `#BCFC0C`, `#00D4FF` | Definidos mas praticamente não usados |

Na prática a página inteira usa **3 cores**: preto `#1C1C1C`, branco e verde `#96C11F`.
Seções alternam fundo branco → verde chapado → preto chapado.

### 1.2 Tipografia

- **Família única:** `Abcfavorit, Arial, sans-serif` (ABC Favorit, da Dinamo — fonte paga).
- **Pesos:** 400 (quase tudo) e 500 (destaques). Sem bold.
- **Sem letter-spacing**; contraste vem só do tamanho.
- Os tamanhos grandes são **fluidos em `vw`**, os pequenos são fixos em px.

| Papel | Tamanho (CSS) | A 1440px | Line-height | Obs. |
|---|---|---|---|---|
| Display marquee | `20vw` | 288px | 0.90 | Peso 500, faixa rolando sobre a foto do hero ("Ihre Gesundheit in guten Händen.") |
| Display de seção | `12vw` | 173px | 0.85 | "Indikationen,", "Die Therapien:" |
| Título XL | `7vw` | 101px | 0.85–0.88 | |
| Título L | `5vw` | 72px | 1.0 | "Standorte", "Behandlung und Kostenersatz" |
| Título M / links do menu | `3vw` | 43px | 1.0–1.1 | Títulos dos cards de indicação, menu em tela cheia |
| Lead / parágrafo grande | `2vw` | 29px | 1.0–1.3 | Texto "Unser Ansatz" |
| Subtítulo caps | 20px | — | 22px | `text-transform: uppercase` (nomes das terapias, H3/H4) |
| Corpo | 16px | — | 22px | |
| Legenda / meta | 13–14px | — | 1.0–1.3 | Rótulos, numeração "01 / 08", rodapé |

Detalhe tipográfico recorrente: parágrafos grandes começam com **recuo de primeira linha bem largo**
(o texto inicia perto do meio da coluna).

### 1.3 Layout e grid

- **Trilho lateral fixo** à esquerda (~70px): logo na vertical em cima, ícone hambúrguer no meio.
- **Barra superior fixa** em duas linhas: (1) descrição + telefone + e-mail; (2) nome da seção atual
  + contador `01 / 08` em verde.
- **Grid aparente:** as células são separadas por **linhas de 2px sólidas `#1C1C1C`** — tabela de
  preços, cards de indicação, blocos de endereço. Não há sombras nem gaps: a linha é o separador.
- Seções sem padding vertical próprio; cada uma ocupa a tela e muitas usam scroll horizontal /
  sticky (a página tem ~20.000px de altura para 8 seções).
- **Breakpoints:** 479, 767, 991 (max-width) + 1280 e 1440 (min-width).

### 1.4 Forma

- **Raio: 0** em tudo, exceto círculos (`border-radius: 100%`) — bullets pretos dos cards numerados
  e o círculo verde gigante da seção "Ablauf". O banner de cookies é a única pílula (20–30px).
- **Sombras: nenhuma.**
- **Bordas:** 2px sólidas pretas.

### 1.5 Componentes

- **Botão:** retangular, fundo branco, borda 2px preta, texto 16px caps, padding `9px 15px`
  ("OPEN IN GOOGLE MAPS"). Link de texto: verde, sublinhado.
- **Card de indicação:** coluna estreita com bullet preto + número ("● 01"), título verde em `3vw`,
  lista pequena (14px) ancorada no rodapé do card; colunas separadas por linha 2px.
- **Tabela de preços:** cabeçalho de grupo em verde caps, linhas com serviço à esquerda e preço em
  verde à direita, divisórias 2px.
- **Menu:** tela cheia, links em `3vw`; item ativo verde; hover inverte para fundo preto/texto branco.
- **Numeração de seção** (`01 / 08`, `01.`, `02.`) como elemento gráfico em todo lugar.

### 1.6 Movimento

- Easing principal: `cubic-bezier(.23, 1, .32, 1)` (ease-out-quint), `transition: all .7s`.
- Micro: `all .3s`; cor: `.1s`.
- Loader de entrada ("Willkommen bei physioasten/nnk"), marquee de texto gigante guiado pelo scroll,
  texto circular girando, foto P&B em tela cheia no hero.

### 1.7 Imagem

Fotografia de estúdio em fundo branco, pessoas de preto e branco — reforça a paleta de 3 cores.
Fotos das clínicas coloridas, sem tratamento, sem cantos arredondados.

---

## 2. Kins — "creme quente e terracota"

### 2.1 Cores

| Token (nome original) | Hex | Uso |
|---|---|---|
| `--background` | `#FDF8F0` | Fundo da página (creme) |
| `--off-white` | `#F4EFE7` | Texto sobre terracota, superfícies secundárias |
| `--orange` | `#A8583B` | Cor de marca (terracota): logo, botões, links, ícones de check/×, sublinhado de título |
| texto | `#2F2F2F` | Texto principal e títulos |
| texto suave | `#5B5B5B` / `#4B4741` | Texto secundário |
| superfície card | `rgba(245, 238, 226, 0.8)` | Cards de estatística, translúcidos sobre foto |
| branco | `#FFFFFF` | Card em destaque, texto sobre foto |
| borda | `#BFBFBF` / `#F1F1F1` | Contorno 1px de card e divisórias |

### 2.2 Tipografia

- **Títulos:** `"Gt Flexa Standard"` (GT Flexa, Grilli Type — fonte paga), peso 400,
  **letter-spacing −1.47px** fixo, **line-height 1.0**.
- **Corpo/UI:** `Inter` — 400, 500, 600, 700.

| Papel | Fonte | Tamanho / LH | Peso |
|---|---|---|---|
| H1 hero | GT Flexa | 64 / 64 | 400 |
| Número de estatística | GT Flexa | 50 / 50 | 400 |
| Título de bloco | GT Flexa | 40 / 40 | 400 |
| H2 de seção | GT Flexa | 34 / 34 | 400 |
| Título de card / passo | GT Flexa | 24 / 24 | 400 |
| Corpo | Inter | 16 / 22.4 (1.4) | 400 · 700 para ênfase inline |
| Corpo pequeno / nav | Inter | 14 / 19.6 (1.4) | 400–500 |
| Legenda | Inter | 12 / 16.8 | 500–600 |
| Botão | Inter | 16 / 20 | 500–600 |

Escala fixa em px (não fluida), títulos centralizados; H2 leva um **sublinhado curto terracota**
sob a primeira palavra.

### 2.3 Layout e espaçamento

- **Seção padrão** (`.sectioncontainer`): `padding: 64px 5vw` (≈71px lateral a 1440). Rodapé: 80px/32px.
- Conteúdo centralizado, largura fluida com margem de 5%; blocos de texto estreitos (~520px) centrados.
- **Hero:** foto em cartão com cantos arredondados inserido na página (não sangra até a borda), 720px
  de altura, texto branco no canto inferior esquerdo + campo de CEP com botão acoplado.
- Ritmo: seção de texto centrado → cartão de imagem grande → grade de cards.
- **Breakpoints:** 479, 767, 991.

### 2.4 Forma

- **Raios:** 30px (cartões grandes, fotos, pílulas) · 20px (cards médios) · 10px (botões, inputs) · 7px / 2px (detalhes).
- **Sombra:** quase inexistente — única ocorrência `0 0 50px rgba(0,0,0,.1)` (card branco em destaque).
  A hierarquia vem de tom de fundo, não de elevação.
- **Bordas:** 1px `#BFBFBF` no card "neutro"; card em destaque é branco sem borda.

### 2.5 Componentes

- **Botão primário:** fundo `#A8583B`, texto branco, raio 10px, padding `8px 20px`, Inter 16/500.
- **Botão pílula (banner):** raio 30px, padding `15px 25px`; variante outline com borda 2px terracota.
- **Input + botão acoplado:** campo transparente sobre a foto com ícone de lupa; botão com raio só à
  direita (`0 10px 10px 0`).
- **Cards de comparação:** dois cards lado a lado — "outros" com contorno 1px e ícones ×; "nós" em
  branco, com logo e checks. Listas em Inter 14–16.
- **Cards de estatística:** 4 em linha, sobrepostos à base de uma foto grande, fundo creme
  translúcido, raio 20px, número em 50px + legenda centrada de 2–3 linhas com trecho em bold.
- **Passo a passo:** linha vertical com pontos pretos, título GT Flexa 24px + parágrafo, ao lado de
  mockup de celular em cartão creme.
- **Faixa de logos** (marquee) em cinza/monocromático.
- **Cards de especialidade:** foto com raio 20–30px, título centrado abaixo, descrição curta.
- **Nav:** logo à esquerda, links com chevron ao centro, telefone + botão à direita; fundo creme.

### 2.6 Movimento

Discreto: `transform/box-shadow/background 120–150ms ease`, `background-color .2s ease`,
`all .3s`. Sem easings customizados nem animação de scroll marcante.

### 2.7 Imagem

Fotografia lifestyle quente (casa, luz natural, plantas, madeira), sempre em cantos arredondados.
A paleta das fotos casa com o creme/terracota da interface.

---

## 3. Comparação rápida

| | PhysioAsten | Kins |
|---|---|---|
| Sensação | Ousado, editorial, "estúdio de design" | Acolhedor, confiável, "produto de saúde" |
| Paleta | Preto + branco + verde-limão | Creme + grafite + terracota |
| Tipografia | 1 grotesca, tamanhos em `vw` até 288px | Display suave + Inter, escala fixa até 64px |
| Raio | 0 (ou círculo perfeito) | 10 / 20 / 30px |
| Separação | Linhas 2px pretas | Tom de fundo e espaço em branco |
| Sombra | Nenhuma | Quase nenhuma |
| Movimento | Protagonista (marquee, sticky, loader) | Coadjuvante (hover 150ms) |
| Navegação | Trilho lateral + menu tela cheia | Barra superior clássica |
| Fotos | Estúdio, P&B, sem cantos | Lifestyle quente, arredondadas |
| Risco | Performance/acessibilidade com tanta animação; texto pequeno (13–14px) | Pode ficar genérico sem uma assinatura visual |

---

## 4. Tokens prontos (CSS)

```css
/* ===== Tema A — PhysioAsten ===== */
:root[data-theme="asten"] {
  --color-bg: #ffffff;
  --color-fg: #1c1c1c;
  --color-brand: #96c11f;
  --color-brand-dark: #84a81e;
  --color-brand-light: #b0d157;
  --color-muted: #e1e1e1;
  --color-overlay: #1c1c1c26;

  --font-display: "ABC Favorit", Arial, sans-serif;
  --font-body: "ABC Favorit", Arial, sans-serif;
  --weight-regular: 400;
  --weight-medium: 500;

  --text-marquee: 20vw;   /* lh .90 */
  --text-display: 12vw;   /* lh .85 */
  --text-h1: 7vw;         /* lh .88 */
  --text-h2: 5vw;         /* lh 1   */
  --text-h3: 3vw;         /* lh 1   */
  --text-lead: 2vw;       /* lh 1.3 */
  --text-caps: 20px;      /* lh 22px, uppercase */
  --text-body: 16px;      /* lh 22px */
  --text-small: 14px;     /* lh 18px */
  --text-micro: 13px;

  --radius: 0;
  --radius-round: 100%;
  --border: 2px solid var(--color-fg);
  --shadow: none;

  --ease: cubic-bezier(.23, 1, .32, 1);
  --dur-slow: .7s;
  --dur: .3s;
  --dur-fast: .1s;

  --rail-width: 70px;
}

/* ===== Tema B — Kins ===== */
:root[data-theme="kins"] {
  --color-bg: #fdf8f0;
  --color-surface: #f4efe7;
  --color-surface-glass: rgba(245, 238, 226, .8);
  --color-card: #ffffff;
  --color-fg: #2f2f2f;
  --color-fg-muted: #5b5b5b;
  --color-brand: #a8583b;
  --color-border: #bfbfbf;
  --color-border-soft: #f1f1f1;

  --font-display: "GT Flexa", "Times New Roman", sans-serif;
  --font-body: "Inter", sans-serif;
  --tracking-display: -1.47px;

  --text-h1: 64px;        /* lh 1 */
  --text-stat: 50px;
  --text-h2-lg: 40px;
  --text-h2: 34px;
  --text-h3: 24px;
  --text-body: 16px;      /* lh 1.4 */
  --text-small: 14px;     /* lh 1.4 */
  --text-micro: 12px;

  --radius-lg: 30px;
  --radius-md: 20px;
  --radius-sm: 10px;
  --border: 1px solid var(--color-border);
  --shadow-soft: 0 0 50px rgba(0, 0, 0, .1);

  --section-pad-y: 64px;
  --section-pad-x: 5vw;

  --ease: ease;
  --dur: .15s;
}
```

Breakpoints comuns aos dois (padrão Webflow): `479px`, `767px`, `991px`
(+ `1280px` e `1440px` no PhysioAsten).

---

## 5. Observações para o projeto

- **Fontes são licenciadas.** ABC Favorit (Dinamo) e GT Flexa (Grilli Type) exigem compra. Substitutos
  gratuitos a testar: para a Favorit, uma grotesca geométrica como *Schibsted Grotesk* ou
  *Instrument Sans*; para a GT Flexa, *Bricolage Grotesque* ou *Familjen Grotesk*. Inter é livre.
- **Use como referência, não como cópia.** Paleta, logotipo, fotos e textos são das marcas; o que se
  aproveita é a estrutura (escala, grid, proporções, padrões de componente).
- **Acessibilidade:** o verde `#96C11F` sobre branco tem contraste baixo para texto pequeno (o site
  o usa em preços de 14px) — reserve-o para títulos grandes ou use-o como fundo com texto escuro.
  A terracota `#A8583B` sobre creme passa bem para texto normal.
- **O que não foi medido:** estados de hover/foco de cada componente, versão mobile e as páginas
  internas — a extração cobriu só a home de cada site em desktop.
