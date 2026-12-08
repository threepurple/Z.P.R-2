# Rigs com sobreposição ampla — v2

Preparada uma versão com extensões maiores para ombros (até 32 px), cotovelos (22 px), quadris (30 px) e joelhos (20 px). As extensões reutilizam pixels de cada membro e ficam cobertas pela camada da frente na pose T.

- A composição em pose T foi comparada aos sprites aprovados: 0 pixels diferentes para os três personagens.
- Há testes PNG com braços acima da cabeça, cotovelos flexionados, pernas abertas e dobra combinada.
- A transformação de antebraço e canela é hierárquica: o pivô acompanha a rotação de braço superior/coxa.
- PNGs de cada peça em alta sobreposição terminam em `_wide-v2.png`; o manifesto correspondente é `*.rig-wide-v2.json`.

Os testes de ângulo amplo são apenas diagnósticos. Como o sprite de origem tem aparência de T-pose frontal, girar peças pode deixar alguns desenhos visualmente estranhos mesmo com a junta coberta. O preenchimento é automático, copiado de pixels vizinhos, e ainda pede retoque manual e ajuste dos pivôs para a animação final.
