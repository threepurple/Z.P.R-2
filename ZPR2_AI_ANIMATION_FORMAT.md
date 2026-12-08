# Formato de animação da bancada Z.P.R-2

A bancada recebe um objeto JSON `zpr2-ai-animation-v1`. A IA deve enviar arte SVG completa, com o mesmo `viewBox`, estilo, contorno, proporções e ponto de apoio em todos os quadros.

```json
{
  "format": "zpr2-ai-animation-v1",
  "name": "nome-do-personagem-acao",
  "description": "intenção, direção e observações para consistência",
  "viewBox": "0 0 128 128",
  "fps": 8,
  "frames": [
    {
      "duration": 125,
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 128 128\"><!-- arte completa do quadro --></svg>"
    }
  ]
}
```

Cada quadro precisa trazer um `svg` autocontido com `viewBox`; `duration` é opcional e, no momento, a reprodução usa FPS global. Limite atual: 300 quadros. A página rejeita SVG malformado e tags ativas como `script`, `foreignObject`, `iframe`, `object` e `embed`.

## Instruções de criação de quadros para o modelo

- Planeje poses-chave legíveis e a mudança de peso/centro de massa; não copie e cole a mesma pose com pequenas variações aleatórias.
- Preserve silhueta, escala, coordenadas, paleta, espessura de contorno, juntas e detalhes distintivos entre quadros.
- Mantenha margem livre para não cortar extremidades; sem filtros externos, imagens incorporadas ou referências remotas.
- Descreva limites com honestidade: SVG vetorial simples não equivale a pixel art refinada. Requer revisão humana, especialmente formas de rosto, mãos, equipamento e ação.
- Não marque uma arte provisória como cânone ou asset aprovado sem autorização do usuário.
