# 4직업 확장 — 신규 무기 4종 샘플 & HERO_RIG 피팅 명세

> 브랜치: `feat/class4-rig-samples` (base `main` = `ef9351f`, v1.0.19.1 — **`main` 무수정**)
> 작성: 2026-12-30 (KST) · 대상 엔진: `index.html` 내 `HERO_RIG` v6.4.2 (`<script id="hero-rig-engine">`)
> 이 문서는 v1.0.20 통합용 **정확한 SLOT 수치·앵커·레이어 순서·모션 매핑·`@kimhyeongi309` 생산 인계**를 담는다.

---

## 0. 이 브랜치 산출물

| 경로 | 내용 |
|---|---|
| `incoming/class4-samples/png/claw_gi0_sample.png` | 양손 클로 샘플 (340×893, 10px 패딩) |
| `incoming/class4-samples/png/wand_gi0_sample.png` | 한손 완드 샘플 (159×948) |
| `incoming/class4-samples/png/grimoire_gi0_sample.png` | 마도서 샘플 (600×800) |
| `incoming/class4-samples/png/quiver_gi0_sample.png` | 화살통 샘플 (366×894) |
| `incoming/class4-samples/raw/{claw,wand,grimoire,quiver}_gi0_raw.png` | 크로마키 `#FF00FF` 원본 (1024² / 864×1152) |
| `incoming/class4-samples/class4_rig_fit_preview.png` | 3직업(도적·마법사·궁수) 착용 합성 프리뷰 1장 (1800×1864) |
| `incoming/class4-samples/manifest.json` | 파일 해시·QA·피벗·SLOT 기계 판독용 |
| `docs/class4-rig-spec.md` | 이 문서 |
| (워크스페이스, 저장소 밖) `mini-apps/hero-rig-viewer/` | 전 모션 검수 뷰어 미니앱 `리깅 전 모션 검수 뷰어` (재생/멈춤·프레임 이동·각도 표시) |

**범위**: 샘플 **4장(gi0 1장씩)만**. 본생산(무기 4종 × 10등급 = 40장)과 3직업 방어구·투구·망토 120장(합 160장)은 `@kimhyeongi309` 담당.
`index.html`·`ota/`·버전 번호는 이 브랜치에서 **수정하지 않았다** (main 불변, v1.0.20 통합 시 6절 패치 적용).

---

## 1. 4직업 확정 편성 (USER-CONFIRMED 2026-12-30 13:01 KST)

> 현기님 원문: `"각무기 3개씩만들자. 1.전사는 도끼폐기하고 한손검방패,양손대검,창 2.도적은 단검보조단검,양손클로,단검방패 3.마법사도 양손지팡이,한손지팡이+보조무기(마도서)나 방패 4.궁수는 활+화살통 하나만고정"`

| 직업 | 방어구 계열 | 로드아웃 | `state.weapon` | `state.off` | `state.shield` | `state.quiver` | 모션(재사용) |
|---|---|---|---|---|---|---|---|
| 전사 | 판금/경갑 (기존 `armor`·`helm`·`cape_*` 10등급 그대로) | 한손검 + 방패 | `sword_c` | – | ✔ | – | `SLASH_1H`↔`THRUST_1H`, `WALK_1H`/`DASH_1H` |
| 전사 | 〃 | 양손 대검 | `great` | – | – | – | `SLASH_2H`↔`THRUST_2H`, `WALK_2H`/`DASH_2H` |
| 전사 | 〃 | 창 | `spear` | – | – | – | `THRUST_SPEAR`↔`SWEEP_SPEAR`, `WALK_2H`/`DASH_2H` |
| 도적 | 가죽 (신규 120장 예정) | 단검 + 보조단검 | `dagger_m` | `dagger_o` | – | – | `FLURRY`↔`CROSS_DAGGER`, `WALK_1H`/`DASH_1H` |
| 도적 | 〃 | **양손 클로 (신규)** | `claw` | `claw_off`(flipX) | – | – | `FLURRY`↔`CROSS_DAGGER`, `WALK_1H`/`DASH_1H` |
| 도적 | 〃 | 단검 + 방패 | `dagger_m` | – | ✔ | – | `FLURRY`↔`CROSS_DAGGER` (+방패 유지) |
| 마법사 | 천/로브 (신규 120장 예정) | 양손 지팡이 | `staff` | – | – | – | `CAST`, `WALK_1H`/`DASH_1H` |
| 마법사 | 〃 | **완드 + 마도서 (신규)** | `wand` | `grimoire` | – | – | `CAST`, `WALK_1H`/`DASH_1H` |
| 마법사 | 〃 | **완드 + 방패 (신규)** | `wand` | – | ✔ | – | `CAST` (+방패 유지), `WALK_1H`/`DASH_1H` |
| 궁수 | 경갑 (신규 120장 예정) | **활 + 화살통 (고정 1종, 신규)** | `bow` | – | – | ✔ | `SHOOT`, `WALK_1H`/`DASH_1H` |

- **전사 `도끼` 폐기**: 편성에서 제외한다. 엔진의 `twoH()`/`axe` 폴백·`axe_gi*.png` 자산은 당분간 그대로 둔다(삭제하지 않음).
- 행 수: 전사 3 + 도적 3 + 마법사 3 + 궁수 1 = **10개 로드아웃**, 이 중 신규 자산을 쓰는 로드아웃은 5개(양손 클로 / 완드+마도서 / 완드+방패 / 활+화살통 — 4종 샘플이 전부 등장).
- 12-30 13:09 확정 범위: 신규 총 **160장** = 무기 4종 40장(`claw`·`wand`·`grimoire`·`quiver` × `gi0..gi9`) + 도적·궁수·마법사 갑옷·투구·망토 120장.

---

## 2. 신규 샘플 4종 (gi0) — 규격 · QA

| 파일 (`png/{이름}_gi0_sample.png`) | 크기(px) | bbox | 패딩 L/R/T/B | 피벗(px) | 피벗 정규화 | 잔여 크로마 | 컴포넌트 | 비고 |
|---|---|---|---|---|---|---|---|---|
| `claw_gi0_sample.png` | 340×893 | 320×873 | 10/10/10/10 | (158, 575) | (0.46471, 0.64390) | **0 px** | **1** | 내부 투명 틈 0 |
| `wand_gi0_sample.png` | 159×948 | 139×928 | 10/10/10/10 | (79.5, 760) | (0.50000, 0.80169) | **0 px** | **1** | 내부 투명 틈 0 |
| `grimoire_gi0_sample.png` | 600×800 | 580×780 | 10/10/10/10 | (298, 400) | (0.49667, 0.50000) | **0 px** | **1** | 내부 투명 틈 0 |
| `quiver_gi0_sample.png` | 366×894 | 346×874 | 10/10/10/10 | (152, 450) | (0.41530, 0.50336) | **0 px** | **1** | 내부 투명 틈 5곳 = 실제 음각(끈 고리 15,920px, 화살 사이 1,996px 등) → **투명 유지** |

- 배경: 전부 `#FF00FF` (4종 모두 갈색 가죽·회색 강철·무채색이라 마젠타와 충돌 없음).
- 스타일: 기존 `v2/hero/linear10/{sword,dagger_m,staff,bow}_gi0.png` 와 같은 다크판타지 수작업 픽셀-크리스프 SD2(굵은 짙은 갈색 외곽선, 절제된 목재·가죽·강철, 빛/글로우/스파클/텍스트/그림자 베이크 없음). gi0 = 무장식 일반 등급.
- 방향: 손에 드는 3종(claw·wand·grimoire)은 **위(−y) = 끝/윗면** (기존 sword/dagger/staff gi 자산과 동일). quiver 는 **화살촉이 위**. 좌우 반전 금지(오프핸드는 엔진 `flipX`).
- 누끼(크로마키) 알고리즘: 마젠타 키 `k = min(R,B) − G` (배경 +255, 전경 k≤0). `alpha = clip(1 − k/255, 0, 1)` — 중립 회색(k≤0)은 완전 불투명 유지. 반투명 가장자리는 `F = (RGB − (1−α)·bg)/α` 로 역혼합 후 디스필(`keyness(F) ≤ 0` 강제). `alpha<24 → 0`, 최대 연결 컴포넌트만 유지, `alpha≥16` bbox 로 크롭 후 **상하좌우 10px 투명 패딩**.
- QA: 잔여 크로마(`alpha>0 & keyness>40`) **0 px**, `residual_keyness_max = 0.0`, 단일 컴포넌트(8-연결, α≥128) **1**, 패딩 정확히 10px. `manifest.json` 에 해시·수치 전체 기록.

---

## 3. HERO_RIG SLOT 피팅값 (정확값)

```js
// HERO_RIG SLOT 객체에 추가 (index.html 의 SLOT 정의, bow 항목 다음)
// ── v1.0.20 4직업 신규 4종(claw·wand·grimoire·quiver) 샘플 피팅값 (feat/class4-rig-samples) ──
claw:          { eq: 'claw',     H: 290, fx: 0.46471, fy: 0.64390, rot:   0, gi: 'weapon' },
claw_off:      { eq: 'claw',     H: 290, fx: 0.46471, fy: 0.64390, rot:   0, gi: 'weapon', flipX: true },
wand:          { eq: 'wand',     H: 320, fx: 0.50000, fy: 0.80169, rot:   0, gi: 'weapon' },
grimoire:      { eq: 'grimoire', H: 150, fx: 0.49667, fy: 0.50000, rot:   0, gi: 'weapon' },
quiver:        { eq: 'quiver',   H: 300, fx: 0.41530, fy: 0.50336, rot: -18, gi: 'weapon', attach: [-130, -155] },
```

### 값의 의미 (기존 엔진 규약 그대로)
- `H` — **리그 월드 px(scale=1 기준)로 그릴 그림 높이**. `ovrFor()` 가 `c = H / imgH` 를 곱해 그리므로 그림이 `H` 높이로 그려진다.
  (참고: 기존 `sword_c` 326 · `great` 518 · `spear` 817 · `staff` 672 · `dagger_m` 287 · `dagger_o` 303 · `bow` 586 · `shield` 236.)
- `fx, fy` — **이미지 내 피벗(그립/앵커)의 정규화 좌표**. `ox = fx·W`, `oy = fy·H` 픽셀이 리그 앵커 포인트에 겹친다.
- `rot` — 추가 회전(도, 화면 좌표계: +는 시계방향). `drawSlot` 이 `ang + rot` 로 그린다.
- `eq` — `v2/hero/linear10/{eq}_gi{N}.png` 파일 접두사. `gi` — 등급 인덱스를 가져올 슬롯(`'weapon'`).
- `flipX` — 같은 그림을 좌우 반전해 그린다(피벗은 이미지 중심 기준 대칭 `W − ox`).
- `attach` — (quiver 전용) torso-local 좌표 앵커.

### 피벗 유도 근거 (이미지 픽셀 → 정규화)
| SLOT | 피벗 픽셀 | 근거 |
|---|---|---|
| `claw` / `claw_off` | (158, 575) / 340×893 | 강철 너클 플레이트 바로 아래 **가죽 장갑 손바닥(주먹) 중심** = `hand_palm` 그립이 잡는 자리. 손 위로 발톱 3개(약 200 rig px), 손 아래로 팔뚝 장갑(약 100 rig px)이 전완(image) 위를 덮는다. `fx = 158/340 = 0.46471`, `fy = 575/893 = 0.64390`. |
| `claw_off` | 대칭 (182, 575) | `claw` 와 **같은 `claw_gi{N}.png`** 를 `flipX:true` 로 좌우 반전 → 왼손(보조)용. 별도 이미지 없음(10장으로 양손 완성). |
| `wand` | (79.5, 760) / 159×948 | 가죽 감김 **그립 중앙**(y 640~870 구간의 중앙). `fx = 79.5/159 = 0.50000`, `fy = 760/948 = 0.80169`. |
| `grimoire` | (298, 400) / 600×800 | **표지 중앙**. 방패 앵커(`F.shield.p`)에 표지 중심이 오도록 → 방패와 같은 궤적·무게감. |
| `quiver` | (152, 450) / 366×894 | 끈을 뺀 **통 몸통 중심**, 상단 입구 아래 1/3 지점. `rot: -18°` 로 뒤쪽으로 기울이고, torso-local `attach: [-130, -155]` (등 뒤, 망토 바로 위·몸통 뒤)에 붙인다. |

### 스케일 선정 근거
- `claw` H 290 ≈ `dagger_m` 287 — 발톱 길이가 단검 날 길이와 비슷하고 팔뚝 장갑까지 포함한 크기. (360~390 은 손가락·몸통 대비 과대, 300 이하도 가능하나 290에서 좌우 균형 확인)
- `wand` H 320 ≈ `sword_c` 326 — 한손 검과 동급의 1H 무기 길이(양손 지팡이 672의 약 48%).
- `grimoire` H 150 — 토르소(230)의 약 65%, 방패(236)보다 한 단계 작은 한손 마도서. 표지 108×150 rig px.
- `quiver` H 300 — 통 길이 약 195 + 화살 105 rig px. 상단 입구가 어깨선에 오고 화살촉이 머리 뒤로 살짝 올라온다.

---

## 4. 앵커 본 · 드로우 레이어 순서

`drawCharacter(pose, F, equip, ghost, dir)` (v6.4.2) 레이어 순서 — **굵게**가 신규:

0. `drawCape()` — 망토 메시(가장 뒤)
1. **`quiver`** — `drawSlot('quiver', F.torso.p + rot(attach, F.torso.ang), F.torso.ang)` · **망토 다음, 모든 몸 파츠보다 뒤** (`equip.quiver && SLOT.quiver`)
2. 원경 팔(armF): `upper_arm` → `forearm` → `hand_palm` → **주무기(`sword_c`/`claw`/`wand`/`bow`/`staff`/`great`/`spear`/`dagger_m`)** → `hand_fingers` — 앵커 `F.sword.p = F.gripF`, 각 `F.sword.ang` (= aFF − wristF + 180)
3. 다리: `shin_b` → `boot_b` → `thigh_b` → `shin` → `boot` → `thigh`
4. `torso` → `pelvis` → `cape_top_slim` (어깨 망토 깃)
5. 머리: `hair_back` → `face_*` → `hair_front` (투구 시 `head_helm_*` → `helm`)
6. 근경 팔(armB, 몸통 앞): `upper_arm_b` → `forearm_b` → `hand_palm_b` → **[보조 무기 | `grimoire` | `shield`]** → `hand_fingers_b`
   - 보조 무기(`dagger_o`, `claw_off`): `F.swordB.p / F.swordB.ang` (= gripB, aFB − wristB + 180)
   - **`grimoire`**: `F.shield.p / F.shield.ang` — **방패 앵커 재사용** (pose 의 `shield_dx/dy/ang` + DIE 의 `shd_drop` 그대로)
   - `shield`: `F.shield.p / F.shield.ang`
- `two_hand` 모션(`SLASH_2H`·`THRUST_2H`·`THRUST_SPEAR`·`SWEEP_SPEAR`): 근경 팔 → `hand_palm(F)+hand_palm_b(B)` → 무기 → `hand_fingers(F)+hand_fingers_b(B)`. claw·wand·grimoire·quiver 는 two_hand 아님.

### 앵커 요약
| 토큰 | 앵커 | 각도 |
|---|---|---|
| `claw` | `F.sword.p` (= `F.gripF`, 원경 손 그립) | `F.sword.ang` |
| `claw_off` | `F.swordB.p` (= `F.gripB`, 근경 손 그립) · **flipX** | `F.swordB.ang` |
| `wand` | `F.sword.p` (= `F.gripF`) | `F.sword.ang` |
| `grimoire` | `F.shield.p` (elbow + rot([shield_dx, shield_dy], aFB)) | `F.shield.ang` (= aFB − shield_ang) |
| `quiver` | `F.torso.p + rot([-130,-155], F.torso.ang)` | `F.torso.ang − 18°` |

---

## 5. 모션 매핑 · 토큰 규칙

### 5.1 `attackKey(o)` / `twoH(o)` — 기존 클래스 그대로 재사용 (수정 0)
| 직업·로드아웃 | `o.cls` | `attackKey` (atkVar 0/1) | `twoH` | 걷기/대시 | 쿨다운 모션 |
|---|---|---|---|---|---|
| 도적 양손 클로 | `단검/쌍검` | `FLURRY` / `CROSS_DAGGER` | false | `WALK_1H` / `DASH_1H` | `IDLE`·`HIT`·`DIE` |
| 도적 단검+보조단검 / 단검+방패 | `단검/쌍검` | `FLURRY` / `CROSS_DAGGER` | false | `WALK_1H` / `DASH_1H` | 〃 |
| 마법사 완드+마도서 / 완드+방패 | `지팡이` | `CAST` | false | `WALK_1H` / `DASH_1H` | 〃 |
| 마법사 양손 지팡이 | `지팡이` | `CAST` | false | `WALK_1H` / `DASH_1H` | 〃 |
| 궁수 활+화살통 | `활` | `SHOOT` | false | `WALK_1H` / `DASH_1H` | 〃 |
| 전사 한손검+방패 | `한손검` | `SLASH_1H` / `THRUST_1H` | false | `WALK_1H` / `DASH_1H` | 〃 |
| 전사 양손 대검 | `대검` | `SLASH_2H` / `THRUST_2H` | true | `WALK_2H` / `DASH_2H` | 〃 |
| 전사 창 | `창` | `THRUST_SPEAR` / `SWEEP_SPEAR` | true | `WALK_2H` / `DASH_2H` | 〃 |

→ **신규 무기용 신규 모션 0개**: 클로=쌍수 모션, 완드=시전 모션, 마도서=방패 앵커, 화살통=몸통 추종(고유 본 없음). `attackKey`·`twoH` 함수는 수정하지 않는다.

### 5.2 `resolveEquip(anim)` — 토큰 치환 (수정)
애니 `equip.weapon` 기본값(sword/great/dagger_m/staff/bow/spear)을 장착 토큰으로 치환한다.

```js
function resolveEquip(anim) {
  const ae = anim.equip || {};
  const eq = {};
  const w0 = ae.weapon !== undefined ? ae.weapon : 'sword';
  let w = w0;
  if (state.unarmed) w = null;
  else if (w0 === 'sword') w = state.weapon || null;                       // 1H 계열: sword_c / claw / wand
  else if (w0 === 'great' && (state.weapon === 'axe' || state.weapon === 'spear')) w = state.weapon;
  else if (w0 === 'dagger_m' && state.weapon === 'claw') w = 'claw';        // FLURRY·CROSS_DAGGER 모션 재사용
  else if (w0 === 'staff' && state.weapon === 'wand') w = 'wand';           // CAST 모션 재사용(1H 완드)
  eq.weapon = w;
  // v1.0.20: state.off(장착 보조 토큰: dagger_o / claw_off / grimoire)가 애니 기본값보다 우선.
  //   방패(shield)를 들면 애니 기본 보조단검(dagger_o)은 그리지 않는다(단검+방패 조합).
  eq.off = state.unarmed ? null : (state.off || ((ae.off !== undefined && ae.off !== null && !state.shield) ? ae.off : null));
  // v1.0.20: 1H 완드·단검은 공격 모션에서도 방패 유지(state.shield 는 2H 장비 시 게임쪽에서 false)
  eq.shield = state.shield && !state.unarmed;
  eq.quiver = !!state.quiver && !state.unarmed;                             // 궁수 활+화살통
  eq.helm = state.helm;
  eq.cape = state.cape;
  eq.arm_front = !!ae.arm_front;
  eq.two_hand = !!ae.two_hand;
  eq.weapon_back = !!ae.weapon_back;
  eq.face = ae.face || 'face_idle';
  return eq;
}
```
- `applyState(o)` 에 `state.quiver = !!o.quiver;` 한 줄 추가.
- 부수 효과(의도): ① 단검+방패·완드+방패가 `FLURRY`/`CROSS_DAGGER`/`CAST` 에서도 방패 유지, ② 방패를 들면 애니 기본 `dagger_o` 미표시, ③ `state.off` 로 `dagger_o` 를 넘기면 기존 쌍단검 그대로.

### 5.3 게임쪽 `heroRigEquip(look)` 매핑 (v1.0.20 통합 시)
```js
// 무기 서브타입(예: weapon item 에 sub: 'claw' | 'wand' | 'grimoire' | 'quiver' 플래그)을 함께 읽어 토큰 결정
const isClaw  = cls === '단검/쌍검' && sub === 'claw';
const isWand  = cls === '지팡이'    && sub === 'wand';
const wTok = cls === '한손검' ? 'sword_c' : cls === '대검' ? 'great' : cls === '창' ? 'spear'
  : cls === '단검/쌍검' ? (isClaw ? 'claw' : 'dagger_m')
  : cls === '활' ? 'bow'
  : cls === '지팡이' ? (isWand ? 'wand' : 'staff') : null;
const hasShield = (cls === '한손검') || (cls === '단검/쌍검' && !isClaw) || (isWand);
const shieldOn = hasShield && (equipSub !== 'grimoire' || cls === '한손검') && !(S.wardrobe && S.wardrobe.shield === 'none');
const offTok = isClaw ? 'claw_off'
  : (cls === '단검/쌍검' && !shieldOn) ? 'dagger_o'
  : (isWand && equipSub === 'grimoire') ? 'grimoire' : null;
return {
  cls, armed: !!_W.armed, weapon: wTok, off: offTok,
  shield: shieldOn && offTok !== 'grimoire',
  quiver: cls === '활',            // 활 + 화살통 고정
  helm: !!(g.helm), cape: !!g.cape, armor: !!g.armor, atkVar: hero.atkVar || 0,
  gi: { weapon: wGi, armor: aGi, helm: hGi, cape: cGi, shield: wGi },
};
```
(서브타입 보관 위치·마도서/방패 선택 UI 는 게임 데이터 작업에서 정한다; 엔진 쪽 요구는 `weapon/off/shield/quiver` 네 필드뿐.)

---

## 6. `index.html` 반영용 패치 포인트 (v1.0.20 통합용)

`<script id="hero-rig-engine">` 안에서 바뀌는 곳은 8군데다. (검수 뷰어·프리뷰는 이 패치를 적용한 엔진 사본으로 렌더했다.)

**(1) SLOT 추가** — 3절 코드 블록 그대로 (`bow:` 다음).

**(2) RIG 자리표시자** — `RIG.axe = …` 바로 아래. `drawCharacter` 의 `RIG[token]` 존재 검사와 `SWORD_TIP` 계산용이며, 폴백 이미지(`rig/claw.png` 등)는 없다.
```js
RIG.claw = { file: 'claw.png', w: 340, h: 893, origin: [149, 590], tip: [149, 10] };
RIG.claw_off = { file: 'claw.png', w: 340, h: 893, origin: [191, 590], tip: [191, 10] };
RIG.wand = { file: 'wand.png', w: 159, h: 948, origin: [81, 750], tip: [80, 12] };
RIG.grimoire = { file: 'grimoire.png', w: 600, h: 800, origin: [298, 400] };
RIG.quiver = { file: 'quiver.png', w: 366, h: 894, origin: [152, 450] };
SWORD_TIP.claw = [0, 10 - 590]; SWORD_TIP.claw_off = [0, 10 - 590]; SWORD_TIP.wand = [-1, 12 - 750];
```

**(3) `ovrFor(name)` 반환** — `flipX` 추가:
```js
return { img: m, c: sl.H / (m.h || 1), ox: sl.fx * m.w, oy: sl.fy * m.h, rot: sl.rot || 0, flipX: !!sl.flipX };
```

**(4) `drawPartRaw(surf, origin, p, ang, extra, alpha, flipX)`** — 좌우 반전 지원:
```js
ctx.scale((flipX ? -1 : 1) * k * (ry / rx), k);
...
ctx.drawImage(surf.src, flipX ? -(surf.w - origin[0]) : -origin[0], -origin[1], surf.w, surf.h);
```

**(5) `drawSlot(name, …)`** — `drawPartRaw(..., alpha, ov.flipX)` 로 전달.

**(6) `applyState(o)`** — `state.quiver = !!o.quiver;` 추가.

**(7) `resolveEquip(anim)`** — 5.2절 코드로 교체.

**(8) `drawCharacter(...)`** — 두 군데:
```js
if (equip.cape && !ghost) drawCape(pose, F);
// v1.0.20: 화살통(quiver) — 망토 바로 위(몸통·팔·머리 뒤) 레이어. torso-local attach 앵커에 그린다.
if (equip.quiver && SLOT.quiver) {
  const qa = SLOT.quiver.attach || [-130, -155];
  drawSlot('quiver', add(F.torso.p, rot(qa, F.torso.ang)), F.torso.ang);
}
const P = (name, p, ang, extra) => drawSlot(name, p, ang, extra);
…
      if (off && RIG[off]) {
        // v1.0.20: 마도서(grimoire)는 단검형 손목 축이 아니라 방패와 같은 왼손 고정 앵커(F.shield)로 든다
        if (off === 'grimoire') P('grimoire', F.shield.p, F.shield.ang);
        else P(off, F.swordB.p, F.swordB.ang);
        PH('hand_fingers_b', 'B', F.forearm_B.p, F.forearm_B.ang);
      } else if (equip.shield) { … } else { … }
```

(선택, 검수용) `drawAt(c, o, key, tt, withVfx)` / `poseInfo(o, key, tt)` API — 미니앱 뷰어가 사용. 게임 로직에는 불필요.

---

## 7. 검수(QA) 결과

### 7.1 누끼 QA (`incoming/class4-samples/manifest.json`)
| 샘플 | 잔여 크로마 px | residual max | 컴포넌트 | 패딩 | 불투명 px | 내부 틈 |
|---|---|---|---|---|---|---|
| claw | 0 | 0.0 | 1 | 10/10/10/10 | 172,078 | 0 |
| wand | 0 | 0.0 | 1 | 10/10/10/10 | 61,906 | 0 |
| grimoire | 0 | 0.0 | 1 | 10/10/10/10 | 433,519 | 0 |
| quiver | 0 | 0.0 | 1 | 10/10/10/10 | 177,529 | 5곳 17,990px = 실제 음각(끈 고리 등) → 투명 유지 |

### 7.2 리그 렌더 검수 (HERO_RIG v6.4.2 + 6절 패치)
- **신규 로드아웃 전 모션 렌더**: 양손 클로(`IDLE`·`WALK_1H`·`DASH_1H`·`FLURRY` 3프레임·`CROSS_DAGGER` 3프레임·`HIT`·`DIE`·`SLASH_1H`), 완드+마도서(`IDLE`·`WALK_1H`·`DASH_1H`·`CAST` 4프레임·`HIT`·`DIE`), 완드+방패(`IDLE`·`WALK_1H`·`DASH_1H`·`CAST` 3프레임·`HIT`·`DIE`·`THRUST_1H`), 활+화살통(`IDLE`·`WALK_1H`·`DASH_1H`·`SHOOT` 4프레임·`HIT`·`DIE`) — 오류 0, 앵커 이탈 0.
- **기존 조합 회귀**: 한손검+방패(투구·망토 포함)·양손 대검·창·양손 지팡이·단검+보조단검·단검+방패·활 — 기존과 동일 렌더(패치 전후 동일 프레임 비교).
- **전 17개 애니 키**(`IDLE, WALK_1H, WALK_2H, DASH_1H, DASH_2H, SLASH_1H, SLASH_2H, THRUST_1H, THRUST_2H, THRUST_SPEAR, SWEEP_SPEAR, FLURRY, CROSS_DAGGER, SHOOT, CAST, HIT, DIE`)를 10개 로드아웃에 대해 선택 실행 → 렌더 예외 0. (`WALK_2H`·`DASH_2H`·`SLASH_2H`·`THRUST_2H` 는 2H 모션 자체의 기본 무기(`great`)로, `THRUST_SPEAR`·`SWEEP_SPEAR` 는 `spear` 로 표시됨 — 2H 전용 모션.)
- 미리보기 시트: `incoming/class4-samples/class4_rig_fit_preview.png` (1800×1864) — 도적 양손 클로 4컷, 마법사 완드+마도서 4컷, 궁수 활+화살통 4컷 + 샘플 4종 누끼 썸네일·SLOT + 완드+방패 1컷.
- **검수 뷰어(미니앱)**: `mini-apps/hero-rig-viewer/` (`리깅 전 모션 검수 뷰어`, 🦴). 17개 애니 전체 × 10개 로드아웃을 재생/일시정지·프레임 이동(◀ ▶)·시간 슬라이더·속도(0.25/0.5/1/1.5x)·좌우 반전·확대(0.7~2.5x)·기준점/투구/망토/VFX 토글·각도 수치 표시로 확인한다. Android 성능을 위해 네이티브 `<img>` 드로잉(미맵 캔버스 미사용)과 단순 망토 회전 드로잉을 쓴다(피벗·각도·스케일은 엔진과 동일, 망토의 메시 흔들림만 근사).

---

## 8. `@kimhyeongi309` 생산 인계 — 10등급 160장 (무기 4종 40장 + 3직업 방어구 120장)

> 전체 범위: **무기 4종 × 10등급 = 40장**(이 절 8.1~8.3) + **도적·궁수·마법사 방어구 3직업 × (갑옷 10 + 투구 10 + 망토 20) = 120장** → 합 **160장**. 전사(판금)는 기존 `armor`·`helm`·`cape_*` 10등급 그대로 재사용. 크로마키·패딩·단일 컴포넌트·방향 규칙(8.2)은 방어구 120장에도 동일하게 적용한다.

### 8.1 산출 파일·명명
- 경로: `v2/hero/linear10/{claw,wand,grimoire,quiver}_gi{0..9}.png` — 4종 × 10등급 = **40장**.
- **`claw_off` 파일은 만들지 않는다**: 왼손 클로는 같은 `claw_giN.png` 을 엔진이 `flipX` 로 좌우 반전해 재사용한다.
- (별도 배정) 3직업 방어구 120장: 도적(가죽)·궁수(경갑)·마법사(천/로브) 각 갑옷 10 + 투구 10 + 망토 `cape_back` 10 + `cape_top_slim` 10. 전사는 기존 `armor/helm/cape_*` 10등급 재사용.

### 8.2 각 장 규격 (gi0 샘플과 동일하게 유지)
| 항목 | 규칙 |
|---|---|
| 배경 | 단색 크로마키 **`#FF00FF`** (그림에 보라·마젠타 계열이 들어가는 등급만 `#00FF00`) · 배경 그라데이션·바닥 그림자·텍스트·스파클·글로우 베이크 금지 (오라·이펙트는 게임 VFX 코드 담당) |
| 구도·방향 | 샘플과 **같은 실루엣 방향**. 손 무기 3종은 끝/윗면이 위(−y), `grimoire` 는 표지 정면·세로, `quiver` 는 화살촉 위·끈 오른쪽. **좌우 반전 금지** |
| 피벗 | 등급이 올라가도 그립/앵커가 이미지 안 같은 상대 위치에 오도록 (claw 손바닥 중심 ≈ y 64%, wand 그립 중앙 ≈ y 80%, grimoire 표지 중앙 50%, quiver 통 몸통 중심 ≈ y 50%). 피벗 %는 등급 전체에서 샘플과 균등(±2%p 이내) 권장 — 실루엣이 크게 달라지면 이 브랜치에 기록된 `SLOT` 값을 등급별로 다시 맞춰야 한다 |
| 크기 기준(gi0 실측, 패딩 포함) | claw 340×893 · wand 159×948 · grimoire 600×800 · quiver 366×894 (등급이 올라가며 장식이 커지는 건 좋지만 그립 비율·전체 세로 비율은 유지) |
| 누끼 | 단일 연결 컴포넌트, 잔여 크로마 **0 px**, **외곽 10px 투명 패딩**, 내부의 실제 음각 틈(예: quiver 끈 고리)은 투명 유지(메우지 않음), 투명 알파 출력 |
| 금지 | 텍스트·글자·룬 문양 베이크(상징 엠블럼은 gi0처럼 무채색 금속 각인까지), 검기 아크·화살·발사 섬광을 무기 그림에 포함 |
| 등급 연출 | gi0 일반(무광 목재·가죽·강철) → 상위 등급은 재질·장식·보석·색으로 차등. 기존 `linear10` `sword/staff/bow` gi1~9 톤 규칙과 맞춘다 |
| 검수 | 300%+ 확대 크롭으로 테두리 스필·잔여 크롬 확인, `manifest`용 파일명은 위 명명 규칙 그대로 |

### 8.3 납품 형식
- 이전 `art/equip-gi-*` 브랜치처럼 `incoming/class4/{raw,png}/…` + `manifest.json` 으로 올려 주면, 이쪽에서 검수 후 `v2/hero/linear10/` 로 병합한다(기존 관례). `png/{name}_gi{N}.png` (α 포함) + `raw/{name}_gi{N}_raw.png` (크로마키 원본).

---

## 9. 남은 작업 · 한계
- 이 브랜치는 **샘플·피팅 검증 전용**이다. `index.html`·매니페스트·버전은 바꾸지 않았다 → 실제 게임 반영은 v1.0.20 통합 때 6절 패치 + 게임 무기 데이터(클로·완드·마도서·화살통 서브타입) + `gi1..9` 36장(무기) 및 방어구 120장 배치 후.
- 마도서의 방패 앵커 재사용은 `shield_dx/dy/ang` pose 파라미터를 그대로 쓰므로, 방패와 동일하게 `CAST` 등에서 팔과 함께 기울어 든다(미리보기·스캔으로 확인). 별도 마도서 전용 모션이 필요하면 후속 작업.
- `단검+방패`·`완드+방패`의 공격 중 방패 유지는 이 패치(`eq.shield = state.shield`)의 의도된 변경이다(기존에는 공격 프레임에서 방패가 사라졌음).
- 미니앱 뷰어의 망토는 Android 성능을 위해 단순 회전 드로잉으로 근사했으므로 게임 인게임의 메시 망토 흔들림과는 약간 다르다.
