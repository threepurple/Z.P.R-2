# Primeiros rigs 2D — Radia, Zincon e Próton

Cada pasta/arquivo de personagem parte do sprite T-pose aprovado do usuário. As camadas RGBA compartilham um canvas de 192×192, para manter alinhamento, e o `*.rig.json` registra a hierarquia e os pivôs aproximados (ombros, cotovelos, quadris, joelhos e raiz).

## O que está montado

- cabeça/helmet, tronco, braços superiores e antebraços, coxas e pernas inferiores em camadas separadas;
- relações pai/filho e pivôs em coordenadas da imagem original;
- imagens de inspeção `*-rig-parts.png` e pacotes ZIP por personagem.

## Limitação a resolver antes de animação expressiva

Os sprites de origem são imagens inteiras desenhadas em T-pose, não peças articuladas. A separação preserva pixel por pixel a pose de repouso, mas a arte não contém pixels ocultos sob as juntas. Ao rodar um braço ou perna podem aparecer fendas; algumas peças menores também precisam de pivôs ajustados manualmente. Estes são rigs técnicos de primeiro passe, não rigs de produção final. O próximo trabalho é pintar sobreposições das articulações, verificar as áreas de ombro/cotovelo/quadril/joelho e testar rotações suaves antes de animar ações grandes.
