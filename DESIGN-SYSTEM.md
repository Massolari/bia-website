# Design system: Rosé clássico

Identidade romântica e delicada para o site de maquiagem e penteado da Beatriz Massolari:
rosa suave, serifa elegante nos títulos e muito respiro. Os valores ficam em `tokens.css`;
o `styles.css` usa apenas esses tokens (nada de cor ou fonte solta no código).

## Cores

| Token | Valor | Uso |
| --- | --- | --- |
| `--color-blush-100` / `--color-bg` | `#FBEFF1` | Fundo geral |
| `--color-blush-200` / `--color-chip-bg` | `#F6CFD8` | Pétala: seções rosa, selos |
| `--color-blush-300` / `--color-photo-ring` | `#F3B7C4` | Moldura das fotos redondas |
| `--color-rose-400` / `--color-accent` | `#C75B7A` | Detalhes decorativos (bordas, seta de rolagem). Não usar em texto pequeno |
| `--color-rose-600` / `--color-brand` | `#A8305A` | Títulos, preços, botão principal, ícones de lista |
| `--color-rose-800` / `--color-brand-hover` | `#7D2143` | Hover do botão, preços alternativos, texto de selo |
| `--color-plum-900` / `--color-text` | `#3B2129` | Texto principal |
| `--color-plum-700` / `--color-text-muted` | `#6E4F58` | Texto secundário, legendas |
| `--color-white` / `--color-surface` | `#FFFFFF` | Cartões e seções brancas |

Contraste: o rosa da marca (`#A8305A`) e o texto secundário (`#6E4F58`) passam de 4,5:1 sobre
o rosa pétala, então podem ser usados em texto de qualquer tamanho. Por isso nenhum fundo de seção
fica mais escuro que `#F6CFD8`; o `#F3B7C4` serve só para molduras. O `#C75B7A` fica só para
elementos decorativos.

Fundos de seção (sobre a imagem `fundo.png`): `--section-white`, `--section-rose`,
`--section-blush`, `--section-powder` e `--section-deep` (rodapé). Alterne rose, blush e powder
entre serviços consecutivos.

## Tipografia

- Títulos: **Cormorant Garamond** 600 (`--font-display`), altura de linha `--leading-tight`.
- Texto: **Montserrat** 300 a 500 (`--font-body`).
- Escala: `--title-lg` 2.5rem (títulos de seção), `--title-md` 2rem (nome do serviço),
  `--title-sm` 1.5rem, `--price-lg` 2.5rem, `--text-lg` 1.1rem, `--text-md` 1.05rem,
  `--text-base` 1rem, `--text-sm` 0.95rem, `--text-xs` 0.85rem.
- Abaixo de 480px a escala diminui sozinha (definida em `tokens.css`).

## Espaçamento, raios e sombras

- Espaços: `--space-1` (4px) a `--space-10` (80px). Seções usam `--space-9` na vertical.
- Larguras: `--width-text` 600px (serviços, contato), `--width-wide` 700px (sobre, política).
- Raios: `--radius-sm` 10px (fotos da galeria, notas), `--radius-md` 18px (cartões, imagens
  grandes), `--radius-pill` (botões e selos), `--radius-round` (fotos de perfil).
- Sombras: `--shadow-sm` (fotos pequenas), `--shadow-md` (destaques), `--shadow-brand` (hover
  do botão).

## Componentes

- **Botão principal** (`.whatsapp-btn`): fundo `--color-brand`, texto branco, formato pílula;
  no hover escurece para `--color-brand-hover` e sobe 2px.
- **Selo de local** (`.service-location`): pílula branca translúcida com texto
  `--color-chip-text`. Ex.: "Vou até você", "Atendimento no meu espaço".
- **Nome e preço do serviço** (`.service-name`, `.service-price`): Cormorant em
  `--color-brand`; preços alternativos em Montserrat, `--color-brand-hover`.
- **Lista de vantagens** (`.service-benefits`): marcador ✓ em `--color-brand`.
- **Nota** (`.service-note`): caixa branca translúcida com borda esquerda `--color-accent`.
- **Letras miúdas** (`.service-fine-print`): itálico, `--text-xs`, `--color-text-muted`.
- **Foto de perfil**: redonda, moldura `--color-photo-ring`.
- **Galeria** (`.service-photo`): quadradas, `--radius-sm`, 3 por linha (2 no celular).

## Acessibilidade e movimento

- Links e botões têm foco visível (contorno de 3px na cor da marca).
- Com "reduzir movimento" ativado no sistema, as animações são desligadas e todo o conteúdo
  aparece de imediato.
