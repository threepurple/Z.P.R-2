# Rigs 2D — primeira versão com pixels de junta

Foram adicionadas extensões de pixels escondidos às camadas de braços e pernas, para que os membros continuem um pouco sobrepostos ao girar.

## O que foi criado

- Ombros: o início de cada braço avança alguns pixels para baixo do tronco.
- Cotovelos: o braço superior avança sob a parte da frente do antebraço.
- Quadris: o topo das coxas entra sob o tronco/pelve.
- Joelhos: a parte superior da canela entra sob a coxa.

As extensões usam cores copiadas das bordas das próprias peças do personagem e ficam cobertas na pose T. A composição nessa pose foi comparada com o PNG original: **0 pixels diferentes** para Próton, Zincon e Radia.

`*-rig-layers.png` mostra as dez camadas em grade PNG. `*-small-rotation-test.png` demonstra um teste de pequenos ângulos nos braços. Os PNGs individuais e metadados JSON também estão em cada pasta. Os ZIPs são apenas um pacote opcional, não necessário para ver as imagens.

É um preenchimento automático inicial, não retoque manual de arte. Para curvas grandes ou poses expressivas, as articulações ainda precisam de inspeção e pintura/ajuste fino; cores copiadas das bordas podem ficar perceptíveis em alguns ângulos.
