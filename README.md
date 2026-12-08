# Z.P.R-2

Bancada de produção assistida para a equipe criar animações 2D: a IA prepara um projeto JSON com um SVG completo por pose; a página valida a estrutura, mostra a sequência, permite revisar quadro a quadro e exporta uma sprite sheet PNG.

## Abrir

Baixe `index.html` e abra no navegador. A página funciona localmente, sem instalação, API ou upload de imagens.

## Fluxo de produção

1. Definir personagem, estilo, silhueta, paleta e ação.
2. Preparar quadros SVG coerentes no mesmo `viewBox`, mantendo proporções, contorno e partes reconhecíveis.
3. Colar ou carregar o JSON conforme [ZPR2_AI_ANIMATION_FORMAT.md](ZPR2_AI_ANIMATION_FORMAT.md).
4. Validar e reproduzir, inspecionar cada quadro, ajustar e exportar o PNG e o JSON.

A bancada é infraestrutura para montar e revisar arte gerada por nós; não é um gerador de arte nem garante qualidade automaticamente. O personagem de demonstração é somente um teste técnico, não arte oficial aprovada.

## Limites atuais

- Entrada de quadros em SVG dentro de um projeto JSON.
- Prévia, seleção quadro a quadro, casca de cebola e reprodução com FPS ajustável.
- Exportação de sprite sheet PNG e projeto JSON.
- Não desenha por si só, não interpola poses e não cria arte pixel art rasterizada. Os quadros do teste são formas vetoriais provisórias.

Sem arte de terceiros incluída. Para incorporar um pacote externo, conferir a licença do asset original e a adequação visual primeiro.
