# AirDraw — Desenho por gestos

Site em HTML/CSS/JavaScript usando MediaPipe Hands.

## Gestos
- ☝ Indicador esticado + outros dedos recolhidos: desenha.
- 🤏 Polegar + indicador próximos: seleciona o traço mais próximo e move enquanto mantém o belisco.
- ✋/dedo abaixado: pausa.

## Rodar
Abra `index.html` em um servidor local (recomendado, porque a câmera exige contexto seguro):
`python -m http.server 8000`
Depois acesse `http://localhost:8000`.

Em celular, publique em um serviço HTTPS para a câmera funcionar.

## Novo modo 3D
O botão **✦ Transformar desenhos em 3D** abre uma visualização WebGL. Cada traço é convertido em um tubo 3D com profundidade, iluminação e material.
- Arraste para girar o modelo.
- Use o scroll para aproximar/afastar.
- No celular, arraste com o dedo para girar e use o gesto de zoom do navegador quando disponível.
