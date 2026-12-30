# 4직업 확장 — 신규 무기 4종 샘플 & HERO_RIG 피팅 명세

> 브랜치: `feat/class4-rig-samples` (base `main` = `ef9351f`, v1.0.19.1 — **`main` 무수정**)
> 작성: 2026-12-30 (KST) · 대상 엔진: `HERO_RIG` **v6.4.3-class4** (v6.4.2-class4 + 2026-12-30 리깅·시각 피드백 일괄 반영)
> 이 문서는 v1.0.20 통합용 **정확한 SLOT 수치·앵커·레이어 순서·모션 매핑·포즈 수정값·`@kimhyeongi309` 생산 인계**를 담는다.

> **v6.4.3-class4 (2026-12-30) 한 줄 요약** — ① 망토(`cape_back`·`cape_top_slim`·`drawCape`) **전면 폐기** ⇒ 신규 제작 160장 → **100장** ② 창(`spear`) **가로 슬림 `sx 0.42`** ③ **모든 손 180° 정방향 그립**(검지·엄지가 무기 끝을 향함, SHOOT 활 손은 보정값 유지·시위 손은 활 손과 같은 정면 그립) ④ **클로는 주먹 숨기고 손목 관절에 건틀릿 고정** ⑤ **어깨 앵커를 셔츠 어깨선 위로 상향** ⑥ `WALK_2H`·`DASH_1H`(방패돌격)·`DASH_2H`·`SLASH_1H`·`THRUST_1H`·`THRUST_2H`·`THRUST_SPEAR` 포즈 수정 ⑦ 2H 전용 모션에서 보조무기·마도서·방패 숨김 ⑧ 보조무기(보조단검·클로) 장착 시 보조손 가드 자세.

---

## 0. 이 브랜치 산출물

| 경로 | 내용 |
|---|---|
| `incoming/class4-samples/png/claw_gi0_sample.png` | 양손 클로 샘플 (340×893, 10px 패딩) |
| `incoming/class4-samples/png/wand_gi0_sample.png` | 한손 완드 샘플 (159×948) |
| `incoming/class4-samples/png/grimoire_gi0_sample.png` | 마도서 샘플 (600×800) |
| `incoming/class4-samples/png/quiver_gi0_sample.png` | 화살통 샘플 (366×894) |
| `incoming/class4-samples/raw/{claw,wand,grimoire,quiver}_gi0_raw.png` | 크로마키 `#FF00FF` 원본 (1024² / 864×1152) |
| `incoming/class4-samples/class4_rig_fit_preview.png` | **v6.4.3-class4 반영** 4직업 착용 합성 프리뷰 1장 (1800×1874) |
| `incoming/class4-samples/manifest.json` | 파일 해시·QA·피벗·SLOT 기계 판독용 |
| `docs/class4-rig-spec.md` | 이 문서 |
| (워크스페이스, 저장소 밖) `mini-apps/hero-rig-viewer/` | 전 모션 검수 뷰어 미니앱 `리깅 전 모션 검수 뷰어` (v6.4.3-class4, 망토 토글 제거, `손F/B 회전` 표시) |

**범위**: 샘플 **4장(gi0 1장씩)만**. 본생산은 **무기 4종 × 10등급 = 40장 + 도적·궁수·마법사 갑옷 30장 + 투구 30장 = 합 100장**을 `@kimhyeongi309` 담당 (12-30 망토 전면 폐기로 160장 → **100장** 축소).
`index.html`·`ota/`·버전 번호는 이 브랜치에서 **수정하지 않았다** (main 불변, v1.0.20 통합 시 6절 패치 적용).

---

## 1. 4직업 확정 편성 (USER-CONFIRMED 2026-12-30 13:01 KST)

> 현기님 원문: `"각무기 3개씩만들자. 1.전사는 도끼폐기하고 한손검방패,양손대검,창 2.도적은 단검보조단검,양손클로,단검방패 3.마법사도 양손지팡이,한손지팡이+보조무기(마도서)나 방패 4.궁수는 활+화살통 하나만고정"`
> 추가 원문 (12-30): `"망토는 폐기하자"` → **망토 전면 폐기(신규 160장 → 100장)**

| 직업 | 방어구 계열 | 로드아웃 | `state.weapon` | `state.off` | `state.shield` | `state.quiver` | 모션(재사용) |
|---|---|---|---|---|---|---|---|
| 전사 | 판금/경갑 (기존 `armor`·`helm` 10등급 그대로, 망토 없음) | 한손검 + 방패 | `sword_c` | – | ✔ | – | `SLASH_1H`↔`THRUST_1H`, `WALK_1H`/`DASH_1H` |
| 전사 | 〃 | 양손 대검 | `great` | – | – | – | `SLASH_2H`↔`THRUST_2H`, `WALK_2H`/`DASH_2H` |
| 전사 | 〃 | 창 | `spear` | – | – | – | `THRUST_SPEAR`↔`SWEEP_SPEAR`, `WALK_2H`/`DASH_2H` |
| 도적 | 가죽 (신규 갑옷 10 + 투구 10) | 단검 + 보조단검 | `dagger_m` | `dagger_o` | – | – | `FLURRY`↔`CROSS_DAGGER`, `WALK_1H`/`DASH_1H` |
| 도적 | 〃 | **양손 클로 (신규)** | `claw` | `claw_off`(flipX) | – | – | `FLURRY`↔`CROSS_DAGGER`, `WALK_1H`/`DASH_1H` |
| 도적 | 〃 | 단검 + 방패 | `dagger_m` | – | ✔ | – | `FLURRY`↔`CROSS_DAGGER` (+방패 유지) |
| 마법사 | 천/로브 (신규 갑옷 10 + 투구 10) | 양손 지팡이 | `staff` | – | – | – | `CAST`, `WALK_1H`/`DASH_1H` |
| 마법사 | 〃 | **완드 + 마도서 (신규)** | `wand` | `grimoire` | – | – | `CAST`, `WALK_1H`/`DASH_1H` |
| 마법사 | 〃 | **완드 + 방패 (신규)** | `wand` | – | ✔ | – | `CAST` (+방패 유지), `WALK_1H`/`DASH_1H` |
| 궁수 | 경갑 (신규 갑옷 10 + 투구 10) | **활 + 화살통 (고정 1종, 신규)** | `bow` | – | – | ✔ | `SHOOT`, `WALK_1H`/`DASH_1H` |

- **전사 `도끼` 폐기**: 편성에서 제외한다. 엔진의 `twoH()`/`axe` 폴백·`axe_gi*.png` 자산은 당분간 그대로 둔다(삭제하지 않음).
- **망토(`cape_back`·`cape_top_slim`) 전면 폐기 (12-30 확정)**: 편성표·레이어·제작 목록에서 완전 제외한다. 엔진의 `drawCape()`·`cape_back`·`cape_top_slim`·`SLOT.cape_top_slim`·`state.cape`·`equip.cape` 와 뷰어의 `망토` 토글·자산(`cape_back_gi0.png`, `cape_top_slim_gi0.png`, `rig/cape.png`, `rig/cape_top_slim.png`)을 모두 삭제했다. (구 `armor/helm/cape` 해시·에셋 중 `cape_*`만 미사용.)
- 행 수: 전사 3 + 도적 3 + 마법사 3 + 궁수 1 = **10개 로드아웃**, 이 중 신규 자산을 쓰는 로드아웃은 5개(양손 클로 / 완드+마도서 / 완드+방패 / 활+화살통 — 4종 샘플이 전부 등장).
- 12-30 확정 범위: 신규 총 **100장** = 무기 4종 40장(`claw`·`wand`·`grimoire`·`quiver` × `gi0..gi9`) + 도적·궁수·마법사 갑옷 30장 + 투구 30장.

---

## 2. 신규 샘플 4종 (gi0) — 규격 · QA

| 파일 (`png/{이름}_gi0_sample.png`) | 크기(px) | bbox | 패딩 L/R/T/B | 피벗(px) | 피벗 정규화 | 잔여 크로마 | 컴포넌트 | 비고 |
|---|---|---|---|---|---|---|---|---|
| `claw_gi0_sample.png` | 340×893 | 320×873 | 10/10/10/10 | (158, 575) | (0.46471, 0.64390) | **0 px** | **1** | 내부 투명 틈 0 · 피벗 = 손목 관절(장갑 손바닥 중심) 앵커 |
| `wand_gi0_sample.png` | 159×948 | 139×928 | 10/10/10/10 | (79.5, 760) | (0.50000, 0.80169) | **0 px** | **1** | 내부 투명 틈 0 |
| `grimoire_gi0_sample.png` | 600×800 | 580×780 | 10/10/10/10 | (298, 400) | (0.49667, 0.50000) | **0 px** | **1** | 내부 투명 틈 0 |
| `quiver_gi0_sample.png` | 366×894 | 346×874 | 10/10/10/10 | (152, 450) | (0.41530, 0.50336) | **0 px** | **1** | 내부 투명 틈 5곳 = 실제 음각(끈 고리 15,920px, 화살 사이 1,996px 등) → **투명 유지** |

- 배경: 전부 `#FF00FF` (4종 모두 갈색 가죽·회색 강철·무채색이라 마젠타와 충돌 없음).
- 스타일: 기존 `v2/hero/linear10/{sword,dagger_m,staff,bow}_gi0.png` 와 같은 다크판타지 수작업 픽셀-크리스프 SD2(굵은 짙은 갈색 외곽선, 절제된 목재·가죽·강철, 빛/글로우/스파클/텍스트/그림자 베이크 없음). gi0 = 무장식 일반 등급.
- 방향: 손에 드는 3종(claw·wand·grimoire)은 **위(−y) = 끝/윗면** (기존 sword/dagger/staff gi 자산과 동일). quiver 는 **화살촉이 위**. 좌우 반전 금지(오프핸드는 엔진 `flipX`).
- 누끼(크로마키) 알고리즘: 마젠타 키 `k = min(R,B) − G` (배경 +255, 전경 k≤0). `alpha = clip(1 − k/255, 0, 1)` — 중립 회색(k≤0)은 완전 불투명 유지. 반투명 가장자리는 `F = (RGB − (1−α)·bg)/α` 로 역혼합 후 디스필(`keyness(F) ≤ 0` 강제). `alpha<24 → 0`, 최대 연결 컴포넌트만 유지, `alpha≥16` bbox 로 크롭 후 **상하좌우 10px 투명 패딩**.
- QA: 잔여 크로마(`alpha>0 & keyness>40`) **0 px**, `residual_keyness_max = 0.0`, 단일 컴포넌트(8-연결, α≥128) **1**, 패딩 정확히 10px. `manifest.json` 에 해시·수치 전체 기록.

---

## 3. HERO_RIG SLOT 피팅값 (정확값 · v6.4.3-class4)

```js
// HERO_RIG SLOT 객체에 추가 (index.html 의 SLOT 정의, bow 항목 다음)
// ── v1.0.20 4직업 신규 4종(claw·wand·grimoire·quiver) 샘플 피팅값 (feat/class4-rig-samples) ──
claw:          { eq: 'claw',     H: 290, fx: 0.46471, fy: 0.64390, rot:   0, gi: 'weapon' },
claw_off:      { eq: 'claw',     H: 290, fx: 0.46471, fy: 0.64390, rot:   0, gi: 'weapon', flipX: true },
wand:          { eq: 'wand',     H: 320, fx: 0.50000, fy: 0.80169, rot:   0, gi: 'weapon' },
grimoire:      { eq: 'grimoire', H: 150, fx: 0.49667, fy: 0.50000, rot:   0, gi: 'weapon' },
quiver:        { eq: 'quiver',   H: 300, fx: 0.41530, fy: 0.50336, rot: -18, gi: 'weapon', attach: [-130, -155] },
// ── v6.4.3: 창(spear) 가로 슬림 — 기존 spear_gi0.png(123×843)을 그대로 쓰면서 sx로 날렵하게 ──
spear:         { eq: 'spear',    H: 817, fx: 0.50000, fy: 0.52898, rot:   0, gi: 'weapon', sx: 0.42 },
```

### 값의 의미 (기존 엔진 규약 그대로)
- `H` — **리그 월드 px(scale=1 기준)로 그릴 그림 높이**. `ovrFor()` 가 `c = H / imgH` 를 곱해 그리므로 그림이 `H` 높이로 그려진다.
  (참고: 기존 `sword_c` 326 · `great` 518 · `spear` 817 · `staff` 672 · `dagger_m` 287 · `dagger_o` 303 · `bow` 586 · `shield` 236.)
- `fx, fy` — **이미지 내 피벗(그립/앵커)의 정규화 좌표**. `ox = fx·W`, `oy = fy·H` 픽셀이 리그 앵커 포인트에 겹친다.
- `rot` — 추가 회전(도, 화면 좌표계: +는 시계방향). `drawSlot` 이 `ang + rot` 로 그린다.
- `eq` — `v2/hero/linear10/{eq}_gi{N}.png` 파일 접두사. `gi` — 등급 인덱스를 가져올 슬롯(`'weapon'`).
- `flipX` — 같은 그림을 좌우 반전해 그린다(피벗은 이미지 중심 기준 대칭 `W − ox`).
- `attach` — (quiver 전용) torso-local 좌표 앵커.
- `sx` — **(v6.4.3 신규)** 피벗 x 기준 가로 슬림 배율. `drawPartRaw` 의 x 스케일에 곱한다(기본 1). **창 `spear`에 `sx: 0.42`**.

### 3.1 창(`spear`) 슬림 규격 (v6.4.3)
현기님 피드백: `"창은 손잡이가 너무두꺼운거같은데"` → `"아냐 자루만문제가아니고 창날도좀 두꺼워 전채적으로 얇아지면서 뾰족해졋으면졸갯어"` → `"지금은뭔둔기같잖아"`.

- 기존 `spear_gi0.png`(123×843, 내용 103×831)은 자루 38 px · 창날 최대 98 px 로, `H: 817`(≈0.97×)로 거의 그대로 그려져 **자루가 SD 팔뚝 두께에 맞먹는 몽둥이**처럼 보였다.
- 조치: **엔진 `SLOT.spear.sx = 0.42`** 로 가로만 42% 압축(길이·피벗 `fy 0.52898`·`fx 0.5` 불변 — 자루와 창날 모두 중심선 x=61.5 대칭이라 피벗 유지).
  - 결과(리그 월드 px, H=817): 자루 **≈ 15.5 px**(이전 37), 창날 최대 폭 **≈ 40 px**(이전 95), 창날 길이 ≈ 200 px, 전체 831×43 → **세로:가로 ≈ 19 : 1** 의 날렵한 창 실루엣.
- **생산 기준 (신규 창 등급을 다시 뽑거나 PNG 자체를 슬림하게 만들 때)** — 패딩 10px, 세로 843 기준:
  - 자루(손잡이) 폭 **14~18 px** (전체 높이의 약 2%)
  - 창날 최대 폭 **38~46 px** (약 5%), 창날 길이 **190~230 px** (약 25%), 끝은 뾰족한 한 점으로 모이게
  - 손잡이 감김·꼬리 장식도 같은 폭 안에 들어오게(튀어나오는 장식 금지)
  - 위 비율을 지킨 PNG를 납품하면 `sx` 는 `1` 로 두고 `SLOT.spear` 에 `sx: 1` (또는 생략)을 기록한다. 기존 `spear_gi0..9` 를 그대로 쓸 경우 `sx: 0.42` 를 유지한다.
  - ⚠️ 기존 전사 창 10등급(`v2/hero/linear10/spear_gi0..9.png`)도 v1.0.20 통합 시 동일하게 `sx: 0.42` 가 적용되므로, PNG를 다시 뽑지 않아도 전 등급이 함께 슬림해진다.

### 피벗 유도 근거 (이미지 픽셀 → 정규화)
| SLOT | 피벗 픽셀 | 근거 |
|---|---|---|
| `claw` / `claw_off` | (158, 575) / 340×893 | 장갑 손바닥(주먹) 중심 = **손목 관절(`F.gripF`/`F.gripB`)에 놓이는 자리**. v6.4.3부터 주먹(`hand_palm`/`hand_fingers`)을 숨기고 건틀릿만 이 점에 고정한다. 위로 발톱 3개(약 183 rig px), 아래로 팔뚝 장갑·브레이서(약 100 rig px)가 전완(78 px)을 덮는다. `fx = 158/340 = 0.46471`, `fy = 575/893 = 0.64390`. |
| `claw_off` | 대칭 (182, 575) | `claw` 와 **같은 `claw_gi{N}.png`** 를 `flipX:true` 로 좌우 반전 → 왼손(보조)용. 별도 이미지 없음(10장으로 양손 완성). |
| `wand` | (79.5, 760) / 159×948 | 가죽 감김 **그립 중앙**(y 640~870 구간의 중앙). `fx = 79.5/159 = 0.50000`, `fy = 760/948 = 0.80169`. |
| `grimoire` | (298, 400) / 600×800 | **표지 중앙**. 방패 앵커(`F.shield.p`)에 표지 중심이 오도록 → 방패와 같은 궤적·무게감. |
| `quiver` | (152, 450) / 366×894 | 끈을 뺀 **통 몸통 중심**, 상단 입구 아래 1/3 지점. `rot: -18°` 로 뒤쪽으로 기울이고, torso-local `attach: [-130, -155]` (등 뒤, 몸통 뒤)에 붙인다. |
| `spear` | (0.5·W, 0.52898·H) | 손잡이 그립 지점. `sx 0.42` 는 이 x선(이미지 중심선) 기준 압축. |

### 스케일 선정 근거
- `claw` H 290 ≈ `dagger_m` 287 — 발톱 길이가 단검 날 길이와 비슷하고 팔뚝 장갑까지 포함한 크기.
- `wand` H 320 ≈ `sword_c` 326 — 한손 검과 동급의 1H 무기 길이(양손 지팡이 672의 약 48%).
- `grimoire` H 150 — 토르소(230)의 약 65%, 방패(236)보다 한 단계 작은 한손 마도서. 표지 108×150 rig px.
- `quiver` H 300 — 통 길이 약 195 + 화살 105 rig px. 상단 입구가 어깨선에 오고 화살촉이 머리 뒤로 살짝 올라온다.

---

## 4. 앵커 본 · 드로우 레이어 순서 · 손 그립 규칙 (v6.4.3-class4)

### 4.1 어깨 앵커 (전 모션 공통 상향, 12-30 피드백 `"어깨라인은 왜 탈골된 거 마냥"` · `"아래로 축 처져 있고"`)
`RIG.torso` (torso.png 183×230, origin `[91.5, 213.4]`) 의 어깨 앵커를 **아래로 축 처진 위치 → 셔츠 어깨선 안쪽·위**로 올려 붙인다:

| 토큰 | 이전 (torso 이미지 px) | **v6.4.3 (torso 이미지 px)** | torso-local (origin 뺀 값) |
|---|---|---|---|
| `shoulderB` (근경 팔) | `[20.87, 73.48]` | **`[27.0, 57.0]`** | `[-64.5, -156.4]` |
| `shoulderF` (원경 팔) | `[129.45, 63.9]` | **`[125.0, 52.0]`** | `[33.5, -161.4]` |

⇒ 위로 `B −16.5px / F −11.9px`, 안쪽으로 `B +6.1px / F −4.5px`. 모든 모션의 `upper_arm` 원점(어깨 관절)이 이 값을 쓰므로 17모션 전부에 일괄 적용된다. (`fk()` 의 `shB`/`shF` · `upper_arm`·`forearm`·`hand`·무기·방패·클로 체인이 함께 이동한다.)

### 4.2 손 그립 180° 정방향 규칙 (전 무기·전 모션, 12-30 피드백 `"무기 쥔 손 역수 수정"` · `"다른 무기들도 지금 전부 다 방향을 180도 돌려야 할 것 같은데"` · `"활은 활시위 당기는 손도 활처럼 앞을 바라보게 그립을 수정"`)
- 손 스프라이트(`hand_palm`·`hand_fingers`·`hand_palm_b`·`hand_fingers_b`)는 **손가락 4개가 세로로 쌓이고 엄지·검지가 위(−y)** 인 주먹이다.
- 기존 렌더는 손을 전완 각도 `aFF/aFB` 그대로 그려서 **엄지·검지(위)가 팔꿈치 쪽, 새끼(아래)가 무기 끝 쪽** → 검·단검·창·대검이 **새끼 쪽에서 나오는 역수 그립**으로 보였다.
- **규칙(v6.4.3)**: 모든 손 파트를 **그립 앵커(손목점 `F.gripF`/`F.gripB`) 중심으로 180° 돌려** 그린다. `drawCharacter` 의 `PH`:
  ```js
  const HAND_FLIP = 180;
  const PH = (name, side) => {                     // side = 'F' | 'B'
    const d = (side === 'F' ? (pose.handF_rot || 0) : (pose.handB_rot || 0));
    const m = RIG[name]; if (!m) return;
    const gr = m.grip;                             // hand_palm [27.98,37.9] ... hand_fingers_b [19.33,23.39]
    if (side === 'F') drawRigRaw(imgsByName(m.file), gr, F.gripF, F.forearm_F.ang + d + HAND_FLIP);
    else               drawRigRaw(imgsByName(m.file), gr, F.gripB, F.forearm_B.ang + d + HAND_FLIP);
  };
  ```
  ⇒ 검지·엄지 쪽이 **무기 끝/손끝 방향**을 향하고, 빈손은 주먹이 아래로 향한다(`WALK_2H` 빈손 `"주먹이 아래를 향하게"`).
- **SHOOT 예외(활)** — `handF_rot`/`handB_rot` 는 그립 중심 추가 회전(deg)이다.
  - 활 든 손(F): 기존 `handF_rot = 90 − wristF` 가 세로 활 그립(주먹 세움)을 만들었으므로, 180° 보정을 상쇄하도록 **모든 키의 `handF_rot` 에서 −180** 을 뺀 값으로 교체(예: `153.4→-26.59`, `113.4→-66.56`). 결과 회전은 기존과 동일.
  - 시위 당기는 손(B): **`handB_rot` 를 키별로 추가**해 활 손과 같은 정면 그립이 되게 한다. `handB_rot = (aSword − 90) − aFB − 180` (키 값: `-63.00, -51.15, -43.26, -88.99, -88.99, -88.96, -91.17, -64.00, -63.00` — t=0.00 … 0.92 순).
  - 다른 모션은 `handF_rot`/`handB_rot` 없음(0).

### 4.3 클로(claw) — 주먹 숨김 · 손목 관절 고정 건틀릿 (12-30 피드백 `"클로는 무기처럼 쥐는 게 아니라 손에 고정하는 장갑 같은 건데 … 주먹 없애고 손관절에 고정시켜야지"`)
- `claw`(주무기) / `claw_off`(보조) 를 들면 그 손의 **`hand_palm`·`hand_fingers`(주먹)를 아예 그리지 않는다.**
- 건틀릿은 **손목(손 관절)점 `F.gripF` / `F.gripB` 에 전완 축 그대로**(`F.forearm_F.ang + 180` / `F.forearm_B.ang + 180`) 고정한다 — 손목 `wristF/wristB`·`wpn_slide`·`wpn_drop` 의 영향을 받지 않는다(무기처럼 쥐지 않으므로).
- 그림상: 브레이서·장갑(피벗 아래 ≈100 rig px)이 전완을 덮고, 강철 너클 플레이트 + 발톱 3개(피벗 위 ≈183 rig px)가 손끝 밖으로 뻗는다. 보조 클로는 같은 그림 `flipX`.
- 표시 각도(`poseInfo.ang.weapon/off`)도 클로일 때는 `forearm.ang + 180` 을 반환한다.

### 4.4 레이어 순서 (`drawCharacter(pose, F, equip, ghost, dir)` · v6.4.3)

0. ~~`drawCape()`~~ **삭제(망토 폐기)**
1. **`quiver`** — `drawSlot('quiver', F.torso.p + rot(attach, F.torso.ang), F.torso.ang)` · 모든 몸 파츠보다 뒤 (`equip.quiver && SLOT.quiver`)
2. 원경 팔(armF): `upper_arm` → `forearm` → [**클로면 `claw`(주먹 생략)** | 아니면 `hand_palm` → 주무기(`sword_c`/`wand`/`bow`/`staff`/`great`/`spear`/`dagger_m`) → `hand_fingers`] — 앵커 `F.sword.p = F.gripF`, 각 `F.sword.ang` (= aFF − wristF + 180); 클로는 `F.gripF`, `F.forearm_F.ang + 180`
3. 다리: `shin_b` → `boot_b` → `thigh_b` → `shin` → `boot` → `thigh`
4. `torso` → `pelvis` (~~`cape_top_slim`~~ 삭제)
5. 머리: `hair_back` → `face_*` → `hair_front` (투구 시 `head_helm_*` → `helm`)
6. 근경 팔(armB, 몸통 앞): `upper_arm_b` → `forearm_b` → [**보조 클로면 `claw_off`(주먹 생략)** | 아니면 `hand_palm_b` → [보조 무기 | `grimoire` | `shield`] → `hand_fingers_b`]
   - 보조 무기(`dagger_o`): `F.swordB.p / F.swordB.ang` (= gripB, aFB − wristB + 180)
   - **`grimoire`**: `F.shield.p / F.shield.ang` — **방패 앵커 재사용** (pose 의 `shield_dx/dy/ang` + DIE 의 `shd_drop` 그대로)
   - `shield`: `F.shield.p / F.shield.ang`
- `two_hand` 모션(`SLASH_2H`·`THRUST_2H`·`THRUST_SPEAR`·`SWEEP_SPEAR`): 근경 팔 → `hand_palm(F)+hand_palm_b(B)` → 무기 → `hand_fingers(F)+hand_fingers_b(B)`. claw·wand·grimoire·quiver 는 two_hand 아님.
- **2H 전용 모션 호환(v6.4.3)**: `resolveEquip` 이 `eq.two_hand` 일 때 `eq.off = null; eq.shield = false;` → 다른 로드아웃으로 2H 모션을 강제해도 `대검 + 보조단검` 같은 조합이 그려지거나 판독기에 표시되지 않는다.

### 앵커 요약
| 토큰 | 앵커 | 각도 |
|---|---|---|
| `claw` | `F.gripF` (손목 관절) · 주먹 숨김 | `F.forearm_F.ang + 180` (전완 직결, wrist 무시) |
| `claw_off` | `F.gripB` (손목 관절) · 주먹 숨김 · **flipX** | `F.forearm_B.ang + 180` |
| `wand` | `F.sword.p` (= `F.gripF`) | `F.sword.ang` |
| `grimoire` | `F.shield.p` (elbow + rot([shield_dx, shield_dy], aFB)) | `F.shield.ang` (= aFB − shield_ang) |
| `quiver` | `F.torso.p + rot([-130,-155], F.torso.ang)` | `F.torso.ang − 18°` |
| `spear` | `F.sword.p` (= `F.gripF`), `sx 0.42` | `F.sword.ang` |

---

## 5. 모션 매핑 · 토큰 규칙 · 조건부 포즈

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

### 5.2 `resolveEquip(anim)` — 토큰 치환 (v6.4.3)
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
  // eq.cape 삭제(v6.4.3 망토 폐기)
  eq.arm_front = !!ae.arm_front;
  eq.two_hand = !!ae.two_hand;
  // v6.4.3: 2H 전용 모션(SLASH_2H·THRUST_2H·THRUST_SPEAR·SWEEP_SPEAR)에서는 보조무기/마도서/방패를 숨긴다
  if (eq.two_hand) { eq.off = null; eq.shield = false; }
  eq.weapon_back = !!ae.weapon_back;
  eq.face = ae.face || 'face_idle';
  return eq;
}
```
- `applyState(o)` 에 `state.quiver = !!o.quiver;` 한 줄 추가 (그리고 `state.cape` 삭제).
- 부수 효과(의도): ① 단검+방패·완드+방패가 `FLURRY`/`CROSS_DAGGER`/`CAST` 에서도 방패 유지, ② 방패를 들면 애니 기본 `dagger_o` 미표시, ③ `state.off` 로 `dagger_o` 를 넘기면 기존 쌍단검 그대로, ④ **2H 모션 강제 표시 시 보조무기/방패/마도서 미표시**.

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
  helm: !!(g.helm), armor: !!g.armor, atkVar: hero.atkVar || 0,   // cape 필드 삭제
  gi: { weapon: wGi, armor: aGi, helm: hGi, shield: wGi },
};
```

### 5.4 장비 조건부 포즈 오버레이 `applyEquipPose(anim, pose)` (v6.4.3 신규)
`evalAnim` 의 keys 분기에서 `pose = evalKeys(anim, ta)` 직후 호출한다.
```js
function applyEquipPose(anim, pose) {
  if (state.unarmed) return;
  if (anim.shield_pose && state.shield) { Object.assign(pose, anim.shield_pose); return; }
  if (anim.offweapon_pose && !state.shield && (state.off === 'dagger_o' || state.off === 'claw_off' || state.off === 'claw')) {
    Object.assign(pose, anim.offweapon_pose);
  }
}
```
- `anim.shield_pose` — 방패를 들었을 때의 전용 자세. **`DASH_1H`**: `{ armB_upper: 94, armB_fore: 30, shield_dx: 5.5, shield_dy: 93.3, shield_ang: -80 }` → 방패를 몸·얼굴 앞에 세운 **방패돌격** (방패 중심 ≈ (212,−275), 각 ≈ −2°, 눈은 방패 위로 보임). 미착용(단검·완드·활·지팡이·클로)이면 기존 키 포즈 그대로.
- `anim.offweapon_pose` — 보조손에 무기(보조단검·보조클로)를 들었을 때의 **쌍수 가드 자세**. **`SLASH_1H`·`THRUST_1H`·`DASH_1H`**: `{ armB_upper: 65, armB_fore: 50, wristB: 25 }` → 보조손 단검을 가슴 앞으로 들고 칼끝이 앞위(≈ +45~60°)를 향한다(이전에는 방패 팔 자세라 보조단검이 아래로 축 늘어졌다).

### 5.5 `SHOOT` 손 회전 키 값 (v6.4.3)
| t | 0.00 | 0.08 | 0.20 | 0.36 | 0.52 | 0.57 | 0.66 | 0.78 | 0.92 |
|---|---|---|---|---|---|---|---|---|---|
| `handF_rot` (활 손) | −26.59 | −49.76 | −60.60 | −66.56 | −66.56 | −62.78 | −58.34 | −32.58 | −26.59 |
| `handB_rot` (시위 손) | −63.00 | −51.15 | −43.26 | −88.99 | −88.99 | −88.96 | −91.17 | −64.00 | −63.00 |

---

## 6. `index.html` 반영용 패치 포인트 (v1.0.20 통합용 · v6.4.3 기준)

`<script id="hero-rig-engine">` 안에서 바뀌는 곳이다. (검수 뷰어·프리뷰는 이 패치를 적용한 엔진 사본 `v6.4.3-class4` 로 렌더했다.)

### 6.1 엔진 코드

**(1) SLOT** — 3절 코드 블록 그대로 (`bow:` 다음) + `spear:` 줄에 `sx: 0.42` 추가, **`cape_top_slim` SLOT 삭제**.

**(2) RIG 자리표시자 + 어깨 앵커** — `RIG.axe = …` 바로 아래. `drawCharacter` 의 `RIG[token]` 존재 검사와 `SWORD_TIP` 계산용이며, 폴백 이미지(`rig/claw.png` 등)는 없다.
```js
RIG.claw = { file: 'claw.png', w: 340, h: 893, origin: [149, 590], tip: [149, 10] };
RIG.claw_off = { file: 'claw.png', w: 340, h: 893, origin: [191, 590], tip: [191, 10] };
RIG.wand = { file: 'wand.png', w: 159, h: 948, origin: [81, 750], tip: [80, 12] };
RIG.grimoire = { file: 'grimoire.png', w: 600, h: 800, origin: [298, 400] };
RIG.quiver = { file: 'quiver.png', w: 366, h: 894, origin: [152, 450] };
SWORD_TIP.claw = [0, 10 - 590]; SWORD_TIP.claw_off = [0, 10 - 590]; SWORD_TIP.wand = [-1, 12 - 750];
// v6.4.3 어깨 앵커 상향 (DATA.rig.torso)
shoulderB: [27.0, 57.0],   // (이전 [20.87, 73.48])
shoulderF: [125.0, 52.0],  // (이전 [129.45, 63.9])
```
**망토 제거** — `DATA.rig.cape`·`cape_top_slim`, `DATA.const.capeAttach/capeDx/capeTopSlim`, `DATA.base/anims` 의 `cape_*` 필드와 `anims[].cape` 블록, `const CAPE_*`, `capeGrid()`, `drawCape()`, `tri()`, `state.cape`, `GI.cape`, `LIN_FILE.cape`, `equip.cape`, `drawCharacter` 의 `drawCape()`·`cape_top_slim` 호출, `poseInfo.ang.cape` 를 모두 삭제한다. (에셋 `v2/hero/rig/cape.png`, `cape_top_slim.png`, `v2/hero/linear10/cape_back_gi0..9.png`, `cape_top_slim_gi0..9.png` 는 참조하지 않음.)

**(3) `ovrFor(name)` 반환** — `flipX` + `sx`:
```js
return { img: m, c: sl.H / (m.h || 1), ox: sl.fx * m.w, oy: sl.fy * m.h, rot: sl.rot || 0, flipX: !!sl.flipX, sx: sl.sx || 1 };
```

**(4) `drawPartRaw(surf, origin, p, ang, extra, alpha, flipX, sx)`** — 좌우 반전 + 가로 슬림:
```js
ctx.scale((flipX ? -1 : 1) * k * (ry / rx) * (sx || 1), k);
ctx.drawImage(surf.src, flipX ? -(surf.w - origin[0]) : -origin[0], -origin[1], surf.w, surf.h);
```

**(5) `drawSlot(name, …)`** — `drawPartRaw(..., alpha, ov.flipX, ov.sx)` 로 전달.

**(6) `applyState(o)`** — `state.quiver = !!o.quiver;` 추가, `state.cape` 삭제.

**(7) `resolveEquip(anim)`** — 5.2절 코드 (eq.cape 삭제, two_hand → off/shield null).

**(8) `drawCharacter(...)`** — 4.2절 `PH`(HAND_FLIP 180 · 그립 중심 회전), 4.3절 클로 분기, 망토 호출 삭제:
```js
// 원경 팔(비 twoHand)
if (!twoHand) {
  if (clawF) P('claw', F.gripF, F.forearm_F.ang + 180);               // 주먹 숨김
  else { PH('hand_palm','F'); /* 무기… */ PH('hand_fingers','F'); }
}
// 근경 팔(비 twoHand)
} else if (clawB) {
  P(off === 'claw' ? 'claw_off' : off, F.gripB, F.forearm_B.ang + 180);
} else {
  PH('hand_palm_b','B');
  if (off && RIG[off]) { if (off === 'grimoire') P('grimoire', F.shield.p, F.shield.ang); else P(off, F.swordB.p, F.swordB.ang); PH('hand_fingers_b','B'); }
  else if (equip.shield) { PH('hand_fingers_b','B'); P('shield', F.shield.p, F.shield.ang); }
  else PH('hand_fingers_b','B');
}
```

**(9) `applyEquipPose(anim, pose)`** — 5.4절 함수 추가 + `evalAnim` 의 keys 분기에서 `evalKeys` 직후 호출. `swordFrame()` 의 `anim.cape` 블록 삭제.

**(10) `poseInfo` (검수용)** — `ang.handF/handB`(= forearm.ang + hand?F/B_rot + 180), `pt.shF/shB/elbF/elbB` 추가. 클로면 `ang.weapon/off` 는 `forearm_F/B.ang + 180`.

### 6.2 애니메이션(포즈) 데이터 수정값 (DATA.anims)

| 애니 | 키 | 수정 내용 (v6.4.3) |
|---|---|---|
| 전체 | — | `cape_*` 필드·`cape` 블록 삭제. `RIG.torso.shoulderB/F` 상향(위 (2)). |
| `SHOOT` | 전 키 | `handF_rot -= 180` / `handB_rot` 추가 — 5.5절 표 |
| `DASH_1H` | — | `shield_pose`·`offweapon_pose` 추가 — 5.4절 |
| `DASH_2H` | 0.0 / 0.25 / 0.5 | 대검을 몸 뒤로 **낮게 수평**으로 길게 끌며 돌격: `armF_upper −5.17 / −1.4 / −5.17`, `armF_fore −32.89 / −45.02 / −32.89`, `wristF −11.94 / −0.58 / −11.94`, `bik 1 · bik_x 0 · bik_y 64 · bik_flip 1` (양손이 수평 대검 자루를 잡고 Blade 각 = −90° = 뒤로 수평, 그립 높이 y≈−206) |
| `SLASH_1H` | — | `offweapon_pose` 추가 — 5.4절 (손 그립 180°는 4.2절 공통) |
| `THRUST_1H` | 0.22 / 0.28 | 팔을 앞으로 쭉 뻗은 수평 찌르기: `rootX 32 / 33`, `torso 20 / 20.5`, `head −13 / −13.5`, `armF_upper 109 / 110`, `armF_fore 3`, `wristF 2` (aSword = 90°, 팔 직선 −85°). `offweapon_pose` 추가 |
| `THRUST_2H` | 0.18 / 0.24 / 0.30 / 0.42 | 양팔 쭉 뻗어 대검을 앞으로 길게: 0.18 `rootX 12·torso 12·head −6` / 0.24 `rootX 34·torso 34·head −22·armF_upper 117.56·armF_fore 49.16·wristF −38.71·bik 1·bik_x 0·bik_y 64·bik_flip 1` / 0.30 같은 값에 `rootX 35` / 0.42 `rootX 12·torso 12·head −6` (그립 x≈275 → 이전 179보다 +96 앞, 수평 aSword 90°) |
| `THRUST_SPEAR` | 0.24 / 0.30 | 양팔 쭉 뻗어 창 수평 찌르기: `rootX 32 / 33`, `torso 22`, `head −13`, `armF_upper 111`, `armF_fore 3`, `wristF 2`, `bik 1 · bik_x 0 · bik_y 110 / 112 · bik_flip 1` (`wpn_slide −18 / −22` 유지) |
| `SLASH_2H` | — | 키 수정 없음(손 180°·어깨 상향만 적용) — 와이드 아크·팔/어깨/손목 정렬 유지 |

---

## 7. 검수(QA) 결과

### 7.1 누끼 QA (`incoming/class4-samples/manifest.json`)
| 샘플 | 잔여 크로마 px | residual max | 컴포넌트 | 패딩 | 불투명 px | 내부 틈 |
|---|---|---|---|---|---|---|
| claw | 0 | 0.0 | 1 | 10/10/10/10 | 172,078 | 0 |
| wand | 0 | 0.0 | 1 | 10/10/10/10 | 61,906 | 0 |
| grimoire | 0 | 0.0 | 1 | 10/10/10/10 | 433,519 | 0 |
| quiver | 0 | 0.0 | 1 | 10/10/10/10 | 177,529 | 5곳 17,990px = 실제 음각(끈 고리 등) → 투명 유지 |

### 7.2 리그 렌더 검수 (HERO_RIG v6.4.3-class4)
- **전 17개 애니 키 × 10개 로드아웃 = 170회 스윕**(`IDLE, WALK_1H, WALK_2H, DASH_1H, DASH_2H, SLASH_1H, SLASH_2H, THRUST_1H, THRUST_2H, THRUST_SPEAR, SWEEP_SPEAR, FLURRY, CROSS_DAGGER, SHOOT, CAST, HIT, DIE`) → 렌더 예외 0 · 콘솔/페이지 오류 0 · 누락 에셋(4xx) 0.
- **미니앱 뷰어(headless Chromium)**: 390×844 · 360×800 모두 가로 넘침 0 · 버튼 최소 44px 충족 · 모션 17 · 로드아웃 10 · 망토 버튼/문구 0.
- **피드백 항목별 시각 검증(뷰어 스테이지 내부 확인샷)**:
  - `WALK_2H` t=0.26: 어깨 앵커 상향으로 상완이 셔츠 어깨선에 붙고, 빈 주먹이 아래를 향함.
  - `DASH_1H` t=0.14 (한손검+방패): 방패가 몸·얼굴 앞에 수직(−2°)으로 선 **방패돌격** 자세(눈은 방패 위로 보임). 단검+방패·완드+방패도 동일. 비방패 로드아웃은 기존 키 포즈 + 보조무기 가드.
  - `DASH_2H` t=0.14: 대검이 몸 뒤 허리 높이(y≈−206)에서 **수평·길게** 뻗음.
  - `SLASH_1H` t=0.43 (한손검+방패): 손 180° 보정으로 검지·엄지가 칼날 쪽 — 역수 그립 해소. t=0.11 (단검+보조단검): 보조단검이 가슴 앞 가드로 올라옴.
  - `SLASH_2H` t=0.43: 와이드 아크 유지, 어깨·팔·손목 정렬 정상.
  - `THRUST_1H` t=0.28: 팔 직선(−85°), 검 수평(aSword 90°).
  - `THRUST_2H` t=0.30: 양팔 신장, 수평 대검 — 그립 x≈275 (이전 179).
  - `THRUST_SPEAR` t=0.30: 양팔 신장, 창 수평·슬림(sx 0.42), 양손 정방향 그립.
  - `CROSS_DAGGER` claw t=0.05/0.24: 주먹 없이 양팔 건틀릿, 손목 관절 고정.
  - `SHOOT` t=0.36: 활 손(F) 세로 활 그립 유지, 시위 당기는 손(B)도 활 손과 같은 정면 그립.
  - `dagger_dual + SLASH_2H` 강제: 판독기 `장착: 무기 대검` 만 표시(보조·방패 `–`), 보조단검 미렌더.
- 미리보기 시트: `incoming/class4-samples/class4_rig_fit_preview.png` (1800×1874) — 도적 양손 클로 4컷, 마법사 완드+마도서 4컷, 궁수 활+화살통 4컷, 전사 개선 포즈 4컷(걷기 2H·방패돌격·대검 수평 대시·양팔 뻗은 찌르기) + 샘플 4종 누끼 썸네일·SLOT + 반영 요약.
- **검수 뷰어(미니앱)**: `mini-apps/hero-rig-viewer/` (`리깅 전 모션 검수 뷰어`, 🦴, v6.4.3-class4). 17개 애니 × 10개 로드아웃을 재생/일시정지·프레임 이동(◀ ▶)·시간 슬라이더·속도(0.25/0.5/1/1.5×)·좌우 반전·확대(0.7~2.5×)·기준점/투구/VFX 토글·각도 수치 표시로 확인한다. 12칸 판독기의 `망토` 칸은 `손F/B 회전` 으로 교체, 망토 토글·망토 에셋 삭제. Android 성능을 위해 네이티브 `<img>` 드로잉(미맵 캔버스 미사용).

---

## 8. `@kimhyeongi309` 생산 인계 — 10등급 **100장** (무기 4종 40장 + 3직업 갑옷·투구 60장)

> 전체 범위: **무기 4종 × 10등급 = 40장**(이 절 8.1~8.3) + **도적·궁수·마법사 갑옷 30장 + 투구 30장 = 60장** → 합 **100장**. **망토(`cape_back`·`cape_top_slim`)는 폐기 — 만들지 않는다.** 전사(판금)는 기존 `armor`·`helm` 10등급 그대로 재사용.

### 8.1 산출 파일·명명
- 경로: `v2/hero/linear10/{claw,wand,grimoire,quiver}_gi{0..9}.png` — 4종 × 10등급 = **40장**.
- **`claw_off` 파일은 만들지 않는다**: 왼손 클로는 같은 `claw_giN.png` 을 엔진이 `flipX` 로 좌우 반전해 재사용한다.
- 3직업 방어구 60장: 도적(가죽)·궁수(경갑)·마법사(천/로브) 각 갑옷 10 + 투구 10. 전사는 기존 `armor/helm` 10등급 재사용. **망토 60장 제외.**

### 8.2 각 장 규격 (gi0 샘플과 동일하게 유지)
| 항목 | 규칙 |
|---|---|
| 배경 | 단색 크로마키 **`#FF00FF`** (그림에 보라·마젠타 계열이 들어가는 등급만 `#00FF00`) · 배경 그라데이션·바닥 그림자·텍스트·스파클·글로우 베이크 금지 (오라·이펙트는 게임 VFX 코드 담당) |
| 구도·방향 | 샘플과 **같은 실루엣 방향**. 손 무기 3종은 끝/윗면이 위(−y), `grimoire` 는 표지 정면·세로, `quiver` 는 화살촉 위·끈 오른쪽. **좌우 반전 금지** |
| 피벗 | 등급이 올라가도 그립/앵커가 이미지 안 같은 상대 위치에 오도록 (claw 손목 관절 ≈ y 64%, wand 그립 중앙 ≈ y 80%, grimoire 표지 중앙 50%, quiver 통 몸통 중심 ≈ y 50%). 피벗 %는 등급 전체에서 샘플과 균등(±2%p 이내) 권장 |
| **클로(claw) 형태** | **손에 낀 건틀릿**이다 — 피벗(손목) 아래로 전완을 덮는 가죽 브레이서·장갑(약 100 rig px), 피벗 위로 강철 너클 플레이트 + 발톱 3개(약 183 rig px). 완드처럼 손잡이를 쥐는 형태(자루+손잡이)로 그리지 않는다. |
| 크기 기준(gi0 실측, 패딩 포함) | claw 340×893 · wand 159×948 · grimoire 600×800 · quiver 366×894 (등급이 올라가며 장식이 커지는 건 좋지만 그립 비율·전체 세로 비율은 유지) |
| 누끼 | 단일 연결 컴포넌트, 잔여 크로마 **0 px**, **외곽 10px 투명 패딩**, 내부의 실제 음각 틈(예: quiver 끈 고리)은 투명 유지(메우지 않음), 투명 알파 출력 |
| 금지 | 텍스트·글자·룬 문양 베이크(상징 엠블럼은 gi0처럼 무채색 금속 각인까지), 검기 아크·화살·발사 섬광을 무기 그림에 포함. **망토 이미지 제작 금지.** |
| 등급 연출 | gi0 일반(무광 목재·가죽·강철) → 상위 등급은 재질·장식·보석·색으로 차등. 기존 `linear10` `sword/staff/bow` gi1~9 톤 규칙과 맞춘다 |
| 검수 | 300%+ 확대 크롭으로 테두리 스필·잔여 크롬 확인, `manifest`용 파일명은 위 명명 규칙 그대로 |

### 8.3 창(`spear`) 슬림 기준 (참고 · 기존 전사 창 10등급 교체용)
기존 `spear_gi0..9.png` 는 v6.4.3 엔진에서 `SLOT.spear.sx = 0.42` 로 그려 슬림하게 보인다. 이미지를 새로 뽑을 때는 3.1절 비율(**자루 14~18 px · 창날 38~46 px · 창날 길이 190~230 px @ 너비 10px 패딩·높이 843 기준**, 전체 세로:가로 ≈ 18~20 : 1, 뾰족한 끝)을 지키고, 납품 시 `manifest.json` 에 `sx: 1` 로 기록해 달라고 알려 준다.

### 8.4 납품 형식
- 이전 `art/equip-gi-*` 브랜치처럼 `incoming/class4/{raw,png}/…` + `manifest.json` 으로 올려 주면, 이쪽에서 검수 후 `v2/hero/linear10/` 로 병합한다(기존 관례). `png/{name}_gi{N}.png` (α 포함) + `raw/{name}_gi{N}_raw.png` (크로마키 원본).

---

## 9. 남은 작업 · 한계
- 이 브랜치는 **샘플·피팅 검증 + 리깅 피드백 반영 전용**이다. `index.html`·매니페스트·버전은 바꾸지 않았다 → 실제 게임 반영은 v1.0.20 통합 때 6절 패치 + 게임 무기 데이터(클로·완드·마도서·화살통 서브타입) + `gi1..9` 36장(무기) 및 방어구 60장 배치 후. (망토 제거로 v1.0.20 통합 시 `cape_*` 에셋·참조 정리 필요.)
- 창 슬림은 엔진 `SLOT.spear.sx 0.42` 로 처리했다 — 게임 쪽 `HERO_RIG` v6.4.2 `SLOT`·`drawPartRaw` 에 `sx` 인자를 넣어야 반영된다(6절 (1)(3)(4)(5)).
- 마도서의 방패 앵커 재사용은 `shield_dx/dy/ang` pose 파라미터를 그대로 쓰므로, 방패와 동일하게 `CAST` 등에서 팔과 함께 기울어 든다. 별도 마도서 전용 모션이 필요하면 후속 작업.
- `단검+방패`·`완드+방패`의 공격 중 방패 유지는 의도된 변경이다(기존에는 공격 프레임에서 방패가 사라졌음). 2H 전용 모션에서 보조무기·방패를 숨기는 것도 의도된 변경.
- 포즈 수정(`DASH_1H` 방패돌격, `DASH_2H`, `THRUST_1H/2H/SPEAR`, `SHOOT` 손 회전, 보조무기 가드 오버레이)은 **키프레임 값 수정 + 조건부 오버레이**다. 게임 쪽 통합 시 같은 `DATA.anims` 값과 `applyEquipPose` 를 그대로 옮긴다.
- 미니앱 뷰어는 Android 성능을 위해 단순 회전 드로잉을 쓴다(브레이서-전완 정렬·손목 고정은 엔진과 동일).
