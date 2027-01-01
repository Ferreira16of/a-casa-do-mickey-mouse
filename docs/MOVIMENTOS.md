# Movimentos do Mickey — retarget Mixamo → `site/assets/mickey.glb`

11 clipes retargetados dos FBX do Anthony pro esqueleto deformante do Mickey
(63 joints, mesmos nomes/malha/morphs do GLB anterior — ver `MICKEY.md`),
com rabinho, orelhas e expressões. Backup sem animação:
`site/assets/mickey-sem-anim.glb`. FBX originais intactos (md5 conferido) em
`movimentos-originais/`. Prints de conferência em `prints/mov-*.png`
(corpo, Workbench) e `prints/mov-rosto-*.png` (rosto, Eevee), renderizados
reimportando o GLB final.

## Números medidos

| Item | Valor |
|---|---|
| GLB final | **2.863.268 bytes (2,86 MB)** — alvo < 4 MB ✓ (antes 1,42 MB) |
| Malha | 15 meshes, 25.920 tris, 63 joints — idêntica à anterior |
| Clipes | **11**, nomes exatos pedidos, 66 canais cada (63 rotações + translação do `spine` + 2 canais de morph `weights`) |
| Amostragem | 30 fps (FBX é 60 fps; amostrado a cada 2 frames) |
| Loops | Idle/Walking/Running/Running_Backward fecham com diferença máx. de **0,04–0,05°** entre último e primeiro frame |
| Sola do sapato | resíduo de penetração **0,0000** em todos os clipes (medido vértice a vértice na mesh Shoes, frame a frame) |

## Origem (FBX)

Confirmado Mixamo: esqueleto `mixamorig:*` de 65 ossos, só armature (sem
malha), escala 0,01, 60 fps, T-pose, quadril em repouso a 1,043 de altura,
frente −Y no Blender (mesma convenção do Mickey importado). Durações
originais: Idle 501f, Walking 62f, Running 39f, Running_Backward 39f,
Running_Turn_180 40f, Running_Jump 55f, Jumping_Up 51f, Jumping 114f,
Jumping_Down 185f, Laughing 586f, Pointing 166f.

## Clipes no GLB

| Clipe | Duração | Loop | Expressão (folha do Anthony) |
|---|---|---|---|
| Idle | 8,37 s | ✓ | Feliz + Piscando (wink de um olho só em ~3,4 s e ~6,9 s) |
| Walking | 1,03 s | ✓ | Feliz, esforço leve |
| Running | 0,67 s | ✓ | Feliz com esforço (boca abrindo no ritmo) |
| Running_Backward | 0,67 s | ✓ | Feliz com esforço |
| Running_Turn_180 | 0,67 s | — | Concentração (BrowsMad 0,38) |
| Running_Jump | 0,90 s | — | Surpreso |
| Jumping_Up | 0,83 s | — | Surpreso (crescendo) |
| Jumping | 1,87 s | — | Surpreso |
| Jumping_Down | 3,07 s | — | Surpreso → Bravo rapidinho no pouso → Feliz |
| Laughing | 9,73 s | — | Rindo (olhos apertados, boca no ritmo da risada) |
| Pointing | 2,73 s | — | Confuso/pensativo (sobrancelha levantada assimétrica, MouthO leve) |

## Como foi feito

Scripts reproduzíveis em `scripts/` (`inspecionar.py`, `retarget.py`,
`expressoes.py`, `bake_morphs.py`, `prints.py`, `prints-rosto.py`,
`validar.py`). O GLB anterior foi importado no Blender (malha/materiais/
morphs preservados), os FBX importados com `--disable-autoexec`, e cada
clipe foi bakeado como ação a 30 fps e reexportado.

- **Retarget por delta de rotação mundial:** para cada osso mapeado,
  `orientação = (rotação mundial Mixamo × repouso Mixamo⁻¹) × repouso Mickey`.
  Como os dois rigs estão em T-pose com frente igual, o movimento transfere
  sem torcer membros. Mapa: Hips→`spine`, Spine→`spine.001`,
  Spine2→`spine.002`, Head→`head`, Shoulder/Arm/ForeArm/Hand→
  `shoulder/upperarm/lowerarm/hand`, UpLeg/Leg/Foot/ToeBase→
  `upperleg/lowerleg/foot/toes`, dedos Thumb/Index/Middle/Pinky 1–3→
  `thumb/indexfinger/middlefinger/pinkyfinger` (+`.001/.002`). Dedo anelar
  do Mixamo e o 4º segmento de cada dedo não têm correspondente e foram
  descartados; `eye/button/glovecuff/shoecuff` seguem os pais em repouso.
- **Adaptações às proporções:** amplitude da cabeça 0,85× (cabeça gigante),
  coluna 0,9×, ombro 0,8×, mão 0,9×, dedos 1,1× (3 segmentos vs 4);
  pernas 2,5° pra fora; passada ampliada na locomoção (pernas curtas:
  Walking 1,25×, Running 1,15×); pitch do pé 0,35× e dos dedos
  do pé 0,45× — com sapato daquele tamanho, o toe-off humano fura o chão.
- **Braços pra fora (correção 2, 01/01/2027):** o ombro do Mickey fica a
  x=0,062 e o shorts vai até ~±0,11, então braço humano pendurado reto põe
  a luva dentro do shorts — era o "braço quase pra dentro do corpo" que o
  Anthony viu jogando. Causa dupla: abdução antiga de só 8–11° e amplitude
  de braço >1 na locomoção amplificando o delta desde a T-pose (empurrava
  pra dentro). Agora abdução de 18–30° por clipe (Idle 30°, Walking 28°,
  Running/Ré 26°, Laughing 28°, Pointing 22°, pulos 18°), escalada por
  quanto o braço está pra baixo — braço levantado/apontando não gira pra
  dentro da cabeça — com antebraço a 0,7× e mão a 0,2× da mesma abertura,
  e amplitude de braço 0,92–0,95× na locomoção. Luvas fora do shorts e
  cotovelos visíveis em todos os clipes (prints `prints/correcao2/`).
- **Quadril in-place:** translação horizontal removida (o jogo move o
  personagem). Vertical preservada ×0,28 (entre a razão do quadril 0,314 e
  a da perna 0,262), com referência por clipe (topo do bob na locomoção,
  em pé nos pulos) pra não afundar nem flutuar. `Running_Turn_180` mantém
  a rotação de 180° do corpo (diferença primeiro/último frame medida:
  176,7° — é o giro, proposital; o código deve compensar a orientação ao
  fim do clipe ou tocar como transição).
- **Pés no chão:** depois do bake, a sola foi medida frame a frame e um
  lift vertical suavizado (máx. 0,06–0,08 nos clipes de locomoção/salto)
  levanta o corpo só o necessário pra sola nunca atravessar Y=0 — vira o
  bob cartoon do passo. Resíduo final 0,0000 em todos.
- **Rabinho:** os 9 segmentos `tail…tail.008` animados proceduralmente em
  cada clipe: curva base pra baixo graduada (base firme, ponta solta;
  total ~65–76° parado, mais reto correndo), balanço lateral com atraso
  crescente pra ponta (follow-through) e reação ao sobe-e-desce do quadril
  com lag por segmento — pulando/correndo ele reage, parado ele balança
  devagar. Orelhas `ear.L/R` com flop sutil defasado (±2,5° + reação
  vertical).
- **Expressões:** morph targets bakeados **dentro dos clipes** como canais
  glTF `weights` nas meshes Head (16 alvos) e Eyelids (2), a 30 fps —
  Three.js `AnimationMixer` aplica junto com os ossos, sem código extra.
  Piscar natural (~2,9 s) nos clipes longos; valores por clipe também em
  `expressoes.json` na raiz do projeto, caso o código queira modular por
  cima. Pesos de repouso preservados (`MouthSmile=1`, `EyelidOpen=1`).

## O que foi visto nos prints (e corrigido no caminho)

1ª rodada: Idle correto de primeira; mas cabeça/coluna dobravam o dobro
(delta de pai+filho somado) — pulos pareciam de cabeça pra baixo. Corrigido
usando só o delta mundial do osso final. Também: durações saíam pela metade
(import FBX resetava o fps da cena pra 60), sola furava até 12 cm no
toe-off, rabo pendurava reto pra baixo, `Running_Jump` afundava (referência
de quadril no pico do salto). Tudo corrigido e re-renderizado.

Rodada final (`prints/mov-folha.png`, `prints/mov-rosto-folha.png`):
Idle feliz de braços ao lado do corpo, pés plantados; Walking com passada
e balanço de braços visíveis, sola no chão; Running/Backward em pose de
corrida; Turn_180 de perfil no meio do giro com rabo curvado; pulos no ar
de braços pra cima, orelhas reagindo, sem deformar; Laughing curvado de
mão perto da boca, olhos apertados de rir no close; Pointing apontando pra
frente com cara de quem mostra; surpreso de sobrancelha levantada e boca
em O no close do pulo. Nada atravessando chão, corpo ou cabeça nos frames
conferidos.

## Limites honestos

- **Sobrancelha é morph sutil** neste rig (não há osso): o "confuso" lê
  mais pelo gesto + MouthO leve do que pela sobrancelha levantada, e o
  "bravo" do pouso é um flash curto de BrowsMad — bonito, mas discreto.
  "Triste" e "pensativo mão-no-queixo" da folha não entraram como clipe
  próprio porque nenhum FBX traz esse gesto; os morphs estão no arquivo
  pra código aplicar se quiser.
- `Jumping_Down` começa **no alto** (o FBX é queda de plataforma: quadril
  começa +0,31 acima do chão na escala do Mickey e pousa agachado) — usar
  como clipe de queda/pouso, não de pulo no lugar.
- `Jumping_Up` termina no ar e `Running_Turn_180` termina virado de
  costas: são clipes de transição, o código decide o encadeamento.
- O lift de chão adiciona bob vertical de até ~6 cm na locomoção — é o
  preço do sapato gigante com toe-off humano; no olho vira passo cartoon,
  mas se o jogo mover o personagem rápido demais pode patinar um pouco
  (a passada é a do Mixamo ampliada 1,25×, sem root motion pra casar a
  velocidade exata).
- Materiais foram de 13 pra 16 na reexportação (duplicatas `.001` de
  Gloves/Face/Fur2 criadas pelo importador do Blender); visual idêntico
  nos prints, custo só de organização.
- Animação é amostragem densa a 30 fps (sem quantização): 2,86 MB no
  total. Se precisar enxugar, dá pra podar canais constantes e quantizar
  depois, sem refazer o retarget.
