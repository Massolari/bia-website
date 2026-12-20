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
| `--color-rose-400` / `--color-accent` | `#C75B7A` | Detalhes decorativos (bordas, marcadores, seta de rolagem). Não usar em texto |
| `--color-rose-600` / `--color-brand` | `#A8305A` | Títulos, preços, botões, ícones |
| `--color-rose-800` / `--color-brand-hover` | `#7D2143` | Hover do botão, preços alternativos, texto de selo |
| `--color-plum-900` / `--color-text` | `#3B2129` | Texto principal |
| `--color-plum-700` / `--color-text-muted` | `#6E4F58` | Texto secundário, subtítulos, legendas |
| `--color-white` / `--color-surface` | `#FFFFFF` | Cartões e seções brancas |

Contraste: o rosa da marca (`#A8305A`) e o texto secundário (`#6E4F58`) passam de 4,5:1 sobre
o rosa pétala, então podem ser usados em texto de qualquer tamanho. Por isso nenhum fundo de seção
fica mais escuro que `#F6CFD8`; o `#F3B7C4` serve só para molduras. O `#C75B7A` fica só para
elementos decorativos.

Fundos de seção (sobre a imagem `fundo.png`): `--section-white`, `--section-rose`,
`--section-blush`, `--section-powder` e `--section-deep` (rodapé). Alterne rose, blush e powder
entre seções consecutivas.

## Tipografia

- Títulos: **Cormorant Garamond** 600 (`--font-display`), altura de linha `--leading-tight`,
  sempre na cor `--color-brand`.
- Texto: **Montserrat** 400 (`--weight-body`); 500 em botões e selos, 600 em destaques.
  Não usar 300 (light): fica apagado sobre o rosa.
- **Números alinhados:** a Cormorant usa números de "texto antigo" por padrão (o 3 e o 4 descem
  abaixo da linha). Títulos e preços usam `font-variant-numeric: lining-nums`.
- Escala, da maior para a menor (a hierarquia é seção > serviço > preço):

| Token | Desktop | Celular | Uso |
| --- | --- | --- | --- |
| `--title-xl` | 2.75rem | 2rem | Título da abertura |
| `--title-lg` | 2.75rem | 2.1rem | Títulos de seção ("Serviços", "Política de reserva") |
| `--title-md` | 2.25rem | 1.8rem | Nome do serviço principal |
| `--price-lg` | 2rem | 1.75rem | Preço do serviço principal |
| `--title-sm` | 1.6rem | 1.5rem | Nome do serviço em cartão, rodapé |
| `--price-md` | 1.6rem | 1.6rem | Preço em cartão |
| `--text-lg` | 1.1rem | 1rem | Textos de abertura, política, contato |
| `--text-md` | 1.05rem | 1rem | Descrições, seção Sobre |
| `--text-base` | 1rem | 1rem | Listas, subtítulos |
| `--text-sm` | 0.95rem | 0.95rem | Notas, "Bom saber", selos, cartões |
| `--text-xs` | 0.85rem | 0.85rem | Metadados de cartão, rodapé |

- Títulos longos usam `text-wrap: balance` para quebrar em linhas parecidas.
- Itálico só no subtítulo do serviço. Textos de condição nunca em itálico miúdo.

## Espaçamento, raios e sombras

- Espaços: `--space-1` (4px) a `--space-10` (80px). Seções usam `--space-9` na vertical
  (`--space-8` no celular).
- Dentro de um serviço principal, os blocos (cabeçalho, descrição, lista, "Bom saber", botão,
  galeria) ficam empilhados com `gap: --space-7`; dentro do cabeçalho, `--space-2`. Não usar
  margens negativas para compensar espaços.
- Larguras: `--width-text` 600px (serviços, contato), `--width-wide` 700px (abertura, sobre,
  política), `--width-grid` 1000px (grade de cartões).
- Raios: `--radius-sm` 10px (fotos da galeria, notas), `--radius-md` 18px (cartões, "Bom saber"),
  `--radius-pill` (botões e selos), `--radius-round` (fotos redondas).
- Sombras: `--shadow-sm` (fotos pequenas, cartões), `--shadow-md` (foto da abertura),
  `--shadow-brand` (hover do botão principal).

## Componentes

- **Botão principal** (`.btn.btn-primary`): fundo `--color-brand`, texto branco, pílula, altura
  mínima de 48px, ícone do WhatsApp à esquerda. No hover escurece para `--color-brand-hover` e
  sobe 2px. Variante maior: `.btn-large` (seção de contato).
- **Botão secundário** (`.btn.btn-secondary`): contorno de 1,5px na cor da marca, fundo
  transparente; no hover fica preenchido. Usado nos cartões de "Outros serviços".
- **Ícones** (`.icon`): SVG definidos uma vez no topo do `<body>` (`#icon-pin`,
  `#icon-whatsapp`) e usados com `<use href="#...">`. Não usar emoji como ícone: o desenho muda
  de um celular para outro.
- **Cabeçalho de serviço** (`.service-header`): nome, subtítulo em itálico, preço, preços
  alternativos e selo de local, centralizados.
- **Selo de local** (`.service-location`): pílula branca translúcida com ícone de local e texto
  `--color-chip-text`. Ex.: "Vou até você", "Atendimento no meu espaço".
- **Lista de vantagens** (`.service-benefits`): bloco centralizado, itens alinhados à esquerda,
  marcador ✓ em `--color-brand`.
- **Bom saber** (`.service-info`): caixa branca translúcida com título curto e lista de
  condições (deslocamento, acompanhantes, etc.), alinhada à esquerda.
- **Nota** (`.service-note`): caixa com borda esquerda `--color-accent` para um aviso que
  merece destaque, com a pergunta em negrito na cor da marca.
- **Cartão de serviço** (`.service-card`): fundo branco, `--radius-md`, nome, metadado opcional,
  preço, descrição curta e botão secundário alinhado na base. Foto opcional redonda de 96px
  com moldura, como as da seção Sobre.
- **Galeria** (`.service-photo`): quadradas, `--radius-sm`, 3 por linha (2 no celular).
- **Foto de perfil**: redonda, moldura `--color-photo-ring`.

## Textos (copy)

- Títulos e rótulos com maiúscula só na primeira palavra ("Maquiagem e penteado para eventos",
  "Apenas maquiagem: €80"). Nomes de produto mantêm maiúsculas ("Pacote Noiva Exclusivo").
- Aspas curvas (“sim”), reticências como caractere (…).
- Preços no formato `€300`, sem centavos.
- Evitar informações que envelhecem, como idade; preferir "há mais de 10 anos".
- Cada serviço tem um botão de agendar com mensagem do WhatsApp já preenchida com o nome do
  serviço (texto da mensagem codificado na URL `wa.me/...?text=`).
- Termos técnicos ganham explicação curta ("Babyliss" → "Cachos modelados").

## Imagens

- Todas as fotos têm `width` e `height` (evita que a página "pule" ao carregar) e, fora da
  primeira tela, `loading="lazy"`.
- Texto alternativo descreve a maquiagem ou o penteado da foto ("Noiva de perfil com coque de
  cachos, tiara e maquiagem iluminada"), não apenas o nome do serviço.

## Compartilhamento e SEO

- `meta description` e tags `og:` (título, descrição, idioma) definem a prévia do link no
  WhatsApp e no Instagram. A `og:image` precisa de URL absoluta e está comentada no `<head>`
  até o domínio do site ser definido.

## Acessibilidade e movimento

- Links e botões têm foco visível (contorno de 3px na cor da marca; branco no rodapé).
- Ícones decorativos têm `aria-hidden="true"`; links só com ícone têm `aria-label`.
- Com "reduzir movimento" ativado no sistema, as animações são desligadas e todo o conteúdo
  aparece de imediato.
