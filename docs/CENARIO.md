# Cenário — A Casa do Mickey Mouse (otimizado pra web)

Arquivo: `site/assets/cenario.glb` — **2.652.272 bytes (2,53 MiB)**

Fonte: "mickey_mouse_clubhouse" de anaskamilzakaria (Sketchfab), licença **CC-BY-4.0**.
Crédito obrigatório onde o jogo for compartilhado:
*This work is based on "mickey_mouse_clubhouse" (https://sketchfab.com/3d-models/mickey-mouse-clubhouse-b6bf174d1c444c8fa63730df59edba95) by anaskamilzakaria (https://sketchfab.com/anaskamilzakaria) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)*

## Números medidos (antes → depois)

| | Original | Otimizado |
|---|---|---|
| Tamanho total | 61.024.293 bytes extraído (scene.bin 54.317.976 + texturas 6,3 MB) | **2.652.272 bytes (2,53 MiB)** |
| Triângulos | 1.327.602 | **88.971** (−93,3%) |
| Meshes / draw calls | 126 | 118 |
| Materiais | 96 | 84 (dedup de idênticos) |
| Texturas | 37 (até 2048×2048) | 28, máx **512×512** (chão), resto **256×256** (uma 128×128), JPEG q82, 187 KB no total |

Pipeline: Blender 5.3.1 (merge by distance + Decimate Collapse ratio 0,15; 0,05–0,08 em objetos
pequenos com muitos tris; objetos ≤800 tris intactos) → gltf-transform (dedup, prune, quantize
posição 14 bits / normal 8 / UV 12). Única extensão no GLB final: `KHR_mesh_quantization`
(suporte nativo do three.js — **não precisa de decoder Draco/Meshopt**).

Removidas 8 malhas colapsadas/invisíveis (bbox < 1,5 unidade numa cena de 44.167 de largura,
somavam 272.926 tris): Object_177, Object_191, Object_221, Object_223, Object_227, Object_229,
Object_231, Object_233.

Materiais convertidos de `KHR_materials_pbrSpecularGlossiness` (three.js moderno não suporta
mais essa extensão — renderizaria errado) pra metallic-roughness padrão, metallic=0,
roughness ≥0,85 (fosco de desenho, como o original: glossiness 0 em 92/96 materiais).
Todos os materiais são double-sided, como no original.

## Coordenadas, bounds e chão

Unidades originais do modelo (gigantes). **Sugestão: escalar 0,001 no jogo** → cenário de
~44,2 × 15,0 × 44,0 m, cabeça do Mickey com topo a ~14,7 m.

Bounds medidos no GLB exportado (espaço do GLB, Y pra cima):

- min: `[-21787.9, -318.2, -23536.5]`
- max: `[22384.2, 14707.0, 20417.4]`
- tamanho: `[44172.1, 15025.2, 43953.9]`

**Chão: y = 0.** O plano do chão (Object_119, 2 tris, textura Silk_Glow_18) cobre
x ∈ [−21108, 21108], z ∈ [−22293, 19921] (centro z ≈ −1186).
Atenção: no modelo original esse plano era inclinado (y = 0,0308·z, tilt de conversão do
Sketchfab, ±650 unidades nas bordas). Eu **nivelei a cena inteira** (rotação de +1,766° em X
na raiz) pra o chão ficar plano em y=0 e as construções verticais. Bounds acima já são pós-nivelamento.
Algumas peças de terreno/cerca descem até y=−318 (abaixo do plano, invisível em jogo).

## Cabeça preta do Mickey — é o material, não a iluminação

Verificado: a textura da cabeça/orelhas (Silk_Glow_5/6/8/9/10/11, arquivos idênticos) tem
cor média RGB ≈ (16, 19, 25) — quase preta azulada, sem detalhe desenhado. É assim no modelo
original; preservei. Pra cabeça não virar silhueta no jogo, usar luz hemisférica forte +
uma luz de contorno (rim) atrás, ou clarear levemente o material da cabeça no código
(ex.: multiplicar a cor base) — decisão de arte do jogo, não mexi no asset.

## Colisores sugeridos (caixas AABB no espaço do GLB, antes da escala 0,001)

Caixas medidas dos nós grandes com base no chão. Nomes são os nós do GLB (Object_NNN);
a descrição é inferida da posição/material/render.

| Nó | O que é (provável) | min [x,y,z] | max [x,y,z] |
|---|---|---|---|
| Object_29 | Base vermelha da casa | [-12739,-28,-5140] | [-4494,4509,3069] |
| Object_77 | Sapato/porta amarela da casa | [-9948,-26,2467] | [-6716,5518,7873] |
| Object_61 | Domos amarelos (direita) | [11949,-3,-8452] | [19785,3339,-2324] |
| Object_225 | Estrutura amarela c/ guarda-sol | [13363,5,-8396] | [18346,5136,-3978] |
| Object_93 | Árvore grande (fundo) | [-4480,-165,-18737] | [1069,6271,-12996] |
| Object_181 | Estrutura roxa (fundo esq.) | [-13361,73,-17278] | [-10079,5960,-10866] |
| Object_153 | Construção fundo direito | [6049,-209,-21694] | [12838,1888,-17920] |
| Object_57 | Base da luva/mastro | [-5776,57,-12620] | [-2936,2042,-9941] |
| Object_55 | Peça nos domos | [13944,5,-7265] | [16595,2956,-4122] |
| Object_219 | Árvores/peças direita | [16128,7,1423] | [17997,2310,5389] |
| Object_11 | Escorregador azul | [-16192,484,-5724] | [-13216,3050,-3399] |
| Object_31 | Peça esquerda | [-20138,-151,5357] | [-18419,1496,8799] |
| Object_95 | Peça centro-fundo | [4868,1,-11049] | [7013,1517,-8902] |

Cabeça/orelhas (Object_43, Object_67, Object_71, Object_75, Object_105, Object_185, Object_187)
ficam acima de y≈4900 — sem colisão com personagem no chão.
Cerca perimetral: várias peças `Island_Moment_1` (Object_189/195/197/199/201/203/205/207,
altura ~700–1200) formam o anel amarelo; em vez de caixa por peça, usar limite circular
aprox. centro (0, −1186), raio ~20.500 (antes da escala).
Object_211 (preto, footprint enorme) é o caminho/piso escuro — não colidir.
Object_243 (y 1295–3030) é faixa/banner elevado no fundo — não colidir no chão.

## Validação

- `gltf-transform validate`: **sem erros, sem warnings**.
- Reimportado no Blender 5.3.1 (118 objetos) e renderizado em 3 ângulos (frente, casa, geral):
  silhueta, cores e peças fiéis ao original; decimação não visível em distância de jogo,
  facetas leves na cabeça em close (o original já era facetado/texturizado assim).
- Não testado em three.js nem no Galaxy A32 — 88.971 tris / 118 draw calls / 2,53 MiB é
  folgado pro aparelho, mas o teste real é no jogo.

Limites conhecidos: texturas a 256px podem borrar em close-up extremo de peças grandes
texturizadas; materiais double-sided (custo de fragmento um pouco maior; testar FrontSide
no jogo pode ganhar fps, com risco de buracos em peças finas).
