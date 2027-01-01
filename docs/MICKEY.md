# Mickey pra web — `site/assets/mickey.glb`

Exportado de `blender-mickey/mickey.blend` (V3 Clubhouse) numa cópia em `/tmp`
— o `.blend` original não foi alterado. Print de conferência (reimportado do
GLB, braços abaixados por rotação de osso): `prints/mickey-export.png`.

## Números medidos

| Item | Valor |
|---|---|
| Tamanho do GLB | **1.416.488 bytes (1,42 MB)** — alvo < 3 MB ✓ |
| Triângulos | **25.920** (17.332 vértices, 15 meshes, 20 primitivas) |
| Altura | **1,10 unidade** (sola do sapato Y=0 até topo da orelha Y=1,10) |
| Frente | **+Z** (nariz/ponta do sapato em Z≈+0,28) |
| Esquerda do Mickey | **+X** (braço `.L` em +X) |
| BBox em repouso (T-pose) | X −0,525…+0,525 · Y 0…1,10 · Z −0,672 (ponta do rabo)…+0,277 |
| Joints no skin | **63** (só deformantes; controles IK/FK/`root`/`CONFIG`/expressões fora) |
| Animações no GLB | **nenhuma** (o .blend não tinha ações úteis — só ações vazias de 1 frame; animação é procedural, ver abaixo) |
| Materiais | 13, cores embutidas; 1 textura embutida (pupilas 1024², 35 KB) |
| Morph targets | Head 16 · Eyelids 2 · Nose 1 (lista abaixo) |

Pose de repouso = **T-pose** (braços abertos na horizontal, palmas pra baixo,
rabo reto pra trás). O código precisa abaixar os braços e curvar o rabo na
pose base — valores na seção de animação. Pesos iniciais dos morphs já vêm no
arquivo: `MouthSmile=1`, `EyelidOpen.L/R=1` (sorriso, olhos abertos); o resto 0.

## O que foi feito na exportação (e por quê)

- Só as 15 meshes reais (Body, Buttons, Circle=pupilas, Ears, Eyelids, Eyes,
  GloveCuffs, GloveLines, Hands, Head, Legs, Nose, ShoeCuffs, Shoes, Tail).
  Widgets de controle (WGT-*), silhueta, meshes ocultas, câmera/luzes: fora.
- Modificadores aplicados na malha (Mirror/Subsurf/Solidify/Shrinkwrap),
  preservando skinning e shape keys. Subsurf nível 1 no geral (original era
  2–3, daria ~154 mil tris); Buttons/Circle/GloveLines nível 0 (já eram
  densos/pequenos). Resultado: 25,9 mil tris — leve pro Galaxy A32.
- Ossos de controle não-deformantes excluídos (`export_def_bones`), incluindo
  `upperlegFK/lowerlegFK/footFK/ankleIK/kneeIK` que estavam marcados como
  deformantes mas tinham peso zero. Hierarquia resultante: `spine` é a raiz
  do esqueleto (filho do nó `Mickey`), pernas e rabo são filhos de `spine`,
  orelhas filhas de `head`.
- Normal maps do shorts (veludo, 790 KB) e do sapato removidos — detalhe
  invisível em escala de jogo e custava ~0,9 MB. Metallic zerado em tudo
  (sem env map, metallic escurece demais no Three.js).
- Escala aplicada de verdade na malha e nos ossos (fator 0,1579 sobre a
  altura original de 6,966), pés em Y=0. Sem escala escondida em nó.

## Ossos principais (nomes exatos, posição em repouso no espaço glTF)

| Papel | Osso | Posição (x, y, z) | Pai |
|---|---|---|---|
| Quadril/raiz | `spine` | (0, 0,33, 0) | nó `Mickey` |
| Coluna | `spine.001` / `spine.002` | (0, 0,49, 0) / (0, 0,57, −0,01) | spine / spine.001 |
| Cabeça | `head` | (0, 0,63, −0,02) | spine.002 |
| Orelhas | `ear.L` / `ear.R` | (±0,10, 0,92, −0,05) | head |
| Olhos | `eye.L` / `eye.R` | (±0,03, 0,79, +0,14) | head |
| Ombro (clavícula) | `shoulder.L` / `shoulder.R` | (±0,02, 0,64, −0,03) | spine.002 |
| Braço | `upperarm.L` / `upperarm.R` | (±0,06, 0,61, −0,03) | shoulder |
| Cotovelo | `lowerarm.L` / `lowerarm.R` | (±0,17, 0,61, −0,04) | upperarm |
| Mão | `hand.L` / `hand.R` | (±0,28, 0,61, −0,03) | lowerarm |
| Dedos | `indexfinger/middlefinger/pinkyfinger/thumb` + `.001/.002`, sufixo `.L/.R` | a partir de (±0,34…0,40, 0,61) | hand |
| Coxa | `upperleg.L` / `upperleg.R` | (±0,07, 0,34, 0) | spine |
| Canela/joelho | `lowerleg.L` / `lowerleg.R` | (±0,07, 0,20, 0) | upperleg |
| Pé | `foot.L` / `foot.R` (+ `toes.L/R`) | (±0,07, 0,11, 0) | lowerleg |
| Rabo | `tail`, `tail.001` … `tail.008` (9 segmentos) | de (0, 0,37, −0,06) até (0, 0,37, −0,60) | spine / segmento anterior |

Extras que também vieram: `glovecuff.L/R`, `shoecuff.L/R`, `button.L/R`
(mexem punho do sapato/luva e botões do shorts, se quiser detalhe).

## Eixos de rotação (medidos no GLB, espaço glTF: Y cima, +Z frente)

**Regra geral:** o eixo local **Y** de quase todo osso aponta ao longo do osso
(cabeça→ponta). **Importante:** as rotações de repouso dos nós **não são
identidade** — não faça `bone.rotation.x = valor` direto, isso apaga a
orientação de repouso e torce o membro. Guarde o quaternion de repouso de
cada osso ao carregar e componha:

```js
const rest = new Map();
model.traverse(o => { if (o.isBone) rest.set(o.name, o.quaternion.clone()); });
const _q = new THREE.Quaternion(), _e = new THREE.Euler();
function pose(bone, x=0, y=0, z=0) {           // ângulos em radianos, eixos locais da tabela
  _q.setFromEuler(_e.set(x, y, z));
  bone.quaternion.copy(rest.get(bone.name)).multiply(_q);
}
```

Movimentos medidos (eixo local + sinal do ângulo; testados girando o vetor do
membro 30° no espaço do GLB):

| Movimento | Osso | Eixo |
|---|---|---|
| Abaixar braço (T → lado do corpo) | `upperarm.L` e `upperarm.R` | **x +** (mesmo sinal nos dois) |
| Levantar braço pra frente | `upperarm.L` / `upperarm.R` | z + / z − |
| Dobrar cotovelo (antebraço pra frente) | `lowerarm.L` / `lowerarm.R` | z + / z − |
| Mão pra cima (aceno, braço em T) | `hand.L` | x − |
| Perna pra frente (andar) | `upperleg.L` / `upperleg.R` | z + / z − |
| Dobrar joelho (canela pra trás) | `lowerleg.L` / `lowerleg.R` | z − / z + |
| Ponta do pé pra cima | `foot.L` / `foot.R` | z + / z − |
| Cabeça: acenar "sim" (rosto pra baixo) | `head` | z + |
| Cabeça: virar pra esquerda dele | `head` | y + |
| Cabeça: inclinar pro ombro esquerdo | `head` | x + |
| Tronco inclinar pra frente | `spine` (eixos = mundo) | x + |
| Tronco girar (twist) pra esquerda | `spine` | y + |
| Orelha pra trás | `ear.L` | x − |
| Rabo curvar pra baixo (por segmento) | `tail`…`tail.008` | x − |
| Rabo balançar pra esquerda | `tail`… | z − |
| Fechar dedo (indicador, e demais) | `indexfinger.L/R` (+.001/.002) | x + (mesmo sinal) |
| Polegar pra cima (joia) | `thumb.L` e `thumb.R` | x − |

Locomoção/bob: mova o **grupo do modelo** pra andar pelo cenário; pra bob do
corpo, mexa `spine.position.y` em torno do repouso (0,327) — pernas são
filhas de `spine`, então bob no spine levanta o corpo todo (inclusive pés);
pra idle isso é o desejado, pra andar prefira bob pequeno ou no grupo.

### Pose base + poses sugeridas (ponto de partida, ajustar no olho)

Ângulos em graus a partir do repouso, usando a função `pose()` acima. Os
eixos/sinais são medidos; as poses completas **não** foram renderizadas —
são valores iniciais pra tunar no jogo:

- **Pose base (parado)**: `upperarm.L/R x +72°` (braços ao lado do corpo,
  medido no print), `lowerarm.L z +8° / lowerarm.R z −8°`, rabo
  `tail…tail.007 x −14°` cada (curva pra baixo/atrás, sai do "espeto reto").
- **Idle**: bob `spine.position.y += sin(t*2)*0,008`, `spine x +2°±1,5°`,
  `head y ±12°` devagar, orelhas `x −4°±3°` defasadas, rabo balanço
  `z −6°*sin(t*2,4 + i*0,5)` por segmento, piscar com morph (abaixo).
- **Andar**: `upperleg.L z +28°*sin(f)`, `upperleg.R z −28°*sin(f)`,
  joelho dobra quando a perna volta: `lowerleg.L z −35°*max(0,−cos(f))`
  (espelhar sinais no R), braços balançam ao contrário das pernas somando
  `z ±18°*sin(f)` sobre a pose base, bob 2× a frequência.
- **Joia**: `upperarm.R x +45°`, `lowerarm.R z −105°` (antebraço pra cima),
  dedos `index/middle/pinky (+.001/.002) x +75°`, `thumb.R x −25°`,
  morph `MouthSmile=1`, `ASmile=0,4`.
- **Aceno**: `upperarm.R x −155°` (braço pra cima ao lado da cabeça),
  `lowerarm.R z −15°`, oscilar `hand.R x ±25°` rápido.

## Morph targets (expressões/fala)

Na mesh `Head`: `BrowRaise.L/R`, `BrowLower.L/R`, `BrowsMad`, `BrowsFurious`,
`BrowsSad`, `EyeSquint.L/R`, `MouthA` (boca aberta), `MouthO` (boca em O),
`MouthSmile` (inicial 1), `ASmile`, `MouthFrown`, `AFrown`, `WorriedMouth`.
Na mesh `Eyelids`: `EyelidOpen.L/R` (inicial 1 = aberto; piscar = ir a 0 e
voltar em ~120 ms). Na mesh `Nose`: `Nose2`.
Fala: modular `MouthA`/`MouthO` pela amplitude do áudio, como no
`animar_fala.py` original. No Three.js: `mesh.morphTargetInfluences[
mesh.morphTargetDictionary['MouthA']] = valor`.

## Validação feita

1. GLB parseado direto: 63 joints, 0 animações, morphs e pesos iniciais
   presentes, `worldMatrix × inverseBindMatrix = identidade` (erro máx.
   3,6×10⁻⁷) — skinning consistente no espaço que o Three.js usa.
2. Reimportado no Blender vazio: bbox Y 0…1,10, frente −Y no Blender
   (= +Z no glTF), 63 ossos, morphs com valores iniciais certos.
3. Skinning testado: girar `upperarm.L/R` abaixa as mãos pro lado do corpo
   sem esticar (mãos de Y 0,56…0,65 em T pra 0,18…0,42 abaixadas) — é o
   print `prints/mickey-export.png`. Morph `MouthA=1` move a malha da cabeça.
4. Um bug de pivô foi pego e corrigido no caminho (ossos conectados
   escalados 2× na primeira exportação; posições dos joints conferidas uma
   a uma contra o .blend depois da correção).

## Limites honestos

- Sem ciclo de andar/idle embutido — é procedural no código, com os eixos
  acima. Poses sugeridas são ponto de partida, não pose aprovada no olho.
- T-pose de repouso e rabo reto pra trás: se o código não aplicar a pose
  base, ele aparece de braços abertos e rabo espetado.
- Subsurf reduzido: silhueta continua lisa no print, mas em close extremo
  pode aparecer faceta leve (botões/pupilas/linhas da luva são nível 0).
- Sem normal maps (shorts/sapato lisos) e metallic zerado — visual um pouco
  mais "plástico limpo" que o render do .blend, proposital pra web/A32.
- Dedos articulam, mas fechar a mão em punho perfeito pede ajuste fino
  osso a osso; polegar do joia idem.
- Crédito do autor do rig é pedido no arquivo original se for publicar
  (ver `blender-mickey/README.md`).
