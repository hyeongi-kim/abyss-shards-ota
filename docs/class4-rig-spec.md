# 4직업 확장 — 신규 무기 4종 샘플 & HERO_RIG 피팅 명세

> 브랜치: `feat/class4-rig-samples` (base `main` = `ef9351f`, v1.0.19.1 — **`main` 무수정**)
> 작성: 2026-12-30 (KST) · 갱신: 2026-12-31 (KST) · 대상 엔진: `HERO_RIG` **v6.4.11-class4** (v6.4.10: 보조단검 `dagger_o` **상시 역수 그립 `rot: 180`** · `OFF_BLADE_FLIP` 삭제 · `FLURRY` 2타 B / `CROSS_DAGGER` B 밑→위 궤적 재정렬 · `DASH_1H`/`DASH_2H` 방패·닌자·마법사 텔레포트 · 클로 스크래치 1.5× · `SWORD_TIP` 완드/클로 스케일 수정 / **v6.4.11**: `DASH_1H`·`DASH_2H` 고개 `head` **−16°**(시선 정면·목 이음새 유지) · `clawScratchInto` **대폭 확대**(길이 440·간격 34·굵기 17.5·휨 0.20·전방 앵커 이동))
> 이 문서는 v1.0.20 통합용 **정확한 SLOT 수치·앵커·레이어 순서·모션 매핑·포즈 수정값·`@kimhyeongi309` 생산 인계**를 담는다.

> **v6.4.3-class4 (2026-12-30) 한 줄 요약** — ① 망토(`cape_back`·`cape_top_slim`·`drawCape`) **전면 폐기** ⇒ 신규 제작 160장 → **100장** ② 창(`spear`) **가로 슬림 `sx 0.42`** ③ **모든 손 180° 정방향 그립**(검지·엄지가 무기 끝을 향함, SHOOT 활 손은 보정값 유지·시위 손은 활 손과 같은 정면 그립) ④ **클로는 주먹 숨기고 손목 관절에 건틀릿 고정** ⑤ **어깨 앵커를 셔츠 어깨선 위로 상향** ⑥ `WALK_2H`·`DASH_1H`(방패돌격)·`DASH_2H`·`SLASH_1H`·`THRUST_1H`·`THRUST_2H`·`THRUST_SPEAR` 포즈 수정 ⑦ 2H 전용 모션에서 보조무기·마도서·방패 숨김 ⑧ 보조무기(보조단검·클로) 장착 시 보조손 가드 자세.

> **v6.4.4-class4 (2026-12-30) 한 줄 요약** — ① **주먹↔무기 각도 1:1 고정**: 손 각도를 전완(`forearm.ang + 180`)이 아니라 **쥔 무기 축**(`F.sword.ang` / `F.swordB.ang`)에 종속시켰다(`fistAngles()`). 주무기·보조단검·양손 공유 자루 오프셋 **0°**(= v6.4.3 승인 정방향 그립과 동일한 각도), 활만 **−90°**(= `SLOT.bow.rot`). v6.4.3에서 `wristF`/`wristB` 가 무기를 돌릴 때 무기만 주먹 안에서 따로 돌던 버그(최대 175.3° 드리프트) 해소 ⇒ 검증 드리프트 **0.000°**. ② **`FLURRY`·`CROSS_DAGGER` 타격대 상향**: 아래(다리 부근)로 휘던 궤적을 어깨 위로 넘겨 **가슴/상체 앞 높이**에서 베도록 팔·손목 재설계(타이밍·프리즈·이징 유지). ③ **클로 전용 야수식 할퀴기 포즈**(`claw_keys`): 클로 장착 시 `FLURRY`·`CROSS_DAGGER` 는 어깨를 크게 열어 뒤위로 감았다가 팔 전체(어깨+팔꿈치)를 앞으로 쭉 뻗어 가슴 높이에서 할퀸다(손목 펄럭임 없음, `wristF/B = 0`). ④ **클로 전용 VFX**: 클로일 때 검 리본을 **발톱 3줄 나란한 날카로운 곡선 할퀴기 자국**으로 교체(`slash`·`flurry` kind). ⑤ **`SWEEP_SPEAR` 대형화**: `SLASH_2H` 급의 큰 뒤틀림 windup·큰 호·긴 follow-through로 확대. ⑥ 빈손(`WALK_2H`)·방패·마도서·클로·활 시위 손은 기존 규칙 유지, `DIE` 의 `wpn_drop` 은 전완 그립으로 블렌드 복귀.

> **v6.4.5-class4 (2026-12-30) 한 줄 요약** — 비클로 블레이드(`SLASH_1H`·`SLASH_2H`·`SWEEP_SPEAR`·`FLURRY`·`CROSS_DAGGER`) 슬래시 VFX 를 칼끝·그립 원시 표본 폴리라인(팔꿈치 굽힘·런지·몸통 기울기로 물결 `~~` 치고 꺾이던 리본)에서 **충격 자세 가슴 중심(+앞쪽 오프셋) 고정 피벗의 수학적으로 깨끗한 초승달 원호 `)`** 로 교체(`arcInto()`): `startAngle→endAngle` 단조 스윕(실제 휘두름 방향·현재 `t` 진행도 일치), 반지름 `R` 일정, 두께 `0px(꼬리) → 최대(앞날 80%) → 0px(끝)`, 각도 분할 ≥32. 색·가산 4겹(글로우→청색→코어→흰 심선)·불꽃·플래시·셰이크는 그대로. **클로 3줄 할퀴기 자국(`clawScratchInto`)·찌르기(`thrust`) 리본은 무변**(pixel diff 0).

> **v6.4.6-class4 (2026-12-30) 한 줄 요약** — `FLURRY`·`CROSS_DAGGER` 를 **단검(`keys`)·양손 클로(`claw_keys`) 모두** "깨작깨작 닭 날개 퍼덕임"에서 **전신 무게이동 + 풀 익스텐션 대형 암살/야수 풀스윙**으로 전면 개편. ① **windup**: `rootX −16~−20` 뒤로 빼고 `pelvis+torso` 합 **−14°~−16°** 코일, `rootY` **+8~+8.6px** 스프링 크라우치, 공격 팔은 어깨/머리 뒤로 크게 젖힘(굴곡 36° 이하, ext 0.95), 반대 팔은 **뒤·아래 카운터밸런스**(aU 62 / aF 48, 칼끝 aW 238°·클로 228°). ② **impact**: `rootX +30 / +34 / +36` 스냅, `torso 22 / 25 / 26`(+`pelvis`), 넓은 스탠스(`fF_cx 106~110` · `fB_cx −52~−60`, 폭 **122→166px**), 팔꿈치 **완전 신장**(굴곡 **6~14°**, ext **0.99~1.00**), 임팩트 팔 끝 `x` **502~518**(단검) / **452~469**(클로). ③ **회복**: 타격 직후 반동 키 **0.215 / 0.395**(elbow-cock: aU 95 / aF 195, 단검 aW 240°)로 팔을 머리 위로 말아올려 칼끝이 천장·바닥을 찌르지 않게 하고 뒤·아래 트레일로 착지. ④ **`freeze: null`**(`FLURRY`·`CROSS_DAGGER`): 키 배열의 중복 홀드 키(0.16·0.18 / 0.34·0.36 / 0.52·0.54, 0.21·0.27)가 이미 히트 정지를 담고 있는데 `freeze` 윈도우가 같은 구간을 이중 차감해 tl→ta 타임라인이 되감기던(v6.4.5 에서 tl 0.36→ta 0.30, 0.54→ta 0.48 로 재생) 문제 제거 ⇒ **`tl == ta`**. ⑤ VFX 는 `arcInto`·`clawScratchInto` **무수정**으로 새 궤적을 자동 추적(FLURRY 단검 sweep **137~143°→172°**, R 358~363→395~398; `CROSS_DAGGER` F **40.6→98.4°** · B 113.7→109.7° / R 277→353; 클로 자국 L 673~700→**754~780** / CROSS F 277.7→**315.9** · B 394.8→**571.5**). ⑥ 엔진 라벨·뷰어 부제 **`v6.4.6-class4`**(엔진 코드 로직 변경은 라벨 외 0, DATA 만 수정).

> **v6.4.7-class4 (2026-12-30) 한 줄 요약** — ① **보조단검(`dagger_o`) 역수 그립(180°)**: `SLOT.dagger_o` 에 **`rot: 180`** 추가 — 주먹(`hand_palm_b`/`hand_fingers_b`)은 종전처럼 `F.swordB.ang`(`OFF_HAND_OFFSET 0°`)에 고정한 **정방향 그대로** 두고 **칼날 그림만 피벗(fx 0.498, fy 0.83248) 기준 180° 회전**한다(그립=피벗이 주먹 안에 그대로 고정, 이탈 0px). ⇒ 보조단검은 블레이드가 주먹 아래(새끼 쪽)로, 포멜(자루 끝)이 엄지 쪽으로 나온다. `fistAngles()`·`swordFrame`·다른 9종 무기는 무수정. ② **VFX 칼끝 반전 추적**: `vfxState()` 의 `offTip` 을 `SLOT[off].rot` 만큼 회전(`rot(SWORD_TIP[off], offRot)`) — `arcInto`·충격점(`impactTA`)·플래시가 실제로 그려진 역수 칼끝을 추적한다. `poseInfo().ang.off` 도 `F.swordB.ang + SLOT[off].rot`(= 그려진 칼날 축, dagger_o 는 +180°)을 보고 ⇒ `ang.handB − ang.off = 180°`(역수, 의도). ③ **`FLURRY` 3타 방향 교대**: 1타 F(정수) 위→아래 유지 · **2타 B(역수) 아래→위 상승 베기**로 B 키 재설계(0.215·0.25·0.30·0.34·0.36·0.395) · 3타 F(정수) 위→아래 유지. B 2타 `arcInto` 스윕 **−190.2°**(ang0 143.3° → ang1 −47.0°, R 362.0, T 43.1, mono, backtrack 0) — 꼬리 저뒤(발목 높이)에서 발밑을 감아 오른쪽을 지나 앞위(−47°)로 상승, 칼끝 최저 y −17.5(지면 위). `claw_keys` B 도 2타 상승(0.25 windup (85,45)·0.30 mid (−55,−85)·0.34 impact (−105,−105)) — 자국 L 791.4, A(−360,−112)→B(370,−419), 상승 22°. ④ **`CROSS_DAGGER` X자 교차**: 0.21·0.27 impact — **F(정수) 팔 앞위 완전 신장**(aU=aF=205≡−155°, wF 245, 칼날 D_F 140° 아래앞 대각 ╲, 칼끝 (344,−234), R 242.5) · **B(역수) 팔 앞아래 완전 신장**(aU=aF=−55°, wB 250, D_B 55° 위앞 대각 ╱, 칼끝 (361,−404), R 280.0). 두 칼날이 가슴 앞 **(260.1, −333.3)** 에서 X자로 교차(블레이드 43% / 51% 지점, 충격 플래시 F (313,−270)·B (320,−375)). F 스윕 +103.4°(−91.0°→+12.4° 위→아래앞), B 스윕 **−113.3°**(88.4°→−24.9° 아래→위앞), 둘 다 mono·backtrack 0·칼끝 최저 y −20.5. B windup 0.11 (95,65,w265,D 160)·mid 0.16 (−15,−40,w210,D 110) 로 팔이 수직을 지날 때 칼끝이 지면을 찌르지 않게 조정, follow 0.37 B (−115,−125,w200,D 35). `claw_keys` 는 F 0.21/0.27 (305,305) 앞아래 · B (−95,−95) 앞위 — 3줄 자국이 **(358,−345)** 에서 교차(자국 L F 422.9 / B 564.7). ⑤ 엔진 라벨·뷰어 부제 **`v6.4.7-class4`**.
> **v6.4.8-class4 (2026-12-30) 한 줄 요약** — ① **`dagger_o` `rot: 180` → `0` 원복**: v6.4.7의 `rot: 180`은 **v6.4.6에서 이미 아래(새끼 쪽)를 향하던 칼날을 위로 뒤집은 것**이라 역수 그립이 반대로 보였다(현기님 `"ㅋㅋㅋ 역수로 잡으라니까 손 방향만 바꾸고 칼 방향은 그대로냐 왜"` → `"손 방향은 역수가 아니라 정수 방향 아까 그대로 두고 칼날만 아래로 향하게 하는 거야"`). `rot: 0`으로 되돌리면 **주먹은 v6.4.6과 같은 정방향 그대로**, 칼날은 주먹 아래(새끼 쪽)·포멜은 엄지 쪽을 향한다. `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H` 등 15모션×10로드아웃은 **v6.4.6과 픽셀 동일**(해시 비교). ② **`FLURRY`·`CROSS_DAGGER` B `wristB` +180**: v6.4.7은 `rot: 180` 전제로 B 손목을 정했으므로, `rot: 0`에서는 그대로 두면 칼날이 180° 반대로 선다. v6.4.7에서 바꾼 B 키에만 `wristB`를 +180(팔 각도·타이밍·`claw_keys` 는 그대로) ⇒ 그려진 칼날 방향·`arcInto` 궤적·X자 교차는 v6.4.7 의도 그대로(FLURRY 2타 B 상승 −190.2°, CROSS B −113.3°, 교차점 (260.1, −333.3))이면서 주먹은 칼날과 함께 돌아 **v6.4.6의 정방향 손**이 된다. ③ `poseInfo().ang.off`·`vfxState().offTip` 은 `SLOT[off].rot` 을 읽으므로 `rot: 0` 과 자동 동기(`ang.handB − ang.off = 0.000°`). ④ 엔진 라벨·뷰어 부제 **`v6.4.8-class4`**.
> **v6.4.9-class4 (2026-12-30) 한 줄 요약** — 현기님 `"올려베기 모션은 그대로 두고 칼날 그림만 아래쪽으로 향하게 하라고 임마"`. ① **`FLURRY` 2타 B(올려베기, `ta 0.215~0.395`)에서 보조단검(`dagger_o`) 스프라이트만 그립 피벗 기준 `+180°`** 로 그린다(애니별 시간창 `OFF_BLADE_FLIP = { FLURRY: [[0.215, 0.395]] }` → `pose.offBladeFlip` → `P(off, F.swordB.p, F.swordB.ang + offFlip)`). **팔(`armB_upper`/`armB_fore`)·주먹(`handB = F.swordB.ang`)·`fistAngles()`·`wristB` 키·`SLOT.dagger_o.rot: 0`·`arcInto` VFX·다른 16모션·다른 9로드아웃은 v6.4.8 과 100% 동일**(포즈 수치 diff 0, 픽셀 해시 845/850 동일). ② `t=0.34`: v6.4.8 포멜 ↙·칼날 ↗(45°) → v6.4.9 포멜 ↗·**칼날 ↙(225°)** — 주먹은 45° 그대로(픽셀 동일). ③ VFX 호(`arcInto` −190.2°)는 무수정: 아래→위 오른쪽 상승 스윕 그대로(호 청색 픽셀 변경 0px). 칼 그림 끝이 반대쪽(↙)을 향하므로 임팩트 플래시(호 끝·앞위)와 칼 그림 끝이 반대편에 놓이는 것은 의도(칼날은 아래/뒤를 향한 채 올려 벰). ④ `poseInfo().ang.off` 도 그려진 칼날 축(+180)을 보고(`ang.handB − ang.off = 180°` in window), 그 외 샘플은 v6.4.8 과 동일. ⑤ 엔진 라벨·뷰어 부제 **`v6.4.9-class4`**.

> **v6.4.10-class4 (2026-12-31) 한 줄 요약** — 현기님 `"엄지 쪽에 칼날이 가 있다고 첫 시작이"` / `"그러다가 갑자기 새끼 쪽으로 칼날이 갔다고"` / `"왜 역수가 아니라 정수로 하냐고"` / `"교차베기 쌍수도"` / `"그것도 저거처럼 궤적이랑 역수 상태로 시원하게 위로 올려"` / `"대시에서 방패가 방향이 좌우반전된 거 같은데"` / `"쌍검하고 클로 같은 경우는 닌자 대시처럼 양팔을 뒤로 뻗는 느낌으로"` / `"마법사는 대시가 아니라 텔레포트여야 하는데"` / `"대시할 때 목이 너무 정면을 바라보고 꼿꼿이 서 있다"` / `"갑옷 이음새에서 목이 떨어져 나온 것처럼"` / `"클로는 VFX가 좀 작네"` / `"완드는 VFX가 완전히 떨어진 허공에서"`. ① **보조단검(`dagger_o`) 상시 역수 그립**: `SLOT.dagger_o.rot: 180` **한 규칙**(손 `handB = F.swordB.ang`, 위(−y)=엄지·검지=**포멜**, 아래(+y)=새끼=**칼날**) — 애니별 시간창 `OFF_BLADE_FLIP`·`offBladeFlipAt`·`pose.offBladeFlip` **완전 삭제**(중간 반전 0). ② **`FLURRY` 2타 B**: `wristB` 0.215/**262**·0.250/**233**·0.300/**155**·0.34/**169**·0.36/**181**·0.395/**228** + **0.33 키 신설(170)** → 그려진 칼날 150→**202(↓↙ f8)**→120(f9)→**90(→ f10)**→86→74→62→가드 58, `arcInto` **−173.3°**(154.9→−18.5, R 336.4) 아래→앞위. ③ **`CROSS_DAGGER` B**: `wristB` 0.06/**225**·0.11/**210**·0.16/**195**·0.21/**250**·0.27/**250**·0.37/**200**·0.53/**210**, B 스윙 창 `0.15→0.13`, `arcInto` **−171.4°**(146.5→−24.9, R 280) — 0.21 충격 **X 교차(F 140° ╲ · B 55° ╱)** 유지. ④ **`DASH_1H`/`DASH_2H`**: 고개 `head` **+14°**(angH 56, 상체 기울기와 정렬·목 이음새 정합), `DASH_1H` 방패돌격 `shield_pose` = `{armB_upper 94, armB_fore 30, shield_dx −40, shield_dy 30, shield_ang −98}`(런타임 방패각 **+16°** — 돌진 방향으로 기울여 전면이 앞을 향함, 눈은 방패 위로), 쌍수(보조단검·양손 클로) **`ninja_pose`** 양팔 뒤로 뻗음, 마법사(`staff`/`wand`) **`mage_keys` 텔레포트**(응축→블링크 아웃→전방 `rootX +130` 재등장→정착, 루프용 2차 소멸). ⑤ **클로 스크래치 VFX 1.5×**(`Ls` 250→290, 3줄 간격 17→25.5, 굵기 8→12, 휨 0.14→0.17) · **`SWORD_TIP.wand` `[0,−230.74]`**(보석 중심)·**`claw` `[18.19,−183.53]` / `claw_off` `[−18.19,−183.53]`**(발톱 끝, 렌더 스케일 환산). ⑥ `version: '6.4.10-class4'` + 뷰어 부제.

> **v6.4.11-class4 (2026-12-31) 한 줄 요약** — 현기님 `"목이붙은건좋은데 아래를보고있잖아"` / `"우리그리고  클로vfx 크기도 좀 크우자고하지않앗야 아직도 시원찮네"`. ① **`DASH_1H`·`DASH_2H` 고개 `head` 14° → −16°**(모든 키) — `angH = pelvis+torso+head` 이므로 14° 는 angH 56°(과도한 숙임), 0~−2° 도 angH 40~42° 로 여전히 아래를 봄. 3×·전신 렌더 스윕으로 **−16°(angH 24~29°)** 확정: 눈은 앞을 똑바로 보고 고개는 돌진 방향으로 자연스럽게 기울며, 턱이 갑옷 깃을 덮어 목 이음새 유지(뚫린 틈 0px, `HEAD_ATTACH`·다른 15모션 무변경). ② **클로 스크래치 VFX 대폭 확대**: `Ls` 290→**440**(`min(440,max(360,L*1.05))`), 3줄 간격 25.5→**34**(`CLAW_SCRATCH_OFF*2.0`), 굵기 12→**17.5**, 휨 0.17→**0.20**, 시작점을 `clearX = max(torso.x+105, head.x+110)` 까지 진행방향으로 밀어 얼굴·몸통을 가리지 않게 함(전방 이동 63~283px). `FLURRY` 3타·`CROSS_DAGGER` X 교차·`SLASH_1H`(클로) 전부 시원하게 커짐 — 1.0× 뷰어에서는 FLURRY/CROSS 우측 끝 ~20~30%가 캔버스 경계 밖, 0.8× 이하에서 전체 확인. ③ `version: '6.4.11-class4'` + 뷰어 부제.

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
| (워크스페이스, 저장소 밖) `mini-apps/hero-rig-viewer/` | 전 모션 검수 뷰어 미니앱 `리깅 전 모션 검수 뷰어` (v6.4.11-class4, 망토 토글 제거, `손F/B 회전` 표시 — 손 각도는 실제 고정값, 슬래시 궤적 초승달 원호 `)`, 보조단검 **상시 역수 `rot: 180`**(중간 반전 없음), `FLURRY` 2타 B 밑→위(202→120→90→86→74→62), `CROSS_DAGGER` B 밑→위 + X 교차, `DASH_1H` 방패돌격(+16°)·쌍수 닌자 대시·마법사 텔레포트, `DASH_1H/2H` 고개 **−16°(시선 정면)**, 클로 스크래치 **대폭 확대(440·34·17.5·0.20)**) |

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
- `rot` — 추가 회전(도, 화면 좌표계: +는 시계방향). `drawSlot` 이 `ang + rot` 로 그린다. **v6.4.8: `dagger_o` 는 `rot: 0`**(v6.4.7의 `rot: 180` 원복 — 주먹 축(`F.swordB.ang`) 그대로, 칼날은 주먹 아래/새끼 쪽·포멜은 엄지 쪽).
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

## 4. 앵커 본 · 드로우 레이어 순서 · 손 그립 규칙 (v6.4.4-class4)

### 4.1 어깨 앵커 (전 모션 공통 상향, 12-30 피드백 `"어깨라인은 왜 탈골된 거 마냥"` · `"아래로 축 처져 있고"`)
`RIG.torso` (torso.png 183×230, origin `[91.5, 213.4]`) 의 어깨 앵커를 **아래로 축 처진 위치 → 셔츠 어깨선 안쪽·위**로 올려 붙인다:

| 토큰 | 이전 (torso 이미지 px) | **v6.4.3 (torso 이미지 px)** | torso-local (origin 뺀 값) |
|---|---|---|---|
| `shoulderB` (근경 팔) | `[20.87, 73.48]` | **`[27.0, 57.0]`** | `[-64.5, -156.4]` |
| `shoulderF` (원경 팔) | `[129.45, 63.9]` | **`[125.0, 52.0]`** | `[33.5, -161.4]` |

⇒ 위로 `B −16.5px / F −11.9px`, 안쪽으로 `B +6.1px / F −4.5px`. 모든 모션의 `upper_arm` 원점(어깨 관절)이 이 값을 쓰므로 17모션 전부에 일괄 적용된다. (`fk()` 의 `shB`/`shF` · `upper_arm`·`forearm`·`hand`·무기·방패·클로 체인이 함께 이동한다.)

### 4.2 손 그립 180° 정방향 규칙 + 주먹↔무기 각도 1:1 고정 (전 무기·전 모션, 12-30 피드백 `"무기 쥔 손 역수 수정"` · `"다른 무기들도 지금 전부 다 방향을 180도 돌려야 할 것 같은데"` · `"활은 활시위 당기는 손도 활처럼 앞을 바라보게 그립을 수정"`)
- 손 스프라이트(`hand_palm`·`hand_fingers`·`hand_palm_b`·`hand_fingers_b`)는 **손가락 4개가 세로로 쌓이고 엄지·검지가 위(−y)** 인 주먹이다.
- 기존 렌더는 손을 전완 각도 `aFF/aFB` 그대로 그려서 **엄지·검지(위)가 팔꿈치 쪽, 새끼(아래)가 무기 끝 쪽** → 검·단검·창·대검이 **새끼 쪽에서 나오는 역수 그립**으로 보였다.
- **규칙(v6.4.3)**: 모든 손 파트를 **그립 앵커(손목점 `F.gripF`/`F.gripB`) 중심으로 180° 돌려** 그린다(`HAND_FLIP = 180`). ⇒ 검지·엄지 쪽이 **무기 끝/손끝 방향**을 향하고, 빈손은 주먹이 아래로 향한다(`WALK_2H` 빈손 `"주먹이 아래를 향하게"`).
- **규칙(v6.4.4 — 주먹↔무기 각도 1:1 고정)**: v6.4.3 까지는 손 각도가 전완(`F.forearm_F.ang + 180` / `F.forearm_B.ang + 180`)에 고정돼 있어, `wristF`/`wristB` 가 무기를 돌리는 모든 모션(`SLASH_1H`·`SLASH_2H`·`THRUST_*`·`SWEEP_SPEAR`·`FLURRY`·`CROSS_DAGGER`·`CAST`·`IDLE`·`WALK_*`·`DASH_*`·`HIT`·`DIE`)에서 **무기만 주먹 안에서 따로 돌았다**(최대 드리프트 175.3°). 이제 손 각도는 **쥔 무기 축**을 따라간다 — `fistAngles(pose, F, equip)` 하나를 `drawCharacter`·`poseInfo` 가 공용한다:
  ```js
  const HAND_FLIP = 180;
  const SWORD_HAND_OFFSET = 0;    // F손 ↔ 주무기(F.sword.ang)
  const OFF_HAND_OFFSET   = 0;    // B손 ↔ 보조무기(F.swordB.ang) · 양손 공유 자루(F.sword.ang)
  const BOW_HAND_OFFSET   = -90;  // F손 ↔ 활 그림 축(SLOT.bow.rot = -90)

  function fistAngles(pose, F, equip) {
    const HF = pose.handF_rot || 0, HB = pose.handB_rot || 0;
    const wp = equip.weapon, off = equip.off;
    const twoHand = !!equip.two_hand;
    const weaponBack = (!!equip.weapon_back || (pose.wpn_back || 0) > 0.5);
    const drop = min(max(pose.wpn_drop || 0, 0), 1);            // DIE 무기 놓침 진행도
    const fArm = F.forearm_F.ang + HF + HAND_FLIP;
    const bArm = F.forearm_B.ang + HB + HAND_FLIP;
    // F손: 주무기(검·대검·창·지팡이·완드·단검) / 활. 클로는 주먹 없음. 등에 멘 무기(WALK_2H)는 빈손 → 전완 그립.
    const fHasWeapon = !!wp && wp !== 'claw' && !(weaponBack && !twoHand);
    const fLocked = F.sword.ang + (wp === 'bow' ? BOW_HAND_OFFSET : SWORD_HAND_OFFSET);
    const handF = fHasWeapon ? fLocked + (fArm - fLocked) * drop : fArm;
    // B손: 양손 그립(two_hand 모션 또는 bik>0.5 로 자루에 IK 한 DASH_2H) → 주무기 축.
    //      보조무기(dagger_o) → 보조무기 축. 방패·마도서·빈손·활 시위 손은 전완 그립(handB_rot 포함).
    let handB = bArm;
    const bOnMain = !!wp && wp !== 'claw' && RIG[wp] && (twoHand || (pose.bik || 0) > 0.5) && !(weaponBack && !twoHand);
    if (bOnMain) handB = F.sword.ang + OFF_HAND_OFFSET;
    else if (off && off !== 'grimoire' && RIG[off] && off !== 'claw' && off !== 'claw_off') handB = F.swordB.ang + OFF_HAND_OFFSET;
    return { handF: handF, handB: handB };
  }
  // drawCharacter: const FA = fistAngles(pose, F, equip);
  //   PH(name,'F') → drawRigRaw(imgsByName(m.file), gr, F.gripF, FA.handF)
  //   PH(name,'B') → drawRigRaw(imgsByName(m.file), gr, F.gripB, FA.handB)
  ```
  - **오프셋 근거**: 손 스프라이트는 손가락 4개가 세로로 쌓이고 위(−y)가 검지·엄지인 정방향 그립이다. 무기 자산의 축(+y 자루 ~ −y 끝)과 손 축이 같아 **오프셋 0°** — `wristF=0` 프레임의 v6.4.3 승인 각도(`forearm.ang + 180` ≡ `F.sword.ang`)와 **정확히 같은 각도**라 승인된 손 방향이 그대로 보존된다. 활만 `SLOT.bow.rot = −90°` 로 그려지므로 주먹도 **−90°**(v6.4.3 SHOOT 손 각도와 동일).
  - **비고정 유지(의도)**: `WALK_2H`(무기를 등에 멤, `weaponBack && !twoHand` 빈손) · 방패 · 마도서(`grimoire` 는 `F.shield.ang`) · 활 시위 당기는 손(B, `handB_rot` 이 활 축 −90° 에 고정) · 클로(주먹 생략) · `DIE` 의 `wpn_drop`(drop 진행도만큼 전완 그립으로 블렌드 복귀 — 무기가 손을 떠나면 주먹이 무기를 따라 돌지 않음).
  - **검증(v6.4.4)**: 10모션 × 10로드아웃 × 61샘플에서 `ang.handF − ang.weapon`(무기 0° / 활 −90°), `ang.handB − ang.weapon`(양손·DASH_2H), `ang.handB − ang.off`(보조단검) 모두 **최대 드리프트 0.000°** (v6.4.3: 175.3° / 보조단검 167.3° / 양손 B 124.1°).
- **SHOOT 예외(활)** — `handF_rot`/`handB_rot` 는 그립 중심 추가 회전(deg)이다.
  - 활 든 손(F): v6.4.4 `fistAngles` 가 `F.sword.ang + BOW_HAND_OFFSET(−90°)` = 활 그림 축으로 고정한다. SHOOT 키의 `handF_rot`(`−26.59 … −66.56`)는 `90 − wristF − 180` 이라 이 값과 정확히 같은 각도를 주며, 데이터는 그대로 둔다.
  - 시위 당기는 손(B): **`handB_rot` 를 키별로 추가**해 활 손과 같은 정면 그립이 되게 한다. `handB_rot = (aSword − 90) − aFB − 180` (키 값: `-63.00, -51.15, -43.26, -88.99, -88.99, -88.96, -91.17, -64.00, -63.00` — t=0.00 … 0.92 순) → `aFB + handB_rot + 180 = F.sword.ang − 90` 항상 일정.
  - 다른 모션은 `handF_rot`/`handB_rot` 없음(0).
- **보조단검 `dagger_o` — v6.4.8 `rot: 0` (v6.4.7의 `rot: 180` 원복)** — `dagger_o` 도 다른 무기와 같은 규칙이다: **주먹은 정방향 그대로**(`OFF_HAND_OFFSET = 0`, `handB = F.swordB.ang`), `SLOT.dagger_o.rot = 0` 이라 칼날은 주먹 축을 따라 **그립 아래(새끼 쪽)** 로 뻗고 **포멜이 엄지 쪽**에 온다(그림 자체가 tip=−y·포멜=+y 이고, v6.4.6과 동일). 그립점=피벗이라 주먹 안 고정은 그대로다.
  - v6.4.7의 `rot: 180` 은 그 칼날을 위로 뒤집어(포멜이 새끼 쪽) 역수 그립이 반대로 보였고, `FLURRY`/`CROSS_DAGGER` B 의 `wristB` 도 그 전제로 정해져 있었다 → v6.4.8에서 `rot: 0` + 그 B `wristB`들만 +180 으로 재정렬(§6.6).
  - `arcInto`·충격점은 `offTip = rot(SWORD_TIP[off], SLOT[off].rot)` 으로 **그려진 칼끝**을 추적한다(`rot: 0` 이므로 `SWORD_TIP[dagger_o]` 그대로).
  - `poseInfo().ang.off` 도 `F.swordB.ang + SLOT[off].rot` 을 반환한다(뷰어 `보조 °`·레이저 = 실제 칼날 방향). ⇒ `ang.handB − ang.off = 0.000°` (v6.4.4~v6.4.6과 동일).
  - `dagger_m`(주무기 단검)·검·대검·창·지팡이·완드·활·클로·방패·마도서는 `rot` 없음(0°) — 수정 0.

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

## 6. `index.html` 반영용 패치 포인트 (v1.0.20 통합용 · v6.4.6 기준)

`<script id="hero-rig-engine">` 안에서 바뀌는 곳이다. (검수 뷰어·프리뷰는 이 패치를 적용한 엔진 사본 `v6.4.6-class4` 로 렌더했다.)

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

**(10) `poseInfo` (검수용)** — `ang.handF/handB` 는 v6.4.4부터 **실제로 그려지는 고정 각도**(`fistAngles(rp.pose, F, eq).handF/handB`)를 그대로 보고한다(이전: forearm.ang + hand?F/B_rot + 180). 표시용 `ang.weapon/off/handF/handB` 는 `0..360°` 로 정규화(`wrap360`, 예: CROSS_DAGGER B `431.9°→71.9°`). `pt.shF/shB/elbF/elbB` 추가. 클로면 `ang.weapon/off` 는 `forearm_F/B.ang + 180`.

**(11) v6.4.4 — `fistAngles()` 주먹↔무기 각도 1:1 고정** — 4.2절 코드 그대로. `drawCharacter` 의 `PH` 는 `const FA = fistAngles(pose, F, equip);` 를 써서 `drawRigRaw(..., F.gripF, FA.handF)` / `(..., F.gripB, FA.handB)`. 상수 `SWORD_HAND_OFFSET = 0`, `OFF_HAND_OFFSET = 0`, `BOW_HAND_OFFSET = -90` (=`SLOT.bow.rot`).

**(12) v6.4.4 — `claw_keys` 분기(클로 전용 포즈)** — `evalKeys` 를 배열 인자형으로 리팩터하고, `evalAnim`·`swordFrame` 이 공통으로 쓰는 `poseAtTa` 를 둔다:
```js
function evalKeys(anim, ta) { return evalKeysArr(anim.keys, ta); }
function evalKeysArr(keys, ta) { /* 기존 evalKeys 본문 그대로: keys[0][0] … */ }
function isClawEquip() { return !state.unarmed && (state.weapon === 'claw' || state.off === 'claw_off' || state.off === 'claw'); }
function poseAtTa(anim, ta) {
  if (anim.claw_keys && isClawEquip()) return evalKeysArr(anim.claw_keys, ta);
  return evalKeys(anim, ta);
}
// evalAnim(keys 분기): const pose = poseAtTa(anim, ta); applyEquipPose(anim, pose);
// swordFrame(anim, ta): return fk(poseAtTa(anim, ta));   ← 클로 VFX 샘플도 claw_keys 를 따라간다
```
⇒ `FLURRY`·`CROSS_DAGGER` 에 `claw_keys` (같은 타임키·같은 프리즈·같은 이징, 몸통/다리 키는 `keys` 와 동일, 팔·손목만 클로 전용)를 추가한다. 클로가 아니면 기존 `keys` 그대로(다른 무기·공격 모션 무변).

**(13) v6.4.4 — 클로 VFX: 3줄 할퀴기 자국** — `vfxState` 의 `out` 에 `scratches: []` 추가, `kind === 'slash'` 와 `kind === 'flurry'` 에서 클로 쪽 손(`clawF = weapon==='claw'`, `clawB = off==='claw_off'||off==='claw'`)이면 리본(`ribbonInto`) 대신 `clawScratchInto(out, anim, t0, t1, N, ta, life, side, ribbonW)` 로 3줄 자국을 만들고, 충격점(flash/sparks)도 검 길이(`SWORD_TIP.claw` 580)가 아니라 **클로 실제 길이 `CLAW_LEN = 186` + 전완 직결 축(`forearm.ang+180`)** 으로 계산한다(flurry: `grip + 0.80·tip`, slash: `0.86·tip`).
```js
const CLAW_LEN = 186;          // 손목 피벗 → 발톱 끝 (SLOT.claw H 290 × fy 0.6439)
const CLAW_SCRATCH_OFF = 17;   // 발톱 3개 좌우 간격(클로 로컬 x, rig px)
// clawScratchInto: 발톱 끝 궤적의 시·종점 A(t0)·B(t1)·중간 Mp (forearm_F/B.ang+180 축, 길이 CLAW_LEN)
//   u = normalize(B−A), 길이 Ls = clamp(0.72·|B−A|, 150, 250), E = B + 6u, S = E − Ls·u
//   곡률: 중점의 현 이탈 dev 로 볼록 방향 결정, control C = mid(S,E) + perp·(±Ls·0.14 + 0.30·dev)
//   3줄: 수직 오프셋 [−17, 0, +17], 길이비 [0.86, 1.0, 0.86] 의 2차 베지어(16분점)
//   reveal = (min(ta,t1)−t0)/(t1−t0) 진행 노출, fade = ribbonLife 후 감소
drawVfx: st.scratches 각 줄을 3패스 (외곽 글로우 3.4×·중간 1.6×·심 0.62×), 두께 ∝ sin(πu)^0.65 (양끝이 뾰족한 날카로운 자국)
```
⇒ 비클로 무기(단검·검·대검·창·지팡이·활)의 슬래시 궤적은 v6.4.5의 초승달 원호 `arcInto` 로 교체된다 — 아래 (14).

**(14) v6.4.5 — 비클로 블레이드 슬래시 VFX: 깨끗한 초승달 원호 `)`** — `arcInto()` 추가, `drawVfx` 에 `st.arcs` 렌더 블록 추가, 엔진 라벨 `version: '6.4.5-class4'`(뷰어 헤더 부제도 동일). `vfxState` 의 `out` 에 `arcs: []` 추가.
- **적용 범위**: `kind === 'slash'` 의 비클로 분기(`SLASH_1H`, `SLASH_2H`, `SWEEP_SPEAR`) 와 `kind === 'flurry'` 의 비클로 분기(`FLURRY`, `CROSS_DAGGER`) → `ribbonInto(...)` 대신 `arcInto(out, anim, t0, t1, ta, life, side, tipL, ribbonW)`. **클로(`clawF`/`clawB`)는 기존 `clawScratchInto` 3줄 할퀴기 자국 그대로**, **`kind === 'thrust'`(`THRUST_1H/2H/THRUST_SPEAR`)는 기존 `ribbonInto` 그대로**. `ribbonInto` 함수는 삭제하지 않는다.
- **왜 물결(`~~`)이 났나**: 기존 리본은 `swing0..swing1` 의 매 `t` 마다 실제 칼끝(`grip + rot(tipL, sword.ang)`)·그립을 월드 좌표로 표본해 폴리라인을 만들었다 → 팔꿈치 굽힘·`rootX/Y` 런지·몸통 기울기·손목 회전이 곡선에 그대로 반영돼 안/바깥 경계가 물결치고 꺾이고 부풀었다(SWEEP_SPEAR 의 `^` 첨점, FLURRY B 의 S자 꼬임, CROSS_DAGGER 의 물결).
- **`arcInto` 계산 (정확값)**:
  - 상수: `ARC_OFF_X = 15`(피벗 앞쪽 오프셋), `ARC_OFF_Y = 30`(양 어깨 중점 → 흉곽 중심), `ARC_MIN_STEPS = 32`, `ARC_PEAK_V = 0.80`.
  - **고정 피벗 C** = 충격 자세(`vf.flashT` 가 있으면 그 시각, 없으면 `swing1` — flurry 는 `swing1`)의 `Fi.shF`/`Fi.shB` 중점 + `(15, 30)` ⇒ `cx = (shF.x + shB.x)/2 + 15`, `cy = (shF.y + shB.y)/2 + 30`.
  - **스윕 창 표본**: `t0..t1` 을 `M = 32` 등분, 각 시각의 `swordFrame(anim, tv)` → `tip = grip + rot(tipL, sword.ang)` (side `'B'` 는 `gripB / swordB.ang`, `tipL` 은 `offTip`) → 피벗 기준 각도 `deg(atan2(tip.y - cy, tip.x - cx))` 를 언랩하고 `r = |tip - C|` 기록.
  - **단조 스윕**: `net = angs[M] - angs[0]`, `dir = sign(net)`. `i0` = 스윕 반대 방향의 첫 극점(`dir > 0` 이면 최소각, `dir < 0` 이면 최대각) ⇒ windup·되감기 구간을 제거한 **실제 휘두름 시작** `tStart = ts[i0]`, `a0 = angs[i0]`, `a1 = angs[M]`, `sweep = a1 - a0`. `|sweep| < 8°` 면 미표시. (검증 스윕 폭: `SLASH_1H` +134° · `SLASH_2H` +207~215° · `SWEEP_SPEAR` +177~187° · `FLURRY` F1 +134° / B +103° / F3 +78°(t≈0.466 되감기 극점부터) · `CROSS_DAGGER` F +40~45° / B +115~122°.)
  - **현재 `t` 진행도**: `ta ≥ t1` 이면 `u = 1`; `ta ≤ tStart` 면 미표시; 그 사이는 표본 시각 `ts[i]` 구간을 선형 보간한 언랩 각도로 `u = clamp((ang - a0)/sweep, 0.02, 1)` ⇒ `i0` 이후 각도가 시간에 대해 단조라 프리즈(`freeze`)·되감기까지 자동 반영되고 진행도에 물결이 없다. (>180° 스윕에서도 안전하도록 재래핑하지 않고 언랩 표본을 보간한다.)
  - **반지름**: `R = r[M]` (스윕 종점 = 충격 순간 칼끝 반지름) — 무기(검·대검·창·단검)와 무관하게 상수 반지름.
  - **초승달 두께 프로파일** `crescentProfile(v)` (`v`: 0=꼬리 → 1=앞날 끝): `v < 0.80` 이면 `sin(π/2 · v/0.80)^1.25` (0→1), `v ≥ 0.80` 이면 `cos(π/2 · (v-0.80)/0.20)^0.85` (1→0). 최대 두께 `T = min(120, max(24, 0.14·R)) · ribbonW` (world px) ⇒ 꼬리 0px, 앞날 80% 지점 최대, 끝점 0px 로 닫힌다.
  - **각도 분할**: `n = max(32, ceil(|sweep|/4.5))` (≥32, 4.5° 이하 간격) — 순수 원호 `ang = a0 + sweep·u·v` 위의 점만 찍으므로 꺾임·물결이 원리적으로 없다.
  - **그리기 (`drawVfx`)**: 호 위의 점 `(cx + cos(ang)·(R + w·go), cy + sin(ang)·(R - w·gi))` 를 화면 좌표(`C0X + S·x`)로 계산, 가산 합성 4겹(기존 리본과 같은 색·알파·강도):
    | 겹 | 안쪽 `R - w·gi` | 바깥 `R + w·go` | 색 | 알파 |
    |---|---|---|---|---|
    | 바깥 글로우 | `gi = 2.00` | `go = 0.55` | `[34,92,235]` | `0.13 · it` |
    | 청색 몸통 | `gi = 1.45` | `go = 0.28` | `[72,165,255]` | `0.22 · it` |
    | 코어 | `gi = 1.00` | `go = 0.02` | `mixc([120,210,255],[255,240,190], v³)` | `0.62 · it^1.25` |
    | 흰 심선 | `gi = 0.30` | `go = -0.04` | `[255,252,240]` | `0.72 · it^1.8` |
    (`w = crescentProfile(v)·T`, `it = (0.35 + 0.65·v)·fade`; `fade = age ≤ 0.02 ? 1 : max(0, 1 - (age-0.02)/(ribbonLife+0.06))`, `age = ta - swing1` — 기존과 동일한 잔상 수명.)
  - **유지 항목**: `sparksInto`(불꽃)·`flash`/`flashes`·`shake`·`impact` 계산과 `clawScratchInto`·`ribbonInto`(thrust) 는 손대지 않았다.

**(15) v6.4.6 — `FLURRY`·`CROSS_DAGGER` 풀스윙 개편(데이터만, 엔진 코드는 `version` 라벨 외 무변)** — `arcInto()`·`clawScratchInto()`·`fistAngles()`·`poseAtTa()` 등 로직은 v6.4.5 그대로. 바뀐 것은 ① `version: '6.4.6-class4'`(뷰어 헤더 부제 동일) ② `DATA.anims` 의 `FLURRY`·`CROSS_DAGGER` `keys`(단검) · `claw_keys`(클로) 값 전면 교체 ③ 두 애니에 **반동 키 0.215·0.395** 추가(단검·클로 동일 시각) ④ 두 애니 **`freeze: null`**(중복 홀드 키가 이미 히트 정지를 담으므로 이중 차감 제거 → `tl == ta`; §6.4 참조).
- 참고: v6.4.5 의 `freeze` 윈도우 `[[0.16,0.18],[0.34,0.36],[0.52,0.54]]`(CROSS `[[0.21,0.27]]`)는 키 배열의 중복 홀드 키와 같은 구간이라 `animTa()` 가 정지 시간을 두 번 빼먹어 **tl→ta 가 뒤로 되감김**(v6.4.5: tl 0.18→ta 0.16, tl 0.36→ta 0.30, tl 0.54→ta 0.48, tl 0.76→ta 0.70; 마지막 키 0.76 미도달). 두 애니만 `freeze: null` 로 두면 키의 중복 홀드(0.16→0.18 등)가 그대로 0.02s(FLURRY)·0.06s(CROSS) 히트 정지 역할을 하면서 타임라인이 정합한다. 다른 애니(단일 freeze + 비중복 키)는 무수정.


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
| `FLURRY` **(v6.4.6 — v6.4.4 값 전면 교체)** | 0.00 / 0.06 / 0.11 / 0.16·0.18 / **0.215** / 0.25 / 0.30 / 0.34·0.36 / **0.395** / 0.43 / 0.48 / 0.52·0.54 / 0.64 / 0.76 | **단검 풀스윙**(타이밍·이즈·중복 홀드 키 유지, 반동 키 0.215·0.395 추가, `freeze: null`). 몸통(전 키 공용, 단검·클로 동일): 아래 §6.4 표1. 1차 F 0.06 windup(aU 158/aF 122/aW −105, 반대 B 카운터 aU 62/aF 48/aW 238) → 0.11 mid(aU 222/aF 262/aW −40) → 0.16·0.18 impact(aU 276/aF 269/aW 95, 굴곡 7°, ext 1.00) → 0.215 반동(elbow-cock aU 95/aF 195/aW 240) → 0.25 B windup(154/118/−105) → 0.30 B mid(222/262/−40) → 0.34·0.36 B impact(276/269/95) → 0.395 F 반동(95/195/240) → 0.43 F windup(158/122/−105) → 0.48 mid(222/262/−40) → 0.52·0.54 impact(276/269/95) → 0.64 follow(aU 300/aF 305/aW 118) → 0.76 가드(aU 315/aF 290/aW 35 ≡ 0.00 가드 aU −45/aF −70/aW 35). ⇒ 임팩트 끝점 F 0.16 **(502,−271)** · B 0.34 **(441,−311)** · F 0.52 **(518,−260)** (v6.4.4: (428,−306)·(391,−313)·(476,−277)). 대기 팔은 항상 뒤·아래(aU 62/aF 48, 칼끝 뒤아래 238°)로 카운터밸런스. |
| `CROSS_DAGGER` **(v6.4.6 — v6.4.4 값 전면 교체)** | 0.00 / 0.06 / 0.11 / 0.16 / 0.21·0.27 / 0.37 / 0.53 / 0.68 / 0.82 | **단검 교차 풀스윙**(`freeze: null`, 키 타임 동일). 몸통 §6.4 표1. F(위→아래 대각): 0.00 가드(−45/−70/aW 35) → 0.06 open(aU 125/aF 92/aW −105) → 0.11 windup(158/122/−105) → 0.16 mid(222/262/−40) → 0.21·0.27 impact(aU 276/aF 270/aW 100, 굴곡 6°, ext 1.00) → 0.37 follow(296/305/124) → 0.53 recover(320/310/aW 90) → 0.68(318/292/45) → 0.82 가드(315/290/35≡0.00). B(아래→위 상승 대각): 0.00 카운터(62/48/aW 238) → 0.06 open(95/82/215) → 0.11 windup(115/95/aW 190) → 0.16 mid(aU −80/aF −50/aW 95) → 0.21·0.27 impact(aU −100/aF −112/aW 65, 굴곡 12°, ext 0.99) → 0.37 follow(−104/−118/46) → 0.53 recover(aU 10/aF −10/aW 320) → 0.68(48/30/228) → 0.82 카운터(62/48/238). ⇒ 충격 끝점 F **(501,−247)** · B **(400,−482)** (v6.4.4: (457,−243)·(353,−374)); 가슴 앞 X자. |
| `SWEEP_SPEAR` **(v6.4.4)** | 전체 (0.13/0.20/0.245/0.28/0.34/0.45/0.62/0.74) | **`SLASH_2H` 급 대형 휘두름**. 몸통: `pelvis/torso/head` `−12/−6/+8`(0.13 windup) → `6/28/−13`(0.28) → `7/32/−15`(0.45), `rootX −20→34→38`. F손 칼각 `aW −70°(뒤 위로 크게 감기) → −12° → 65° → 115°(0.28·0.34 impact) → 122°(0.45) → 92° → 76° → 68°`, grip(어깨 기준 dxy) `(−15,−45)→(15,−35)→(55,−25)→(35,50)→(38,55)→(45,8)→(48,−5)`. `wpn_slide −40/−60/−50/−36/−30/−44`, `bik_y` 는 B손이 **실제로 자루에 닿도록**(IK 도달거리 ≤124) 자동 산출 `66/106/170/166/162/164/162`. ⇒ tip 궤적 windup `(−487,−540)` → 0.20 `(−32,−840)` → 0.245 `(605,−534)` → impact `(605,−39)` (궤적 폭 ≈ 190°). |

### 6.3 v6.4.4 `claw_keys` 데이터 (초안 — **v6.4.6 에서 §6.4 로 교체**)
- 형식: `[t, ease, pose]` — `keys` 와 **같은 타임키·같은 이즈·같은 프리즈**(`freeze` 는 anim 에 그대로). 몸통/다리 키는 `keys` 와 동일(단 `CROSS_DAGGER` 는 아래 몸통값으로 약간 더 비틂), `armF_upper/armF_fore/armB_upper/armB_fore` 만 교체, **`wristF = 0` · `wristB = 0`**(클로는 전완 직결——손목 펄럭임 없음).
- 표기: 세계 각도 `aUF/aFF`(F) · `aUB/aFB`(B) — `armF_upper = angT − aUF`, `armF_fore = aUF − aFF`(B 동), `angT = pelvis + torso`. 클로 각도 = `aFF + 180` (90°=앞 수평, 0°=위).
- **FLURRY `claw_keys`** — 가드: F `(35,−88)` claw 92° · B `(45,−75)` claw 105° (둘 다 손톱 앞 가슴 높이).

| t | F (aUF,aFF) | B (aUB,aFB) | 결과(발톱 끝) |
|---|---|---|---|
| 0.00 · 0.76 | (35,−88) 가드 | (45,−75) 가드 | F (284,−279) · B (170,−231) |
| 0.06 | **(165,130)** windup — 팔 뒤위로 크게 열기 claw 310° | 가드 | F (−210,−565) |
| 0.11 | **(−155,−120)** mid — 머리 위 앞 claw 60° | 가드 | F (313,−514) |
| 0.16 · 0.18 | **(−65,−84)** impact — 팔 쭉 뻗어 앞 가슴 claw 96° | 가드 | F tip (411,−267) · grip (225,−286) |
| 0.25 | 가드 | **(170,135)** windup claw 315° | B (−259,−577) |
| 0.30 | 가드 | **(−155,−120)** mid claw 60° | B (253,−526) |
| 0.34 · 0.36 | 가드 | **(−65,−84)** impact claw 96° | B tip (352,−292) |
| 0.43 | (165,130) windup | 가드 | F (−165,−555) |
| 0.48 | (−155,−120) mid | 가드 | F (352,−497) |
| 0.52 · 0.54 | (−65,−84) impact | 가드 | F tip (459,−236) |
| 0.64 | **(−15,−78)** 회복 claw 102° | 가드 | F (356,−212) |

- **CROSS_DAGGER `claw_keys`** — 몸통 오버라이드(`rootX, pelvis, torso, head`): 0.06 `(−14,−6,−7,6)` · 0.11 `(−20,−10,−6,8)` · 0.16 `(8,2,8,−2)` · 0.21·0.27 `(24,6,22,−9)` · 0.37 `(28,7,26,−10)` · 0.53 `(12,2,12,−4)` · 0.68 `(4,0.5,7,−2.5)` · 0.82 `(0,0,6,−2)`.

| t | F (aUF,aFF) | B (aUB,aFB) | 결과 |
|---|---|---|---|
| 0.00 · 0.82 | (35,−88) 가드 claw 92° | (45,−75) 가드 claw 105° | F (284,−278) · B (170,−230) |
| 0.06 | **(115,85)** claw 265° | **(125,95)** claw 275° | 양팔 크게 열기 시작 (F −329,−337 · B −418,−365) |
| 0.11 | **(165,130)** windup claw 310° | **(170,135)** windup claw 315° | F (−244,−561) · B (−317,−547) |
| 0.16 | **(−155,−120)** mid claw 60° | **(−155,−120)** mid claw 60° | F (321,−508) · B (224,−520) |
| 0.21 · 0.27 | **(−65,−78)** impact claw 102° | **(−75,−95)** impact claw 85° | F tip (436,−222) · B tip (355,−351) — 가슴 앞 X 교차 |
| 0.37 | (−72,−70) follow claw 110° | (−70,−88) claw 92° | F (442,−182) · B (372,−310) |
| 0.53 | (−20,−80) 회복 claw 100° | (−10,−85) claw 95° | F (363,−223) · B (260,−262) |
| 0.68 | (20,−85) claw 95° | (30,−80) claw 100° | F (304,−258) · B (194,−247) |

- VFX 윈도우는 기존 그대로(`FLURRY swings [[0.055,0.16,'F'],[0.25,0.34,'B'],[0.425,0.52,'F']]`, `CROSS_DAGGER swings [[0.165,0.21,'F'],[0.15,0.21,'B']]`) — 클로는 이 윈도의 발톱 끝 궤적으로 3줄 자국을 만든다.

### 6.4 v6.4.6-class4 `FLURRY`·`CROSS_DAGGER` 최종 키프레임 (단검 `keys` · 클로 `claw_keys` — v1.0.20 통합 시 이 값으로 교체)

- 표기: 세계각 `aU`(상완)·`aF`(전완) — `0°`=아래, `−90°`=앞(수평), `90°`=뒤, `180°`=위. 저장값 `armX_upper = angT − aU`, `armX_fore = aU − aF` (`angT = pelvis + torso`).
- 단검 `wristX = W` (저장값 그대로), 칼끝 방향 `aW = aF + 180 − W` — `0°`=위, `90°`=앞, `180°`=아래, `270°`=뒤. 표의 `(aU,aF,aW)` 는 `0..360` 정규화 표시(`aW 255`≡`−105`, `320`≡`−40`).
- 클로는 `wristF = wristB = 0`, 클로 축 = `aF + 180`(전완 직결). **몸통·이즈·타임키·반동 키(0.215·0.395)는 `keys`·`claw_keys` 완전 동일**.
- **`freeze: null`** (두 애니) — 중복 홀드 키(0.16·0.18 / 0.34·0.36 / 0.52·0.54, 0.21·0.27)가 히트 정지를 담당. `vfx` 블록(`swings`, `impactTA`, `impacts`, `ribbonLife`, `ribbonW`, `seed` …)은 v6.4.5 와 **동일**(수정 없음).
- 동작 요약: windup = rootX −16~−20 · angT −14~−16 · rootY −200(스프링 크라우치, 낙차 8~8.6px) · 공격 팔 어깨/머리 뒤로 젖힘(굴곡 36°, ext 0.95) · 반대 팔 뒤·아래 카운터(aU 62/aF 48). impact = rootX +30/+34/+36 · torso 22/25/26 · 스탠스 폭 166px · 팔 완전 신장(굴곡 6~14°, ext 0.99~1.00) · 칼끝 앞 수평(단검 aW 95~100) · 클로 89~98. 반동(0.215/0.395) = aU 95/aF 195(aW 240) elbow-cock → 뒤·아래 트레일로 착지(칼끝이 천장·바닥을 찌르지 않음).
- **전후 수치(같은 조건 v6.4.5 → v6.4.6)**:

| 항목 | FLURRY 단검 | FLURRY 클로 | CROSS_DAGGER 단검 | CROSS_DAGGER 클로 |
|---|---|---|---|---|
| rootX 범위 | −8~30 → **−20~36** | −8~30 → **−20~36** | −16~26 → **−20~36** | −20~28 → **−20~36** |
| angT(pelvis+torso) 범위 | −7~34 → **−16~34** | −7~34 → **−16~34** | −19~30 → **−16~35** | −16~33 → **−16~35** |
| rootY 낙차(크라우치) | 4.8px → **8.6px** | 4.8px → **8.6px** | 5.8px → **9.4px** | 5.8px → **9.4px** |
| 스탠스 폭(fF_cx−fB_cx) 최대 | 122 → **166px** | 122 → **166px** | 126 → **166px** | 126 → **166px** |
| 타격 팔 팔꿈치 굴곡(impact) | 90.3°/71.8°/90.6° → **7°/7°/6°** | 19°/19°/19° → **7°/7°/6°** | 70.4°(F)/83.9°(B) → **6°/12°** | 13°(F)/20°(B) → **6°/12°** |
| 타격 팔 신장 ext(impact) | 0.72/0.82/0.71 → **1.00/1.00/1.00** | 0.99 → **1.00** | 0.82/0.75 → **1.00/0.99** | 0.99 → **1.00/0.99** |
| 애니 중 최소 ext(접힘 없음) | 0.17 → **0.66**(반동 키) | 0.50 → **0.66** | 0.34 → **0.94** | 0.50 → **0.95** |
| windup 공격 팔 ext (v6.4.5 첫 키) | 0.22(어깨 30px) → **0.95**(132px) | 0.96 → **0.95** | 0.58(F)·0.41(B) → **0.95·0.99** | 0.96 → **0.95·0.95** |
| 최대 전방 칼끝 x | 476 → **518** | 458 → **469** | 457 → **502** | 441 → **452** |
| 임팩트 끝점(80%) | F(428,−306)·B(391,−313)·F(476,−277) → **F(502,−271)·B(441,−311)·F(518,−260)** | F(410,−267)·B(351,−292)·F(458,−236) → **F(453,−295)·B(380,−336)·F(469,−284)** | F(457,−243)·B(353,−374) → **F(501,−247)·B(400,−482)** | F(435,−222)·B(354,−351) → **F(452,−255)·B(348,−447)** |
| 좌우 궤적 폭(양팔 칼끝 min→max) | 727 → **1005** | 825 → **901** | 843 → **889** | 862 → **877** |
| `arcInto` 스윕(°)/R | 137/142.8/138.3 (R 363/294/358) → **172.3/172.2/172.7 (R 398/324/395)** | (scratch) L 687/673/699 → **754/768/780** (Ls 250) | F 40.6/B 113.7 (R 373/277) → **F 98.4 / B 109.7 (R 396/353)** | (scratch) L F 277.7·B 394.8 → **F 315.9·B 571.5** (Ls 200→228 / 250) |

- 궤적·VFX 안전 검증(전체 프레임 1200 샘플): 칼끝 bbox — FLURRY 단검 x[−486,518] y[−627,−84] · 클로 x[−432,469] y[−653,−22] · CROSS_DAGGER 단검 x[−387,502] y[−593,−5] · 클로 x[−424,452] y[−650,−13] (지면 y≥0 침범 0; 뷰어 390×844 1.0× 가시영역 x[−521,521]·y[−663,∞] 안, 3차 FLURRY 임팩트만 x 518 로 우측 끝 1~2px 접근). 다리 IK 도달거리 최대 121.0/122.8 (FLURRY)·121.6/122.8 (CROSS_DAGGER) — 위반 0.

---

**FLURRY 몸통·이즈 (`keys`·`claw_keys` 공용)** — dur 0.76, `freeze: null`

| t | ease | rootX | rootY | pelvis | torso | head | fF_cx | fB_cx |
|---|---|---|---|---|---|---|---|---|
| 0.000 | lin | 0 | -208.2 | 0 | 6 | -2 | 94 | -50 |
| 0.060 | out3 | -16 | -200.4 | -6 | -8 | 8 | 94 | -50 |
| 0.110 | in | 6 | -204.0 | 2 | 10 | -4 | 100 | -54 |
| 0.160 | lin | 30 | -202.0 | 7 | 22 | -11 | 106 | -60 |
| 0.180 | lin | 30 | -202.0 | 7 | 22 | -11 | 106 | -60 |
| 0.215 | out3 | -12 | -200.4 | -4 | -5 | 6 | 99 | -53 |
| 0.250 | out3 | -18 | -200.2 | -6 | -9 | 9 | 98 | -52 |
| 0.300 | in | 8 | -204.5 | 2 | 11 | -4 | 102 | -54 |
| 0.340 | lin | 34 | -201.5 | 8 | 25 | -12 | 109 | -57 |
| 0.360 | lin | 34 | -201.5 | 8 | 25 | -12 | 109 | -57 |
| 0.395 | out3 | -13 | -199.8 | -5 | -5 | 6 | 101 | -53 |
| 0.430 | out3 | -20 | -199.6 | -7 | -9 | 9 | 100 | -52 |
| 0.480 | in | 10 | -204.0 | 3 | 12 | -5 | 104 | -56 |
| 0.520 | lin | 36 | -201.0 | 8 | 26 | -12 | 110 | -52 |
| 0.540 | lin | 36 | -201.0 | 8 | 26 | -12 | 110 | -52 |
| 0.640 | smooth | 16 | -205.0 | 3 | 13 | -5 | 102 | -54 |
| 0.760 | smooth | 0 | -208.2 | 0 | 6 | -2 | 94 | -50 |

**FLURRY 단검 `keys` — 팔 (저장 상대값 `armX_upper / armX_fore / wristX` · 세계각 aU/aF/aW)**

| t | F: up / fore / wrist (aU,aF,aW) | B: up / fore / wrist (aU,aF,aW) |
|---|---|---|
| 0.000 | 51.0 / 25.0 / 75.0 (315,290,35) | -56.0 / 14.0 / 350.0 (62,48,238) |
| 0.060 | -172.0 / 36.0 / 407.0 (158,122,255) | -76.0 / 14.0 / 350.0 (62,48,238) |
| 0.110 | -210.0 / -40.0 / 482.0 (222,262,320) | -50.0 / 14.0 / 350.0 (62,48,238) |
| 0.160 | -247.0 / 7.0 / 354.0 (276,269,95) | -33.0 / 14.0 / 350.0 (62,48,238) |
| 0.180 | -247.0 / 7.0 / 354.0 (276,269,95) | -33.0 / 14.0 / 350.0 (62,48,238) |
| 0.215 | -104.5 / -100.0 / 135.0 (95,195,240) | -152.0 / 33.2 / 399.9 (142,109,249) |
| 0.250 | -77.0 / 14.0 / 350.0 (62,48,238) | -169.0 / 36.0 / 407.0 (154,118,251) |
| 0.300 | -49.0 / 14.0 / 350.0 (62,48,238) | -209.0 / -40.0 / 482.0 (222,262,320) |
| 0.340 | -29.0 / 14.0 / 350.0 (62,48,238) | -243.0 / 7.0 / 354.0 (276,269,95) |
| 0.360 | -29.0 / 14.0 / 350.0 (62,48,238) | -243.0 / 7.0 / 354.0 (276,269,95) |
| 0.395 | -155.9 / 33.2 / 399.9 (146,113,253) | -104.9 / -100.0 / 135.0 (95,195,240) |
| 0.430 | -174.0 / 36.0 / 407.0 (158,122,255) | -78.0 / 14.0 / 350.0 (62,48,238) |
| 0.480 | -207.0 / -40.0 / 482.0 (222,262,320) | -47.0 / 14.0 / 350.0 (62,48,238) |
| 0.520 | -242.0 / 7.0 / 354.0 (276,269,95) | -28.0 / 14.0 / 350.0 (62,48,238) |
| 0.540 | -242.0 / 7.0 / 354.0 (276,269,95) | -28.0 / 14.0 / 350.0 (62,48,238) |
| 0.640 | -284.0 / -5.0 / 367.0 (300,305,118) | -46.0 / 14.0 / 350.0 (62,48,238) |
| 0.760 | -309.0 / 25.0 / 435.0 (315,290,35) | -56.0 / 14.0 / 350.0 (62,48,238) |

**FLURRY 클로 `claw_keys` — 팔 (`armX_upper / armX_fore`, wrist 0 · claw = aF+180)**

| t | F: up / fore (aU,aF → claw) | B: up / fore (aU,aF → claw) |
|---|---|---|
| 0.000 | 51.0 / 25.0 (315,290 → 110) | -56.0 / 14.0 (62,48 → 228) |
| 0.060 | -172.0 / 36.0 (158,122 → 302) | -76.0 / 14.0 (62,48 → 228) |
| 0.110 | -210.0 / -40.0 (222,262 → 82) | -50.0 / 14.0 (62,48 → 228) |
| 0.160 | -247.0 / 7.0 (276,269 → 89) | -33.0 / 14.0 (62,48 → 228) |
| 0.180 | -247.0 / 7.0 (276,269 → 89) | -33.0 / 14.0 (62,48 → 228) |
| 0.215 | -104.5 / -100.0 (95,195 → 15) | -152.0 / 33.2 (142,109 → 289) |
| 0.250 | -77.0 / 14.0 (62,48 → 228) | -169.0 / 36.0 (154,118 → 298) |
| 0.300 | -49.0 / 14.0 (62,48 → 228) | -209.0 / -40.0 (222,262 → 82) |
| 0.340 | -29.0 / 14.0 (62,48 → 228) | -243.0 / 7.0 (276,269 → 89) |
| 0.360 | -29.0 / 14.0 (62,48 → 228) | -243.0 / 7.0 (276,269 → 89) |
| 0.395 | -155.9 / 33.2 (146,113 → 293) | -104.9 / -100.0 (95,195 → 15) |
| 0.430 | -174.0 / 36.0 (158,122 → 302) | -78.0 / 14.0 (62,48 → 228) |
| 0.480 | -207.0 / -40.0 (222,262 → 82) | -47.0 / 14.0 (62,48 → 228) |
| 0.520 | -242.0 / 7.0 (276,269 → 89) | -28.0 / 14.0 (62,48 → 228) |
| 0.540 | -242.0 / 7.0 (276,269 → 89) | -28.0 / 14.0 (62,48 → 228) |
| 0.640 | -284.0 / -5.0 (300,305 → 125) | -46.0 / 14.0 (62,48 → 228) |
| 0.760 | -309.0 / 25.0 (315,290 → 110) | -56.0 / 14.0 (62,48 → 228) |

**CROSS_DAGGER 몸통·이즈 (`keys`·`claw_keys` 공용)** — dur 0.82, `freeze: null`

| t | ease | rootX | rootY | pelvis | torso | head | fF_cx | fB_cx |
|---|---|---|---|---|---|---|---|---|
| 0.000 | lin | 0 | -206.9 | 0 | 6 | -2 | 94 | -50 |
| 0.060 | out3 | -14 | -200.0 | -6 | -7 | 7 | 94 | -50 |
| 0.110 | out3 | -20 | -198.6 | -8 | -8 | 9 | 96 | -52 |
| 0.160 | in | 8 | -204.0 | 2 | 9 | -4 | 102 | -55 |
| 0.210 | lin | 30 | -201.5 | 8 | 22 | -11 | 108 | -58 |
| 0.270 | lin | 30 | -201.5 | 8 | 22 | -11 | 108 | -58 |
| 0.370 | out3 | 36 | -202.0 | 9 | 26 | -13 | 112 | -54 |
| 0.530 | smooth | 14 | -204.5 | 3 | 12 | -5 | 106 | -55 |
| 0.680 | smooth | 4 | -208.0 | 1 | 7 | -2 | 98 | -51 |
| 0.820 | smooth | 0 | -206.9 | 0 | 6 | -2 | 94 | -50 |

**CROSS_DAGGER 단검 `keys` — 팔 (저장 상대값 `armX_upper / armX_fore / wristX` · 세계각 aU/aF/aW)**

| t | F: up / fore / wrist (aU,aF,aW) | B: up / fore / wrist (aU,aF,aW) |
|---|---|---|
| 0.000 | 51.0 / 25.0 / 75.0 (315,290,35) | -56.0 / 14.0 / 350.0 (62,48,238) |
| 0.060 | -138.0 / 33.0 / 377.0 (125,92,255) | -108.0 / 13.0 / 407.0 (95,82,215) |
| 0.110 | -174.0 / 36.0 / 407.0 (158,122,255) | -131.0 / 20.0 / 445.0 (115,95,190) |
| 0.160 | -211.0 / -40.0 / 482.0 (222,262,320) | 91.0 / -30.0 / 410.0 (280,310,80) |
| 0.210 | -246.0 / 6.0 / 350.0 (276,270,100) | 130.0 / 12.0 / 363.0 (260,248,65) |
| 0.270 | -246.0 / 6.0 / 350.0 (276,270,100) | 130.0 / 12.0 / 363.0 (260,248,65) |
| 0.370 | -261.0 / -9.0 / 361.0 (296,305,124) | 139.0 / 14.0 / 376.0 (256,242,46) |
| 0.530 | -305.0 / 10.0 / 400.0 (320,310,90) | 5.0 / 20.0 / 210.0 (10,350,320) |
| 0.680 | -310.0 / 26.0 / 427.0 (318,292,45) | -40.0 / 18.0 / 342.0 (48,30,228) |
| 0.820 | -309.0 / 25.0 / 435.0 (315,290,35) | -56.0 / 14.0 / 350.0 (62,48,238) |

**CROSS_DAGGER 클로 `claw_keys` — 팔 (`armX_upper / armX_fore`, wrist 0 · claw = aF+180)**

| t | F: up / fore (aU,aF → claw) | B: up / fore (aU,aF → claw) |
|---|---|---|
| 0.000 | 51.0 / 25.0 (315,290 → 110) | -56.0 / 14.0 (62,48 → 228) |
| 0.060 | -138.0 / 33.0 (125,92 → 272) | -97.0 / 24.0 (84,60 → 240) |
| 0.110 | -174.0 / 36.0 (158,122 → 302) | -126.0 / 38.0 (110,72 → 252) |
| 0.160 | -211.0 / 0.0 (222,222 → 42) | 43.0 / 26.0 (328,302 → 122) |
| 0.210 | -242.0 / -6.0 (272,278 → 98) | 130.0 / 12.0 (260,248 → 68) |
| 0.270 | -242.0 / -6.0 (272,278 → 98) | 130.0 / 12.0 (260,248 → 68) |
| 0.370 | -261.0 / -9.0 (296,305 → 125) | 139.0 / 14.0 (256,242 → 62) |
| 0.530 | -305.0 / 10.0 (320,310 → 130) | 5.0 / 20.0 (10,350 → 170) |
| 0.680 | -310.0 / 26.0 (318,292 → 112) | -40.0 / 18.0 (48,30 → 210) |
| 0.820 | -309.0 / 25.0 (315,290 → 110) | -56.0 / 14.0 (62,48 → 228) |

### 6.5 v6.4.7-class4 `dagger_o` 역수 그립 · `FLURRY` 위/아래 교대 · `CROSS_DAGGER` X자 교차

> ⚠️ **v6.4.8에서 `SLOT.dagger_o.rot` 은 `0` 으로 원복**되고 `FLURRY`·`CROSS_DAGGER` B `wristB` 가 +180 재정렬되었다(§6.6). 이 절의 `rot: 180` 과 `wristB` 표는 **v6.4.8로 대체** — 최종값은 §6.6. (B `armB_upper/armB_fore`·F 키·`claw_keys`·VFX·`arcInto` 수치는 그대로 유효)

**(1) `SLOT.dagger_o` — 코드 한 줄 (§6.1 (1) SLOT)**
```js
// v6.4.7: 보조단검(dagger_o)은 역수 그립 — 주먹(hand)은 정방향 그대로 두고 칼날 그림만 피벗 기준 180° 회전한다.
//   blade 가 주먹 아래(새끼 쪽)로 뻗고 자루 끝(포멜)이 엄지 쪽으로 나온다. 피벗(fx,fy)=그립이 주먹 안에 그대로 고정된다.
dagger_o:      { eq: 'dagger_o',      H: 303, fx: 0.49800, fy: 0.83248, rot: 180, gi: 'weapon' },
```
- `drawSlot` 은 이미 `ang + ov.rot` 로 그리므로 **드로잉 코드 추가 0**. `fistAngles()`·`swordFrame`·`OFF_HAND_OFFSET(0)` **무수정**.

**(2) `vfxState()` — `offTip` 반전 (§6.1 (13) vfxState 앞부분)**
```js
const tipL = SWORD_TIP[weapon] || SWORD_TIP.sword_c;
// v6.4.7: 보조무기의 SLOT 회전(역수 그립 dagger_o.rot=180)을 VFX 칼끝에도 적용 — 그려진 칼끝·충격점 정합
const offRot = (off && SLOT[off] && SLOT[off].rot) ? SLOT[off].rot : 0;
const offTip = off ? rot(SWORD_TIP[off] || tipL, offRot) : tipL;
```

**(3) `poseInfo()` — `ang.off` (§6.1 마지막 부분)**
```js
off: r1(wrap360((eq.off === 'claw_off' || eq.off === 'claw') ? F.forearm_B.ang + 180 : F.swordB.ang + ((SLOT[eq.off] && SLOT[eq.off].rot) || 0))),
```

**(4) `DATA.anims` 변경 키 (저장값 그대로 · 이 외 키는 v6.4.6 과 동일)**

`FLURRY` · `keys`(단검) — **B 만 변경** (F 1·3타 및 F 반동 키 그대로)
| t | B `armB_upper` | `armB_fore` | `wristB` | (세계각 aU, aF · 역수 칼날 D_B=aF−wristB) |
|---|---|---|---|---|
| 0.215 | −89.5 | 28.0 | 285.0 | (80, 52 · 127° 앞아래) |
| 0.250 | −120.0 | 30.0 | 270.0 | (105, 75 · 165° 아래) |
| 0.300 | 68.0 | 30.0 | 180.0 | (−55, −85 · 95° 앞) |
| 0.340 | 138.0 | 0.0 | 210.0 | (−105, −105 · 45° 앞위 · 완전 신장 1.00) |
| 0.360 | 138.0 | 0.0 | 210.0 | (〃 홀드) |
| 0.395 | 20.1 | 40.0 | 270.0 | (−30, −70 · 20° 위) |

`FLURRY` · `claw_keys`(클로) — **B 만 변경** (wrist 0)
| t | 0.215 | 0.250 | 0.300 | 0.340 | 0.360 | 0.395 |
|---|---|---|---|---|---|---|
| B `armB_upper` / `armB_fore` | −89.5 / 28.0 | **−100.0 / 40.0** | 68.0 / 30.0 | 138.0 / 0.0 | 138.0 / 0.0 | 20.1 / 40.0 |
| (aU, aF) | (80, 52) | (85, 45) | (−55, −85) | (−105, −105) | (−105, −105) | (−30, −70) |

`CROSS_DAGGER` · `keys`(단검)
| t | F `armF_upper` / `armF_fore` / `wristF` | B `armB_upper` / `armB_fore` / `wristB` |
|---|---|---|
| 0.060 | (그대로) | −93.0 / 20.0 / 280.0 |
| 0.110 | (그대로) | −111.0 / 30.0 / 265.0 |
| 0.160 | (그대로) | 26.0 / 25.0 / 210.0 |
| 0.210 | **−175.0 / 0.0 / 245.0** | **85.0 / 0.0 / 250.0** |
| 0.270 | **−175.0 / 0.0 / 245.0** | **85.0 / 0.0 / 250.0** |
| 0.370 | (그대로) | 150.0 / 10.0 / 200.0 |
| 0.530 | (그대로) | −5.0 / 30.0 / 210.0 |
- 0.210·0.270: F aU=aF=205(≡−155°, ext 1.00) 칼날 D_F=`aW`=140°(아래앞 ╲); B aU=aF=−55°(ext 1.00) 역수 D_B=aF−wristB=55°(위앞 ╱). 두 칼날 교차점 **(260.1, −333.3)**(가슴 앞).
- 다른 CROSS 키(0.00·0.06·0.11·0.16·0.37·0.53·0.68·0.82)의 F 및 몸통·스탠스·타이밍·`freeze: null` 은 v6.4.6 그대로.

`CROSS_DAGGER` · `claw_keys`(클로, wrist 0)
| t | F `armF_upper / armF_fore` | B `armB_upper / armB_fore` |
|---|---|---|
| 0.110 | (그대로) | **−111.0 / 30.0** |
| 0.160 | (그대로) | **26.0 / 25.0** |
| 0.210 | **−275.0 / 0.0** (aU=aF=305≡−55) | **125.0 / 0.0** (aU=aF=−95) |
| 0.270 | **−275.0 / 0.0** | **125.0 / 0.0** |
| 0.370 | (그대로) | **145.0 / 10.0** |
| 0.530 | (그대로) | **−5.0 / 30.0** |

### 6.6 v6.4.8-class4 `dagger_o` `rot: 0` 원복(주먹 정방향 · 칼날 아래) · `FLURRY`/`CROSS_DAGGER` B `wristB` +180 (v1.0.20 통합 시 이 값으로 교체)

**(1) `SLOT.dagger_o` — `rot` 180 → 0 원복 (코드 한 줄, §6.1 (1) SLOT)**
```js
// v6.4.8: 보조단검(dagger_o)은 rot:0 — 주먹(hand)은 정방향 그대로, 칼날은 주먹 아래(새끼 쪽)로, 포멜은 엄지 쪽.
//   (v6.4.7 rot:180 은 칼날을 위로 뒤집어 역수 그립이 반대로 보였다 → 원복. 주먹을 뒤집지 않는다.)
dagger_o:      { eq: 'dagger_o',      H: 303, fx: 0.49800, fy: 0.83248, rot: 0, gi: 'weapon' },
```
- v6.4.7의 `rot: 180` 은 **v6.4.6에서 이미 주먹 아래(새끼 쪽)로 뻗던 칼날을 위로 뒤집은 것**이었다 → `IDLE`·`WALK_1H`·`SLASH_1H` 에서 칼날이 위로 선 채 "손만 그대로, 칼날은 위"로 보였다. `rot: 0`(v6.4.6과 동일)으로 되돌리면 **주먹(`handB`)은 v6.4.6과 같은 정방향 그대로**(손가락·엄지 방향 = `F.swordB.ang`, `OFF_HAND_OFFSET 0°`), **칼날은 그립 아래(새끼 쪽)·포멜은 엄지 쪽**을 향한다. 피벗(fx 0.498, fy 0.83248)=그립이라 주먹 안 고정은 그대로(이탈 0px).
- `fistAngles()`·`drawPartRaw`·`swordFrame`·다른 9종 무기 **무수정**. `poseInfo().ang.off`·`vfxState()` 의 `offTip` 은 `SLOT[off].rot` 을 읽는 코드(v6.4.7)를 그대로 두었고 `rot: 0` 이라 자동으로 0°가 적용된다 ⇒ VFX 칼끝·충격점·판독기가 **그려진 칼날 축과 일치**(`ang.handB − ang.off = 0.000°`).
- 픽셀 해시(v6.4.6 → v6.4.8, 17모션×10로드아웃×5시점): 변경 **20쌍** = `FLURRY`·`CROSS_DAGGER` × 10로드아웃뿐. **나머지 15모션×10로드아웃 = 150쌍 해시 동일**(`dagger_dual` 의 `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H`·THRUST·CAST·HIT·DIE 등 v6.4.6 승인 화면 그대로).

**(2) `FLURRY`·`CROSS_DAGGER` `keys`(단검) — B `wristB` +180 (v6.4.7에서 바꾼 B 키에만)**
- v6.4.7은 `rot: 180` 을 전제로 "그려진 칼날 각도 = aF − wristB" 가 되도록 B `wristB` 를 정했다. `rot: 0` 에서는 그려진 칼날 = aF − wristB + 180 이 되어 **칼날이 180° 반대로 선다**(FLURRY 2타·CROSS B 가 위→아래/뒤로 뒤집힘). 그래서 **팔 각도(`armB_upper`/`armB_fore`)·타이밍·`claw_keys` 는 v6.4.7 그대로** 두고, **v6.4.7에서 바꾼 B 키의 `wristB` 만 +180**(+360의 배수라 보간 연속성 유지) → 그려진 칼날이 v6.4.7이 의도한 방향으로 돌아오고, 손은 칼날과 함께 180° 돌아 **v6.4.6의 정방향 손**이 된다.

`FLURRY` · `keys`(단검) — **B `wristB` 만 변경** (나머지 B 값·F 키 전부 v6.4.7 그대로)
| t | 0.180 (가드) | 0.215 | 0.250 | 0.300 | 0.340 | 0.360 | 0.395 | 0.430 (가드) |
|---|---|---|---|---|---|---|---|---|
| v6.4.7 `wristB` | 350 | 285 | 270 | 180 | 210 | 210 | 270 | 350 |
| **v6.4.8 `wristB`** | 350 | **465** | **450** | **360** | **390** | **390** | **450** | 350 |
| (aU, aF) | (62, 48) | (80, 52) | (105, 75) | (−55, −85) | (−105, −105) | (〃) | (−30, −70) | (62, 48) |
| 그려진 칼날 `aW%360` | 238 | **127°** | **165°** | **95°** | **45°** | 45° | **20°** | 238 (가드) |

`CROSS_DAGGER` · `keys`(단검) — **B `wristB` 만 변경** (나머지 B 값·F 키 전부 v6.4.7 그대로)
| t | 0.000 (가드) | 0.060 | 0.110 | 0.160 | 0.210 | 0.270 | 0.370 | 0.530 | 0.680 | 0.820 (가드) |
|---|---|---|---|---|---|---|---|---|---|---|
| v6.4.7 `wristB` | 350 | 280 | 265 | 210 | 250 | 250 | 200 | 210 | 342 | 350 |
| **v6.4.8 `wristB`** | 350 | **460** | **445** | **390** | **430** | **430** | **380** | **390** | 342 | 350 |
| 그려진 칼날 `aW%360` | 238 | **140°** | **160°** | **110°** | **55°** | 55° | **35°** | **140°** | 228 | 238 |

- `claw_keys`(클로)는 클로가 전완 고정(`forearm.ang + 180`)이라 `SLOT.dagger_o.rot` 과 무관 — **v6.4.7 값 그대로**(클로 2타 상승 자국 L 791.4·CROSS 클로 교차 (358,−345) 유지).
- 결과 궤적·교차는 v6.4.7 문서 수치와 동일: `FLURRY` B `arcInto` **−190.2°**(143.3→−47.0, R 362.0, T 43.1, mono, backtrack 0, 꼬리 (−182,−58) → 끝 (365,−547)) / F 1타 +172.3°·3타 +172.7° 그대로. `CROSS_DAGGER` F **+103.4°**(−91.0→+12.4, R 242.5) · B **−113.3°**(88.4→−24.9, R 280.0, T 37.2, 꼬리 (113,−47) → 끝 (361,−404)) — impact 0.21/0.27 두 칼날 교차점 **(260.1, −333.3)**(가슴 앞, F 칼날 45% / B 칼날 51% 지점), 충격 플래시 F (313,−270)·B (320,−375).
- 전환 구간(보간) 확인: `FLURRY` 0.180→0.215 가드 238°→127°, 0.395→0.430 20°→238°(armA 복귀와 함께 단검이 위→앞→아래로 자연스럽게 내려와 가드); `CROSS_DAGGER` 238→140→110→88→55→35→87→140→228→238 연속·단조(밀집 시퀀스 확인). 구간별 `poseInfo.ang.off` == `ang.handB` (0° 고정).

### 6.7 v6.4.9-class4 `FLURRY` 2타(B) 올려베기 — 칼날 그림만 180° 하향(주먹·팔·궤적 불변) (v1.0.20 통합 시 이 값으로 교체)

**(1) `drawCharacter` 보조무기 드로우 — `BLADE-ONLY` 180° 플래그 (엔진 코드)**
```js
// v6.4.9: FLURRY 2타(B) 올려베기 — 팔·주먹(handB)·스윙 궤적(arcInto)은 v6.4.8 그대로 두고,
//   보조단검(dagger_o)의 '칼날 그림'만 그립 피벗 기준 180° 돌려 아래쪽(↙)을 향하게 한다.
//   F.swordB.ang 는 건드리지 않으므로 fistAngles()/handB 와 VFX 원호는 불변. 그리는 각도에만 +180.
const OFF_BLADE_FLIP = { FLURRY: [[0.215, 0.395]] };
function offBladeFlipAt(anim, ta) {
  const w = OFF_BLADE_FLIP[anim.key]; if (!w) return 0;
  for (let i = 0; i < w.length; i++) if (ta >= w[i][0] && ta <= w[i][1]) return 1;
  return 0;
}
// evalAnim(): applyEquipPose(anim, pose) 다음 줄
if (offBladeFlipAt(anim, ta)) pose.offBladeFlip = 1;
// drawCharacter(): 보조무기 드로우만 변경 (grimoire 분기·fistAngles()·PH()·F.swordB 는 그대로)
if (off === 'grimoire') P('grimoire', F.shield.p, F.shield.ang);
else {
  const offFlip = (off === 'dagger_o' && pose.offBladeFlip) ? 180 : 0;
  P(off, F.swordB.p, F.swordB.ang + offFlip);
}
// poseInfo(): 표시 각도에도 반영(handB 는 불변)
off: r1(wrap360(... F.swordB.ang + ((SLOT[eq.off] && SLOT[eq.off].rot) || 0) + ((eq.off === 'dagger_o' && rp.pose.offBladeFlip) ? 180 : 0))),
```
- 컨셉: 현기님 `"올려베기 모션은 그대로 두고 칼날 그림만 아래쪽으로 향하게 하라고 임마"`. **팔(`armB_upper`/`armB_fore`)·주먹(`handB = F.swordB.ang + OFF_HAND_OFFSET`)·`F.swordB`·`fistAngles()`·`wristB` 키·`arcInto` VFX 는 v6.4.8 과 100% 동일**하고, **`FLURRY` 2타 B 창(`ta 0.215~0.395`)에서 `dagger_o` 스프라이트만 그립 피벗(fx 0.498, fy 0.83248) 기준 `+180°`** 로 그린다(`drawSlot` → `drawPartRaw(ov.img, [ov.ox, ov.oy], F.swordB.p, F.swordB.ang + 180)`).
- `SLOT.dagger_o.rot` 은 `0` 그대로 — 이 플래그는 SLOT 이 아니라 애니별 시간창(`pose.offBladeFlip`)이라 `vfxState()`·`offTip`·다른 애니에는 영향 0. `claw`/`grimoire`/방패/다른 9종 무기 무관.
- 수학: `F.swordB.ang`(주먹) 그대로, 칼날 그림 = `F.swordB.ang + 180°` ⇒ 그립 피벗 기준 칼날·포멜이 180° 맞바뀜. `t=0.34`: v6.4.8 포멜 ↙·칼날 ↗(45°) → v6.4.9 포멜 ↗·칼날 ↙(225°), 주먹은 45° 그대로.
- 창 양 끝: `ta 0.215` 직후 켜짐(그 전 127.1° → 314.6°), `ta 0.395` 까지 유지 후 꺼짐(200.0° → 82.8°). 켜짐/꺼짐 모두 되감기(windup 0.18→0.25, 복귀 0.395→0.43)의 빠른 손목 회전 구간 안에 놓여 있어 별도 팝 없이 한 번의 손목 비틀기로 흡수된다.
- 창 안(`0.2175~0.3925`) 그려진 칼날 각도: 314.6 → 345.0(0.25) → 319.8(0.28) → 275.0(0.30) → 250(0.32) → 225.0(0.34/0.36) → 202(0.38) → 200.0(0.395) — 최대 스텝 16°/0.00625s, 창 안 180° 팝 0.
- (참고) 정확히 `t=0.215` 는 `loop` 모듈러(`0.215 % 0.76 + 0.76 % 0.76 = 0.21499999999999997`)로 아직 켜짐 전, 첫 프레임 `>0.215` 부터 켜진다(같은 이유로 v6.4.8 수치와 1프레임 차이 없음).

`FLURRY` 2타 B — 칼날 그림만 +180 (주먹·팔 값은 v6.4.8 그대로)
| t | 0.215 (직후 켜짐) | 0.250 | 0.300 | 0.340 | 0.360 | 0.395 (까지 유지) |
|---|---|---|---|---|---|---|
| 주먹 `handB` = v6.4.8 `ang.off` | 127.0 | 165.0 | 95.0 | 45.0 | 45.0 | 20.0 |
| v6.4.8 그려진 칼날 | 127.0 | 165.0 | 95.0 | 45.0 | 45.0 | 20.0 |
| **v6.4.9 그려진 칼날 (+180)** | **307.0** | **345.0** | **275.0** | **225.0 ↙** | **225.0 ↙** | **200.0** |
| 방향 | ↖ 위왼 | ↑ 위(살짝 왼) | ← 왼 | **↙ 아래왼** | **↙ 아래왼** | ↓ 아래왼 |

**(2) VFX (`vfxState()`·`arcInto`) — 무수정**
- `arcInto` 는 `swordFrame(anim, tv)` → `F.swordB.ang` 만 읽으므로 v6.4.8 과 동일: FLURRY 2타 B **`−190.2°`**(ang0 143.3 → ang1 −47.0, R 362.0, T 43.1, 꼬리 (−182,−58) → 끝 (365,−547)), 아래→위 오른쪽 상승 스윕·충격 플래시·스파크 좌표 모두 v6.4.8 그대로(렌더 diff: 호 청색 픽셀 변경 0px).
- ⚠️ **의도된 차이**: 그려진 칼끝(`dagger_o` tip)이 그립 반대쪽(아래·뒤, ↙)에 있으므로 t=0.34 임팩트에서 호의 끝(앞위 오른쪽)과 플래시 위치가 칼 그림 끝보다 반대편에 놓인다 — "칼날은 아래/뒤를 향한 채 올려 베는" 연출. 궤적(VFX 호)과 충격 플래시는 v6.4.8 그대로다.

---

### 6.8 v6.4.10-class4 `dagger_o` 상시 역수 · `FLURRY`/`CROSS_DAGGER` B 밑→위 궤적 · `DASH` 방패/닌자/텔레포트/고개 · 클로 VFX 1.5× · `SWORD_TIP` 수정 (v1.0.20 통합 시 이 값으로 교체)

**(1) `SLOT.dagger_o` — `rot: 180` 단일 규칙 (§6.1 (1) SLOT) · `OFF_BLADE_FLIP` 삭제**
```js
// v6.4.10: 보조단검(dagger_o)은 상시 역수 그립(rot: 180) — 손 위(-y)=엄지·검지 쪽은 포멜(자루 끝), 아래(+y)=새끼 쪽으로 칼날이 뻗는다.
//   전 모션·전 프레임 공통 1규칙(중간 반전 없음). 주먹(handB = F.swordB.ang) 위 = 엄지, 그 반대쪽 = 칼날.
dagger_o:      { eq: 'dagger_o',      H: 303, fx: 0.49800, fy: 0.83248, rot: 180, gi: 'weapon' },
```
- **삭제**: `OFF_BLADE_FLIP`·`offBladeFlipAt()`·`evalAnim()`의 `pose.offBladeFlip`·`drawCharacter()`의 `offFlip`·`poseInfo().ang.off`의 `offBladeFlip` 항. `drawCharacter()` 보조무기는 `else P(off, F.swordB.p, F.swordB.ang);` (회전은 `SLOT[off].rot` 한 곳). `poseInfo` `off = wrap360(F.swordB.ang + SLOT[eq.off].rot)`.
- 결과: **모든 모션·모든 프레임**에서 `handB − off = 180.000°`(고정) — 주먹(엄지) 쪽에 포멜, 새끼 쪽에 칼날. `OFF_HAND_OFFSET 0`·`fistAngles()`·`swordFrame`·다른 9종 무기 무수정. `vfxState().offTip = rot(SWORD_TIP[off], 180)` 은 v6.4.7 코드 그대로(이제 `rot: 180` 이라 자동으로 그려진 칼끝과 일치 — `arcInto` 는 **그려진 칼날**(역수 칼끝) 궤적을 따라간다).
- 3× 손 확대 픽셀 확인(`out/fist3x_flurry.png`·`fist3x_cross.png`): `FLURRY` 0.271/0.30/0.33/0.36 · `CROSS_DAGGER` 0.00/0.06/0.11/0.16/0.21/0.37/0.53/0.68 전부 **엄지=포멜(다이아몬드 자루 끝)·새끼=칼날**, 180° 반전 팝 0.

**(2) `FLURRY` 2타 B `wristB` (단검 `keys` — B 키만 변경, F 키·몸통·`claw_keys`·`vfx.swings[F]` 무수정)**
aFB(전완 세계각)·그려진 칼날 `D = aFB − wristB` (rot 180 이라 `F.swordB.ang + 180 = aFB − wristB`).
| t | 0.180(가드) | 0.215 | 0.250 | 0.300 | **0.330(신설)** | 0.340 | 0.360 | 0.395 | 0.430(가드) |
|---|---|---|---|---|---|---|---|---|---|
| **v6.4.10 `wristB`** | 350 | **262** | **233** | **155** | **170** | **169** | **181** | **228** | 350 |
| aFB | 48 | 52 | 75 | −85 | −100 | −105 | −105 | −70 | 48 |
| 그려진 칼날 D | 58 | 150 | **202 ↓↙** | **120 ↘** | **90 →** | **86 →** | **74 ↗** | **62 ↗** | 58 |
| (v6.4.9 대비) | — | 307→150 | 345→202 | 275→120 | — | 225→86 | 225→74 | 200→62 | — |
- 0.33 키는 원래 0.30→0.34 `lin` 보간점(u=0.75)의 전신 자세를 그대로 복제하고 `wristB` 만 170 으로 맞춘 것 — 몸·팔 궤적 불변, `D(0.33)=90°`(f10 파란 칼 `→`) 정확히 고정.
- 밀집 시퀀스(0.18→0.44, 0.01s 간격): 58→116.5→142.8→149.7→169.3→192.3→200.8→**202**(0.25)→198.7→188.9→172.5→149.5→**120**(0.30)→110→100→**90**(0.33)→**86**(0.34)→80→**74**(0.36)→66.4→62.9→62→60.5→58.7→58.1→58 — **단조·팝 0**(0.18→0.25 되감기 +144°, 0.25→0.43 스윕 −144°).
- `arcInto`(swings `[0.25, 0.34, "B"]` 무수정): **ang0 154.9 → ang1 −18.5, sweep −173.3°, R 336.4, i0 t=0.250** — 왼아래 → 발밑 → 앞위 오른쪽 초승달. t=0.33 진행도 u≈0.97 → 호의 밝은 앞날이 **칼끝(90°, 420.9,−355.5)과 만난다**(R 336.4 기준 앞날 반지름 336 vs 칼끝 311.5 → 25px 차). 임팩트 플래시 `impactTA 0.34`(D=86°)·`impacts 0.36`.

**(3) `CROSS_DAGGER` B `wristB` + B 스윙 창**
| t | 0.000(가드) | 0.060 | 0.110 | 0.160 | 0.210 | 0.270 | 0.370 | 0.530 | 0.680 | 0.820(가드) |
|---|---|---|---|---|---|---|---|---|---|---|
| **v6.4.10 `wristB`** | 350 | **225** | **210** | **195** | **250** | **250** | **200** | **210** | 342 | 350 |
| aFB | 48 | 60 | 65 | −40 | −55 | −55 | −125 | −10 | 30 | 48 |
| 그려진 칼날 D | 58 | 195 ↓ | 215 ↓↙ | 125 ↘ | **55 ╱** | **55 ╱** | 35 ↗ | 140 ↘ | 48 | 58 |
- `vfx.swings` B 창 `[0.15, 0.21, "B"]` → **`[0.13, 0.21, "B"]`** (F 창 `[0.165, 0.21]`·충격 0.21·플래시 0.16·시드 불변).
- `arcInto` B: **ang0 146.5 → ang1 −24.9, sweep −171.4°, R 280.0, T 37.2, i0 t=0.130** (v6.4.7/6.4.9: −113.3°/R 280 → 2배 가까이 커진 밑→위 호). F 호·두 칼날 교차점 (260.1, −333.3)(F 140° ╲ · B 55° ╱)·충격 플래시 F/B 좌표는 v6.4.9 와 동일.
- 0.06~0.53 구간 `D`: 195→215(0.11)→125(0.16)→55(0.21)→55→35(0.37)→140(0.53) — v6.4.9(140→160→110→55→55→35→140)와 같은 흐름을 왼·아래로 55° 더 크게 감은 궤적.

**(4) `DASH_1H` · `DASH_2H` — 고개(+14°), 방패돌격, 닌자 대시, 마법사 텔레포트**
- **고개**: 두 애니 `keys` 의 `head` 를 모든 키에서 **14** 로(기존 −34/−36/−32/−34) → `angH = angT + 14` (DASH_1H t0: 42+14=**56°**, 상체 42° 기울기에 정렬). 목 이음새: 얼굴 스프라이트의 목이 몸통 목선과 같은 축(전완 42° 방향)으로 회전해 갑옷 깃에서 떨어져 보이던 틈이 사라진다(3× 확대 `out/seam_before.png` → `out/seam_after1.png`).
- **`DASH_1H.shield_pose`** (방패 착용 시, `applyEquipPose`): `{ armB_upper: 94, armB_fore: 30, shield_dx: -40, shield_dy: 30, shield_ang: -98 }` → 방패 중심 ≈ (143,−239), 런타임 `angShield = aFB − shield_ang = −82+98 = +16°` (v6.4.4~9: +(−2)°, 얼굴 앞 정면). 돌진 방향(오른쪽)으로 +16° 기울여 **방패 전면이 앞을 향하고**, 내려와 가슴 앞을 막으며 **눈은 방패 위로 보인다**. 스프라이트 `flipX` 는 두지 않는다(원래도 미반전 — 문제는 기울기·높이였음).
- **`DASH_1H.ninja_pose`** (보조단검·양손 클로, `!state.shield` 시): `{ armF_upper: -50.5, armF_fore: -18, wristF: 0, armB_upper: -8.5, armB_fore: -8, wristB: 170 }` → 양팔 세계각 F(aU 94, aF 112)·B(aU 52, aF 60) — **양팔을 뒤로 뻗은 닌자 대시**. `dagger_m` 292°·`dagger_o` **254°**(역수, 뒤로) 나란히 뒤로, 클로 건틀릿 두 자루도 각각 292°/240° 로 뒤로. 몸통·rootX/Y·바람 선(streak)은 `keys` 그대로.
- **마법사 텔레포트** (`isMageEquip()`: `state.weapon === 'staff' || 'wand'`, 애니 `DASH_1H`/`DASH_2H`, `mage_keys` 사용 · `applyEquipPose` 오버레이 무시):
  - `DASH_1H.mage_keys` (8키, CAST 스탠스 기반 직립): 0.00 직립 시전 준비 → 0.10 응축(크라우치 rootY −203.6·스태프 세움) → 0.19 블링크 아웃 직전 → **0.26 재등장(`rootX 130`)** → 0.33 정착 오버슈트 → 0.42 → 0.46 → 0.47 `rootX 0`(투명 구간 스냅) → 0.50 = 0.00(루프).
  - `teleportAt(anim, tl)` 투명/가로 압축: t<0.10 sx 1→0.94 → 0.10~0.19 sx 0.94→0.05·alpha 0.13~0.19 에서 1→0 → 0.19~0.26 **alpha 0(이동)** → 0.26~0.33 sx 0.05→1.12→1.0·alpha 0→1 → 0.33~0.42 정착 → 0.42~0.46 sx→0.05·alpha→0 → 0.46~0.50 alpha 0(`rootX` 0 복귀) → 루프. `drawAnim()` 이 `ctx.globalAlpha = tp.a*GA` 와 루트 기준 `ctx.scale(tp.sx,1)` 만 적용(경량).
  - `DASH_2H.mage_keys` = 같은 키에 `bik 1·bik_x 0·bik_y 64·bik_flip 1`(대검 2H 미스매치 프리뷰에서도 양손 고정 드리프트 0).
  - VFX(`vfxState` dash 분기, `teleportAt` 이 있으면 streak 대신): 발밑 원형 링(4스포크·`ring`), 스파크(`sparks`), 세로 기둥(`pillar`), 재등장 스타버스트(`flash` at (130,−200)), 별(`stars`) — **그라디언트·clip 없음**(기존 `ring/pillar/flash/sparks/stars` 드로우 재사용).

**(5) 클로 스크래치 VFX 1.5× (`clawScratchInto`)**
- `Ls = min(375, max(225, L*1.08))` → **`min(290, max(200, L*0.80))`**, 3줄 간격 `CLAW_SCRATCH_OFF` 17 → **×1.5 (25.5)**, 굵기 `w` 8 → **12**, 휨 `bulge` 0.14 → **0.17**. `SLASH_1H`·`FLURRY`(F1/F3/B)·`CROSS_DAGGER`(F/B) 클로 장착 시 공통. 길이 상한을 290 으로 둔 이유: 375 는 `FLURRY` F1 자국 시작점이 얼굴 위(x≈101)까지 넘어와 330 에서도 얼굴을 가로질렀고, 290(x≈183, 기존 250=x≈220)이 얼굴 침범 없이 굵기·간격·휨 1.5× 를 얻는 최대치. 비클로 무기 렌더 무변.

**(6) `SWORD_TIP` 스케일 버그 수정 (`CAST` 완드 링·스파크)**
- `SWORD_TIP` 은 렌더 좌표(rig px)여야 하는데 `wand`/`claw` 는 리그 원본 px 그대로였다.
  - `SWORD_TIP.wand = [-1, 12-750]`(738px 위!) → **`[0, -230.74]`** — linear10 `wand_gi0`(159×948) 보석 중심 (79.5, 76.4) 을 `SLOT.wand` 피벗(79.5, 760.0)·c=320/948 로 환산. `CAST` 차지 링·별·방출 플래시가 **완드 보석 위**에서 반짝인다(`out/cast_before.png` → `out/cast_after.png`).
  - `SWORD_TIP.claw = [0, 10-590]` → **`[18.19, -183.53]`**(가운데 발톱 끝 (214,10), 피벗 (158.0, 575.0)·c=290/893), `claw_off` → **`[-18.19, -183.53]`**(flipX 라 x 반전). `THRUST_1H` 등 클로+비클로 스크래치 경로의 칼끝/빔 좌표가 렌더 발톱 끝과 일치.

**(7) 버전**: `version: '6.4.10-class4'` + 뷰어 부제 `HERO_RIG v6.4.10-class4`.

### 6.9 v6.4.11-class4 `DASH` 고개 시선 정면화(`head` −16°) · `clawScratchInto` 대폭 확대 (v1.0.20 통합 시 이 값으로 교체)

**(1) `DASH_1H` · `DASH_2H` `keys` 의 `head` 모든 키 14 → −16**
- 데이터 변경은 이 6개 값뿐: `DASH_1H.keys[0/1/2].head` **−16**, `DASH_2H.keys[0/1/2].head` **−16**. **엔진 코드 변경은 `version` 문자열 외 0** — 다른 15모션·`mage_keys`·`shield_pose`·`ninja_pose`·`claw_keys`·`HEAD_ATTACH` 무수정.
- `angH = pelvis + torso + head`: DASH_1H 42/45/42 + (−16) = **26/29/26°**, DASH_2H 40/43/40 + (−16) = **24/27/24°**.
- 근거(3×·전신 렌더 스윕 14, 8, 4, 2, 0, −2, −4, −6, −8, −12, −14, −16, −18, −20, −26, −32, −34): `head` 0°~−2° 로는 angH 40~42° 라 얼굴이 여전히 40° 이상 숙어 "아래를 보는" 상태가 남고, v6.4.9 의 −34°(angH≈8°)는 "꼿꼿이 정면" 지적 그대로. **−16°(angH 24~29°)** 가 눈은 앞을 똑바로 보면서 고개는 돌진 방향으로 자연스럽게 기울는 지점.
- 목 이음새: −16° 에서도 턱이 갑옷 깃 윗단을 덮어 밀착 유지(2× 확대 `out/seam_final_3x.png` — before 14° | final −16° | old v6.4.9 −34°). 배경 `#ff00ff` 렌더의 폐색(뚫린) 배경 픽셀 검사 **0px**(DASH_2H great t0/0.25·helm on/off, DASH_1H claw 0.25) → **DASH 전용 목 깊이 오프셋(`head_neck`)은 불필요해 넣지 않았다**.

**(2) `clawScratchInto` 대폭 확대 — 길이 440 · 3줄 간격 34 · 굵기 17.5 · 휨 0.20 · 전방 앵커 이동**
| 상수 | v6.4.10 | **v6.4.11** |
|---|---|---|
| `Ls` (자국 길이) | `min(290, max(200, L*0.80))` | **`min(440, max(360, L*1.05))`** |
| 3줄 간격 (lane offset) | `CLAW_SCRATCH_OFF*1.5 = 25.5` | **`CLAW_SCRATCH_OFF*2.0 = 34.0`** |
| 굵기 `w` (`sc.w`; 글로우 3.4×·몸통 1.6×·심선 0.62×) | 12 | **17.5** |
| 휨 `bulge` | `±Ls*0.17 + dev*0.30` | **`±Ls*0.20 + dev*0.30`** |
| 앵커(시작점) 이동 | 없음 (`S = E − u·Ls`) | **`clearX = max(torso.p[0]+105, head.p[0]+110)` — `S.x < clearX && u.x > 0.05` 이면 진행방향 `u` 를 따라 `(clearX − S.x)/u.x` 만큼 S·E 동시 이동** |
- 코드(그대로 이식):
```js
    const Ls = min(440, max(360, L * 1.05));       // v6.4.11
    const Ex0 = B[0] + ux * 6, Ey0 = B[1] + uy * 6;
    let Sx = Ex0 - ux * Ls, Sy = Ey0 - uy * Ls, Ex = Ex0, Ey = Ey0;
    const refF = swordFrame(anim, t1);
    const clearX = max(refF.torso.p[0] + 105, refF.head.p[0] + 110);
    if (Sx < clearX && ux > 0.05) { const sh = (clearX - Sx) / ux; Sx += ux * sh; Sy += uy * sh; Ex += ux * sh; Ey += uy * sh; }
    ...
    const bulge = (dev >= 0 ? 1 : -1) * Ls * 0.20 + dev * 0.30;
    const lanes = [[-CLAW_SCRATCH_OFF * 2.0, 0.86], [0, 1.0], [CLAW_SCRATCH_OFF * 2.0, 0.86]];
    ...
    out.scratches.push({ pts: pts, n: nSt, fade: fade, reveal: reveal, w: 17.5, tw: (thick === undefined ? 1 : thick) });
```
- 새 자국 기하(rig 월드, `out/claw_geom.json`):

| 스윙 | L | Ls | S(시작) | E(끝) | 제어점 | 전방 이동 | bulge |
|---|---|---|---|---|---|---|---|
| `SLASH_1H` F 0.105–0.245 | 551 | 440 | (186,−447) | (388,−56) | (404,−312) | 63 | −132 |
| `FLURRY` F1 0.055–0.16 | 754 | 440 | (215,−371) | (634,−236) | (464,−425) | 184 | −127 |
| `FLURRY` B 0.25–0.34 | 791 | 440 | (230,−361) | (636,−532) | (489,−315) | 283 | +143 |
| `FLURRY` F3 0.425–0.52 | 780 | 440 | (235,−359) | (654,−224) | (491,−435) | 188 | −150 |
| `CROSS_DAGGER` F 0.165–0.21 | 423 | 440 | (322,−537) | (398,−104) | (466,−340) | 0 | −108 |
| `CROSS_DAGGER` B 0.13–0.21 | 765 | 440 | (218,−315) | (634,−457) | (472,−252) | 277 | +142 |

- `SLASH_1H`·`CROSS_DAGGER` F 는 E(끝)가 종전과 같고 시작점만 위로 길어졌고(SLASH 는 63px 전방 이동 포함), `FLURRY` 3타·`CROSS_DAGGER` B 는 중심이 진행방향 앞쪽으로 184~283px 이동해 시작점이 얼굴 오른쪽 경계(`head.p[0]+110`)에 닿는다.
- 뷰어 기본 1.0×(캔버스 390×295 → 보이는 rig x ±523)에서는 `FLURRY`·`CROSS_DAGGER` 의 우측 끝 ~20~30%가 화면 오른쪽 경계 밖으로 나가고, **0.8× 이하에서 자국 전체가 보인다**(다른 무기 큰 스윕과 같은 사정).

## 7. 검수(QA) 결과

### 7.1 누끼 QA (`incoming/class4-samples/manifest.json`)
| 샘플 | 잔여 크로마 px | residual max | 컴포넌트 | 패딩 | 불투명 px | 내부 틈 |
|---|---|---|---|---|---|---|
| claw | 0 | 0.0 | 1 | 10/10/10/10 | 172,078 | 0 |
| wand | 0 | 0.0 | 1 | 10/10/10/10 | 61,906 | 0 |
| grimoire | 0 | 0.0 | 1 | 10/10/10/10 | 433,519 | 0 |
| quiver | 0 | 0.0 | 1 | 10/10/10/10 | 177,529 | 5곳 17,990px = 실제 음각(끈 고리 등) → 투명 유지 |

### 7.2 리그 렌더 검수 (HERO_RIG v6.4.3-class4 → v6.4.4-class4)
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
- **검수 뷰어(미니앱)**: `mini-apps/hero-rig-viewer/` (`리깅 전 모션 검수 뷰어`, 🦴, v6.4.4-class4). 17개 애니 × 10개 로드아웃을 재생/일시정지·프레임 이동(◀ ▶)·시간 슬라이더·속도(0.25/0.5/1/1.5×)·좌우 반전·확대(0.7~2.5×)·기준점/투구/VFX 토글·각도 수치 표시로 확인한다. 12칸 판독기의 `망토` 칸은 `손F/B 회전` 으로 교체, 망토 토글·망토 에셋 삭제. Android 성능을 위해 네이티브 `<img>` 드로잉(미맵 캔버스 미사용).

### 7.3 v6.4.4-class4 검수(추가 패치 — 주먹↔무기 1:1 고정 · 타격대 상향 · 클로 야수식 · 창 대형 휘두름)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(각 쌍 5시점, VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소44px(41개 전부) 충족.
- **주먹↔무기 드리프트 테스트**(10모션 × 10로드아웃 × 61샘플 = 6,100 프레임):
  | 항목 | v6.4.3(이전) | **v6.4.4(이번)** |
  |---|---|---|
  | `ang.handF − ang.weapon` 주무기(오프셋 0° 기준) | 최대 **175.3°** | **0.000°** (5,490 샘플) |
  | `ang.handF − ang.weapon` 활(−90° 기준, 모든 모션) | 178.9° | **0.000°** (244 샘플) |
  | `ang.handB − ang.weapon` 양손 공유 자루(two_hand + DASH_2H bik) | 124.1° | **0.000°** (1,830 샘플) |
  | `ang.handB − ang.off` 보조단검(dagger_o) | 167.3° | **0.000°** (915 샘플) |
  | (`SHOOT` 활 시위 손) `ang.handB − ang.weapon + 90°` | 0.000° (이미 고정) | **0.000°** (244 샘플) |
  | `SHOOT` + 보조단검 강제 시 `handB − off` | 91.2° | **0.000°** |
  - 적용 모션: `SLASH_1H, SLASH_2H, THRUST_1H, THRUST_2H, THRUST_SPEAR, CROSS_DAGGER, FLURRY, CAST, IDLE, DASH_1H` (+ `SHOOT` 별도). 클로 6쌍은 주먹을 그리지 않아 비고정(의도).
- **비주얼 검증(내부 검수 몽타주·비포/애프터 비교샷)**:
  - `SLASH_1H` t=.10/.24/.50 · `SLASH_2H` t=.06/.13/.40 · `THRUST_SPEAR` t=.30 · `IDLE` t=.55 · `WALK_2H` t=.26(빈손 유지) · `SHOOT` t=.36: 손가락 4줄이 무기 축과 직각으로 정합, 애프터에서 주먹과 무기가 한 몸처럼 회전. 비포(SLASH_2H t=.06 handF 11° vs wpn 80°)에서 보이던 69° 스큐 소멸.
  - `FLURRY`(단검) t=.16/.34/.56: 칼날이 **가슴 높이 수평 앞**·충격점 y ≈ −306/−313/−277(이전 −96…−188) · 큰 호가 어깨 위를 넘어 앞으로. `CROSS_DAGGER` t=.21/.27: 양 칼날이 가슴 앞 X자(충격점 (411,−255)·(306,−359)).
  - `FLURRY`·`CROSS_DAGGER` **양손 클로**: claw_keys 로 팔 전체 스윙(0.06·0.25·0.43 / 0.06·0.11 어깨 크게 열어 뒤위 windup → 어깨 위 앞 mid → 팔 쭉 뻗어 가슴 높이 rake), 손목 펄럭임 없음. VFX 는 검 리본 대신 발톱 3줄 곡선 할퀴기 자국 + 클로 끝 기준 불꽃. `SLASH_1H`+클로(강제 표시)도 3줄 자국으로 교체 확인. 비클로(단검·검·창 등) 리본 VFX 회귀 없음.
  - `SWEEP_SPEAR` t=.13/.20/.245/.28/.34/.51: windup 창이 어깨 턱으로 크게 넘어가고(궤적 폭 ≈190°, tip −840→+38), 대검 수준의 큰 호·긴 follow-through. B손은 모든 키에서 자루에 실제로 닿음(IK 거리 ≤124).
  - 비주얼 검수 이미지(워크스페이스): `.work-fistlock/out/compare_before_after.png`, `compare_zoom_before_after.png`, `montage_v644_after.png`, `montage_v644_zoom.png`, `it4_flurry_dagger.png`, `it5_cross_dagger.png`, `it5_flurry_claw.png`, `it5_cross_claw.png`, `it4_slash1h_claw.png`, `it3_sweep_spear.png`, `viewer_stage_grid.png`, `fistlock_report.json`.

### 7.4 v6.4.5-class4 검수(슬래시 궤적 깨끗한 초승달 원호 `)` — 비클로 블레이드)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어 390×844): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소 44px(41개 전부) 충족 · 엔진 라벨/뷰어 부제 `v6.4.5-class4`.
- **뷰어 스테이지 내부 확인샷 13장**(`.work-arc/out/viewer/*.png`, 시트 `.work-arc/out/viewer_sheet.png`): `SLASH_1H` 한손검 t=.175/.24 · `SLASH_2H` 대검 t=.19/.24(zoom 0.7×) · `SWEEP_SPEAR` 창 t=.245/.28(zoom 0.7×) · `FLURRY` 단검+보조단검 t=.13/.16/.34 · `CROSS_DAGGER` 단검+보조단검 t=.19/.21 · `CROSS_DAGGER` 클로 t=.17/.21 → 비클로 전부 **분할면·꺾임·물결 없는 매끄러운 초승달 `)`**(꼬리 0px → 앞날 80% 최대 두께 → 끝 뾰족, 일정 반지름), 충격 불꽃·플래시가 앞날 끝에 정합.
- **하네스 몽타주(전 호 비절단)**: `.work-arc/out/after_slash1h.png`(t=.105/.14/.175/.21/.24/.28) · `after_slash2h.png`(t=.15/.17/.19/.21/.24/.28) · `after_sweep.png`(t=.14/.19/.245/.28/.32/.38) · `after_flurry.png` · `after_flurry_dense.png`(14프레임) · `after_cross.png`(비클로 4 + 클로 3) · `after_slash1h_seq.png` · `after_cross_seq.png`(프레임별 진행) · `after_matrix1.png`(5모션 × 8로드아웃 18컷) · `zoom_slash1h_crop.png`/`crop2.png`(확대 — 분할면·이음매 없음) · `after_dirflip.png`(좌우 반전 정상 미러).
- **비포/애프터**: `before_slash1h.png`, `before_slash2h.png`, `before_sweep.png`(상단 `^` 첨점·우측 부풀음), `before_flurry.png`(S자 꼬임), `before_cross.png`(물결·겹침) → 애프터에서 전부 소멸.
- **클로·찌르기 무변 픽셀 diff 0**: `CROSS_DAGGER` 클로 t=.17/.21/.24 · `FLURRY` 클로 t=.16/.34 · `SLASH_1H` 클로 t=.24 · `THRUST_SPEAR` t=.30 · `THRUST_1H` t=.25 를 v6.4.4↔v6.4.5 로 같은 조건 렌더해 비교 — 변경 픽셀 **0**(bbox null, max 0).
- 보고서: `.work-arc/out/verify_arc_report.json`, `.work-arc/out/viewer_shots.json`.

### 7.5 v6.4.6-class4 검수(FLURRY·CROSS_DAGGER 풀스윙 개편 — 단검·클로)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어 390×844): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소 44px(41개 전부) 충족 · 엔진 라벨/뷰어 부제 `v6.4.6-class4`. (FLURRY·CROSS_DAGGER 4조합 각 101시점 VFX 포함 추가 스윕 404 draws — 예외 0.)
- **주먹↔무기 드리프트 보존**(17모션 × 10로드아웃 × 61샘플): `ang.handF − ang.weapon`(0°, 8,174샘플) · 양손 B(0°, 2,989) · 보조단검 B(0°, 1,220) · 활 F(−90°, 1,037) · SHOOT 시위 손(0°, 244) 모두 **0.000°**. `DIE` 만 `wpn_drop` 블렌드(51° / 활 141°)로 의도적 비고정(이전과 동일).
- **`freeze: null` 타임라인 정합**: poseInfo 실측 — v6.4.5 는 tl 0.36→ta 0.32→(0.36 경계에서 0.30 되감김), tl 0.54→ta 0.48(3타 되감김), tl 0.76→ta 0.70(마지막 키 0.76 미도달). v6.4.6 은 tl == ta (0.16·0.18 / 0.34·0.36 / 0.52·0.54 중복 키 홀드가 그대로 히트 정지; 0.76 키 가드 도달 후 루프).
- **비주얼 검증(before ↔ after, 같은 키 타임)**:
  - `FLURRY` 단검: windup 0.06 — 공격 팔이 머리 뒤로 크게 젖혀지고(굴곡 36°, ext 0.95) 반대 단검이 뒤·아래로 길게 트레일; impact 0.16/0.34/0.52 — 팔 완전 신장(굴곡 7·7·6°) 앞 수평, 몸통 29·33·34°, 스탠스 폭 166px, 칼끝 x 502·441·518 (v6.4.5: 팔꿈치 90° 굽힘에 손이 가슴 앞 192~240, 끝점 428·391·476). 팔이 가슴 옆에서 접혀 있던 v6.4.5 자세(ext 최소 0.17) 소멸(최소 0.66 = 0.215·0.395 반동 elbow-cock).
  - `FLURRY` 클로: 타격 3회 모두 팔 완전 신장 + 몸통 전진, 반대 클로는 가슴 앞 가드(굴곡 120°, ext 0.52)에서 **뒤·아래 트레일(ext 0.99)** 로 — 양팔 대칭 퍼덕임 제거. 임팩트 클로 끝 x 453·380·469, 높이 y −295/−336/−284(가슴 높이).
  - `CROSS_DAGGER` 단검: 0.06·0.11 — F 는 머리 뒤 위(칼끝 뒤위 255°), B 는 뒤·아래(칼끝 190°)로 비대칭 대각 코일(rootX −20, angT −16°, 크라우치 9.4px); 0.21·0.27 — 양팔 신장 F (501,−247) 아래 대각 · B (400,−482) 위 대각 X자; 0.37 — follow(칼끝 124°/46°). v6.4.5 대비 최대 전방 x 457→502, arc F 스윕 40.6°→98.4°.
  - `CROSS_DAGGER` 클로: 0.06·0.11 F 위·뒤 + B 아래·뒤로 크게 벌림(대칭 아님), 0.16 F 머리 위 앞(claw 42°) + B 앞·아래(claw 122°), 0.21 F (452,−255) · B (348,−447) X자, 3줄 자국 자동 추적(L F 277.7→315.9, B 394.8→571.5).
  - `arcInto` 초승달 원호: FLURRY F1/F2/F3 sweep **172.3/172.2/172.7°** (R 398/324/395, T 47/39/47) 단조·tStart 0.058/0.25/0.425; CROSS_DAGGER F **98.4°**(R 396, T 53) · B **109.7°**(R 353, T 47) — 분할면·물결·꺾임 없음(전 프레임 mono True). 충격 플래시·불꽃이 새 칼끝/클로 끝 위치에 정합.
  - 뷰어 스테이지 확인샷 20장 + 기본 확대(1.0×) 2장: `.work-flurry/out/viewer/*.png`, 시트 `.work-flurry/out/viewer_sheet.png` (390×844 실뷰어). 1.0× 에서 FLURRY 3타(0.53) 칼끝은 화면 안, 호 상단 테두리만 수 px 접침 — 전체 호는 0.8× 이하에서 확인(창 등 기존 큰 스윕과 동일).
  - before/after 포즈 시트: `.work-flurry/out/pose_flurry_dagger_dual_{before,after}.png` · `pose_flurry_claw_{before,after}.png` · `pose_cross_dagger_dual_{before,after}.png` · `pose_cross_claw_{before,after}.png`; VFX 시퀀스 시트 `.work-flurry/out/vfx_{FLURRY_F1,FLURRY_B,FLURRY_F3,CROSS}_{dagger_dual,claw}_{before,after}.png`.
- 보고서: `.work-flurry/out/verify_report.json`, `.work-flurry/out/viewer/viewer_shots.json`.

### 7.6 v6.4.7-class4 검수(`dagger_o` 역수 그립 180° · `FLURRY` 3타 위/아래 교대 · `CROSS_DAGGER` X자 교차)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어 390×844): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소 44px(41개 전부) 충족 · 엔진 라벨/뷰어 부제 `v6.4.7-class4`. (FLURRY·CROSS_DAGGER 4조합 각 101시점 VFX 포함 추가 스윕 404 draws — 예외 0.)
- **주먹↔무기 드리프트**(17모션 × 10로드아웃 × 61샘플): `ang.handF − ang.weapon`(0°, 8,174샘플) · 양손 B(0°, 2,989) · 활 F(−90°, 1,037) · SHOOT 시위 손(0°, 244) **모두 이전과 동일**. 보조단검 B `ang.handB − ang.off` = **180.0° 상수**(역수 그립 — `poseInfo.ang.off` 가 +180° 를 포함하므로 의도된 값; 판독 0.1° 반올림 최대 편차 0.1°, 1,220샘플). `DIE` 만 `wpn_drop` 블렌드(51°/141°)로 의도적 비고정.
- **픽셀 해시 회귀(v6.4.6 → v6.4.7, 17모션×10로드아웃×5시점=170쌍)**: 변경 **31쌍** = `FLURRY`·`CROSS_DAGGER` × 10로드아웃(편집된 두 애니) + 나머지 15모션의 **`dagger_dual` 만**(역수 보조단검). 그 외 9로드아웃×15모션(136쌍)은 **해시 동일** ⇒ 다른 9종 무기·`dagger_m`·`grimoire`·`shield` 등은 무수정 확인. (`SLASH_2H`·`THRUST_2H`·`THRUST_SPEAR`·`SWEEP_SPEAR` 는 `two_hand` 라 `dagger_o` 가 숨겨져 10로드아웃 모두 무변.)
- **역수 그립 시각 검증(뷰어·하네스 확인샷)**: `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H` — 주무기 `dagger_m` 는 종전 정수 그립(칼날이 검지·엄지 쪽 = 팔 방향), 보조 `dagger_o` 는 fist 그대로에 칼날만 반전(포멜이 엄지 쪽, 블레이드가 주먹 아래·새끼 쪽). 그립점=피벗이라 손 안 고정 유지(이탈 0px). `gripB` 중심 1.45× 확대 컷으로 주먹 모양이 v6.4.6 과 같음을 확인(fist 반전 없음).
- **`FLURRY` 3타 방향**(단검 `dagger_dual` · 클로):
  | 타 | 발·방향 | `arcInto` 스윕 / R / T | 궤적·끝점 |
  |---|---|---|---|
  | 1타 F(정수) | 위→아래 (v6.4.6 그대로) | **+172.3°** (−169.9→+2.4°, R 397.9, T 47.4) | 꼬리 머리 뒤위(−335,−366) → 끝 (502,−271) |
  | 2타 B(역수) | **아래→위** | **−190.2°** (143.3→−47.0°, R 362.0, T 43.1) | 꼬리 저뒤 (−182,−58) → 발밑 경유 → 끝 (365,−547) · 칼끝 최저 y −17.5 |
  | 3타 F(정수) | 위→아래 (v6.4.6 그대로) | **+172.7°** (−169.8→+2.9°, R 396.0, T 47.1) | 꼬리 (−344,−364) → 끝 (518,−260) |
  - 세 타 모두 `mono=True` · `backtrack=0` · `tStart` 0.058 / 0.25 / 0.425. 2타 B windup 0.25 (팔 뒤로 105·75, 칼날 아래 165°) → mid 0.30 (−55,−85, 앞 95°) → impact 0.34/0.36 (−105,−105 완전 신장, 앞위 45°). 반동 0.395 (−30,−70, 위 20°) 후 0.43 가드 복귀.
  - 클로 2타: 자국 L **791.4**(Ls 250) A(−360,−112) → B(370,−419) **상승 22°** (v6.4.6 은 1타와 같은 위→아래).
- **`CROSS_DAGGER` X자 교차**(단검 `dagger_dual` · 클로):
  | 손 | 방향 | `arcInto` 스윕 / R / T | 칼끝·각도 |
  |---|---|---|---|
  | F(정수) | 위(머리 위)→아래앞 대각 ╲ | **+103.4°** (−91.0°→+12.4°, R 242.5, T 32.3) | 꼬리 (101,−602) → 끝 (344,−234) |
  | B(역수) | 아래(발밑)→위앞 대각 ╱ | **−113.3°** (88.4°→−24.9°, R 280.0, T 37.2) | 꼬리 (113,−47) → 끝 (361,−404) · 칼끝 최저 y −20.5 |
  - impact 0.21/0.27 두 칼날 교차점 **(260.1, −333.3)**(가슴/흉곽 중심 높이 · 블레이드 43%/51% 지점) · 충격 플래시 F (313,−270) · B (320,−375). 둘 다 `mono=True` · `backtrack=0` · `ext` 1.00(bend 0°).
  - 클로: F 자국 L 422.9 A(323,−526)→B(397,−110) · B 자국 L 564.7 A(−75,−14)→B(366,−366), 두 3줄 자국 교차 **(358,−345)** · F 끝 (397,−110), B 끝 (366,−366).
- **확인샷**: 뷰어 스테이지 21장 `.work-offgrip/out/viewer/*.png` (`FLURRY_dagger_{F1_imp_0.16,B_win_0.25,B_mid_0.30,B_imp_0.34,B_imp_z1,B_reb_0.395,F3_imp_0.52}`, `CROSS_dagger_{win_0.11,mid_0.16,imp_0.21,hold_0.27,imp_z1,fol_0.37}`, 클로 8장) · 시트 `sheet_{flurry_dagger,cross_dagger,claw}.png` · 전/후 `full_{before,after}.png`·`zoom_{before,after}.png`(1.45× gripB 확대) · dense VFX `dense_flurry_B_dagger_vfx.png`(0.24~0.40 9컷) · `dense_cross_dagger_vfx.png`(0.14~0.37 9컷) · 시퀀스 `seq_{flurry_dagger,flurry_dagger_vfx,flurry_zoom,flurry_claw_vfx,cross_dagger,cross_dagger_vfx,cross_zoom,cross_claw_vfx}.png`.
- 보고서: `.work-offgrip/out/verify_report.json`, `.work-offgrip/out/pixdiff.json`, `.work-offgrip/out/viewer/viewer_shots.json`.

### 7.7 v6.4.8-class4 검수(`dagger_o` `rot: 0` 원복 · `FLURRY`/`CROSS_DAGGER` B `wristB` +180)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어 390×844): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소 44px(41개 전부) 충족 · 엔진 라벨/뷰어 부제 `v6.4.8-class4`. (FLURRY·CROSS_DAGGER 4조합 각 101시점 VFX 포함 추가 스윕 404 draws — 예외 0.)
- **주먹↔무기 드리프트**(17모션 × 10로드아웃 × 61샘플): `ang.handF − ang.weapon`(0° 기준, 8,174) · 양손 B(0°, 2,989) · **보조단검 B `ang.handB − ang.off` = 0.000°(1,220 샘플 — v6.4.7의 180.0° 상수에서 v6.4.4~6.4.6과 동일한 0°로 복귀)** · 활 F(−90°, 1,037) · SHOOT 시위 손(0°, 244) 모두 **0.000°**. `DIE` 만 `wpn_drop` 블렌드(51°/141°)로 의도적 비고정(v6.4.6·v6.4.7과 동일).
- **픽셀 해시 회귀(v6.4.6 → v6.4.8, 17모션×10로드아웃×5시점=850프레임/170쌍)**: 변경 **20쌍** = `FLURRY`·`CROSS_DAGGER` × 10로드아웃(편집된 두 애니)뿐. **그 외 15모션×10로드아웃 = 150쌍 해시 동일** ⇒ `dagger_dual` 의 `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H`·`THRUST_1H`·`CAST`·`HIT`·`DIE` 등은 **v6.4.6 승인 화면과 픽셀 동일**(`rot: 0` 원복 = 주먹 정방향·칼날 아래 복원). v6.4.7은 같은 프레임에서 보조단검 칼날이 위로 뒤집혀 있었다(`zoomB` gripB 타일 1.45× 비교: IDLE 20,181px·WALK_1H 19,738px·DASH_1H 15,997px·SLASH_1H 18,257px 차이 → v6.4.8 0px).
- **3자 비교(6.4.6 | 6.4.7 | 6.4.8, `gripB` 중심 1.45× 확대 타일 · `.work-rot0/out/zoomB_{before,prev,cand}.png` → `cmp3_{0,1}.png`·`cmp3_big.png`)**:
  - `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H(0.11 가드/0.30 impact)`·`FLURRY F1 0.16`·`F3 0.52`: **6.4.8 = 6.4.6 픽셀 동일**(주먹 정방향 + 칼날 아래·포멜 위). 6.4.7만 칼날이 위로 반전.
  - `FLURRY` B 0.25/0.30/0.34/0.395 · `CROSS_DAGGER` 0.11/0.16/0.21/0.27/0.37: 6.4.8 vs 6.4.7 — **칼날이 그려진 각도는 동일**(45°·55° 등 v6.4.7 의도 그대로)이고 **주먹 스프라이트만 180° 돌아 v6.4.6의 정방향 손**(손가락 라인·엄지 위치 6.4.6과 같음 — 타일당 ≈3,800px 차이 = 주먹 회전분). `fist_{idle,flurryB,cross}.png` 3× 확대 컷으로 확인.
  - **`FLURRY` 2타 B(아래→위 상승)**: windup 0.25 칼날 165°(아래) → 0.30 95°(앞) → impact 0.34/0.36 45°(앞위) · 궤적 `arcInto` −190.2°, 꼬리 (−182,−58) 발밑 → 끝 (365,−547) · 칼끝 최저 y −17.5. 뷰어 스테이지 0.34컷 `FLURRY_dagger_B_imp_0.34.png`: 초승달 호가 아래→위 오른쪽을 감싸고 **칼끝이 호의 바깥 끝에 정확히 닿음**.
  - **`CROSS_DAGGER` impact 0.21/0.27**: F 140°(╲)·B 55°(╱) 칼날이 가슴 앞 **(260.1, −333.3)** 에서 **선명한 X자**, 충격 플래시가 교차점. 뷰어 스테이지 `CROSS_dagger_imp_0.21.png`·`CROSS_dagger_imp_z15.png` 확인.
  - 밀집 시퀀스(전환 포함): `dense_F_{cand,prev}.png`(0.18~0.52 20컷)·`dense_C_{cand,prev}.png`(0.00~0.90 20컷) — 보간 중 180° 튐·되감김 없음(0.18 238→0.19 167.5→0.20 135.7→0.215 127→0.25 165→0.30 95→0.34 45→0.395 20→0.43 238; CROSS 238→152→140→160→110→88→55→35→87→140→180→228→238).
  - VFX 시트 `vfx_{before,prev,cand}.png` · 뷰어 스테이지 22장 `.work-rot0/out/viewer/*.png`(시트 `viewer_sheet.png`).
- 보고서: `.work-rot0/out/verify_report.json`, `.work-rot0/out/hash_report.json`, `.work-rot0/out/viewer/viewer_shots.json`.

### 7.8 v6.4.9-class4 검수(`FLURRY` 2타 B 칼날 그림만 180° 하향 · 주먹·팔·호 불변)
- **전 17개 애니 × 10개 로드아웃 = 170쌍 스윕**(headless Chromium, 미니앱 뷰어 390×844): UI 클릭 170회 `#errMsg` 0 · API `drawAt` 850회(VFX 포함) 예외 0 · 비유한 각도/좌표 0 · 콘솔/페이지 오류 0 · 4xx 에셋 0 · 390×844·360×800 가로넘침 0 · 버튼 최소 44px(41개 전부) 충족 · 엔진 라벨/뷰어 부제 `v6.4.9-class4`. (FLURRY·CROSS_DAGGER 4조합 각 101시점 VFX 포함 추가 스윕 404 draws — 예외 0.)
- **포즈 수치 diff(v6.4.8 → v6.4.9, 17모션×10로드아웃×61샘플=10,370샘플 `poseInfo`)**: 달라진 필드 **75개 = `FLURRY` × {`dagger_dual`,`great`,`spear`,`staff`,`bow_quiver`}(보조손에 `dagger_o` 가 그려지는 5로드아웃) × 15샘플의 `ang.off` 뿐** — 해당 창 `t 0.2153~0.3927`, 전부 정확히 `+180°`. **`ang.handB`·`handF`·`weapon`·팔·전신 각도·모든 좌표(`pt`)는 10,370샘플 전부 0 diff**. 다른 16모션·다른 필드는 완전 동일.
- **드리프트(17모션×10로드아웃×61샘플)**: `ang.handF − ang.weapon` 0.000°(8,174) · 양손 B 0.000°(2,989) · 활 F −90°(1,037) · SHOOT 시위 손 0.000°(244). 보조단검 B `ang.handB − ang.off` 는 창 밖 **0.000°**(1,145 샘플), 창 안(75 샘플)만 **180.000°**(의도 — 칼날만 180°, `flipBad` 0·`unexpectedFlip` 0). `DIE` `wpn_drop` 블렌드(v6.4.8 과 동일)만 예외.
- **픽셀 해시 회귀(v6.4.8 → v6.4.9, 17모션×10로드아웃×5시점=850프레임/170쌍)**: 변경 **5샘플** = `FLURRY` 의 50% 시점(`t=0.380`, 창 안) × `bow_quiver`·`dagger_dual`·`great`·`spear`·`staff` 뿐. **나머지 845샘플 해시 동일** ⇒ `IDLE`·`WALK_1H`·`DASH_1H`·`SLASH_1H`·`CROSS_DAGGER`·`FLURRY` F1/F3·다른 16모션·다른 로드아웃 모두 v6.4.8 과 픽셀 동일. `FLURRY` 추가 10시점: `0.200`·`0.215` 동일, `0.220`·`0.250`·`0.300`·`0.340`·`0.360`·`0.395` 변경, `0.400`·`0.430` 동일.
- **VFX 무변 확인(픽셀 diff, `.work-b180/out/vfx_{before,cand}.png`)**: `FLURRY` 2타 B 0.34/0.35/0.37/0.30 타일 변경 픽셀 2,411~2,420px(전부 `dagger_o` 스프라이트 영역 — gripB 중심 bbox) · **호 청색(arc) 픽셀 변경 0px**(호 픽셀 4,222~6,189) · `FLURRY` F1 0.17·F3 0.53·`CROSS_DAGGER` 3타일 **0px(완전 동일)**. VFX 포함 추가 스윕 404 draws 예외 0.
- **뷰어 스테이지 좌우 비교**(`.work-b180/out/cmp_side_full.png`·`cmp_side_zoom.png`·`cmp_side_bounds.png`, 뷰어 390×844 `dagger_dual` `FLURRY` VFX ON, 좌 v6.4.8 / 우 v6.4.9 · 원본 `out/viewer_{before,cand}/`):
  - `t=0.25`: 좌 칼날 ↘(165°) → 우 칼날 ↖ 위왼(345°), 팔·주먹 동일.
  - `t=0.30`: 좌 칼날 → 오른쪽(95°) → 우 칼날 ← 왼쪽(275°), 가슴 앞 수평, 주먹·팔 동일.
  - `t=0.34`(임팩트): 좌 포멜 ↙·칼날 ↗(45°) → **우 포멜 ↗·칼날 ↙(225°)** — 주먹(45°)·전완·어깨·몸통·호(`−190.2°` 아래→위 오른쪽)·스파크(0.36) 모두 좌와 동일.
  - `t=0.36`(반동): 좌 칼날 ↗(45°) → 우 칼날 ↙(225°), 스파크 위치(호 끝 앞위) 동일.
  - 경계 `t=0.20` 동일 · `0.22` 좌 ↓오른쪽(141.1°)→우 ↖ 위왼(321.1°) · `0.395` 좌 ↓오른쪽(20°)→우 ↙ 아래왼(200°) · `0.40` 동일(둘 다 → 오른쪽 100.7°).
- **밀집 시퀀스**(0.18→0.43, 0.00625s 간격 41샘플): 창 안(0.2175~0.3925) 스텝 최대 16.0°/샘플, 180° 팝 0 — 314.6→345.0→…→225.0→225.0→200.0. 켜짐(0.2112→0.2175)은 windup(0.18→0.25, 127→345)의, 꺼짐(0.3925→0.3987)은 복귀(0.395→0.43, 200→238)의 빠른 손목 회전 안에 놓여 한 번의 비틀기로 흡수.
- **확인샷/산출**: `.work-b180/out/full_{before,cand}.png`·`zoomB_{before,cand}.png`(gripB 1.45× 타일)·`zoomB_seq_{before,cand}.png`·`full_seq_{before,cand}.png`(0.16→0.43 16컷)·`vfx_{before,cand}.png` · 뷰어 스테이지 16컷×2 `out/viewer_{before,cand}/*.png`.
- 보고서: `.work-b180/out/verify_report.json`, `.work-b180/out/hash_report.json`, `.work-b180/out/pose_diff.json`, `.work-b180/out/viewer_{before,cand}/viewer_shots.json`.
---

### 7.9 v6.4.10-class4 검수(`dagger_o` 상시 역수 · `FLURRY`/`CROSS_DAGGER` B 밑→위 · `DASH` 방패/닌자/텔레포트/고개 · 클로 VFX 1.5× · `SWORD_TIP` 수정)
- **스윕**(17애니×10로드아웃, headless Chromium, 미니앱 뷰어 390×844·360×800): UI 클릭 **170** `#errMsg` 0 · API `drawAt` **850**(VFX 포함) 예외 0 · 비유한 0 · 콘솔/페이지 오류 0 · 4xx 0 · 가로넘침 0 · 버튼 <44px 0. (`out/verify_report.json`)
- **드리프트**(17×10×61=10,370 샘플 `poseInfo`): `handF−weapon` 0.000°(8,174) · 양손 B 0.000°(2,989) · 활 F −90°(1,037) · 시위 손 0.000°(244) · **`dagger_o` B `handB−off−180` 최대 0.1°(반올림)= 0.000°**(1,220 샘플) — **전 애니·전 프레임 역수 고정, 중간 반전 0**. 비고정 쌍 목록은 v6.4.9 와 동일(클로 무주먹·WALK_2H 등 무기 뒤 11쌍).
- **픽셀 해시 회귀(v6.4.9 → v6.4.10, 17모션×10로드아웃×5시점=850, VFX 제외)**: 변경 **195** = ① `dagger_dual` 로드아웃 × 11애니(CAST·DIE·HIT·IDLE·SHOOT·SLASH_1H·THRUST_1H·WALK_1H·WALK_2H·FLURRY·CROSS_DAGGER) 55 ② `FLURRY`/`CROSS_DAGGER` × 기본 보조 `dagger_o` 4로드아웃(bow_quiver·great·spear·staff) 40 ③ `DASH_1H` × 10로드아웃 50 ④ `DASH_2H` × 10로드아웃 50 — **그 외 655 샘플 해시 동일**(`sword_shield`·`claw`·`spear`·`bow`·`staff`·`wand_grimoire`·`wand_shield`·`great` 의 `IDLE`·`WALK_1H`·`SLASH_1H`·`FLURRY`(보조단검 미표시 로드아웃)·`CAST` 등). (`out/hash_report.json`)
- **VFX 스윕**(`FLURRY`·`CROSS_DAGGER`·`DASH_1H`·`DASH_2H` × `dagger_dual`/`claw`/`staff`/`wand_grimoire`/`wand_shield`, 각 101-t): 18조합 × 101 = 1,818 draw 예외 0 · 비유한 0.
- **3× 손 픽셀 확인**: `.work-v6410/out/fist3x_flurry.png`(`FLURRY` 0.271/0.30/0.33/0.36), `fist3x_cross.png`(`CROSS_DAGGER` 0.00/0.06/0.11/0.16/0.21/0.37/0.53/0.68) — 전부 **엄지 쪽 = 포멜(다이아몬드 자루 끝), 새끼 쪽 = 칼날**.
- **뷰어 스테이지(실제 미니앱 390×844 · VFX ON)**: `out/v_cand_flurry/` 22컷 —
  - `FLURRY` 0.25(↓↙ 202°)·0.27(f8, ↓↙ 186°)·0.30(f9, ↘ 120° + 발밑을 지나는 초승달)·**0.33(f10, → 90°, 밝은 앞날이 칼끝과 만남)**·0.34(f10, → 86° + 초승달 완성)·0.36(↗ 74°)·0.395(↗ 62° + 임팩트 스타버스트) · 0.25/0.27/0.30/0.33/0.34/0.36/0.395 `_z15`(1.5×) · F1 0.16 · F3 0.52.
  - `CROSS_DAGGER` 0.11(↓↙ 215°)·0.16(↘ 125°)·0.19·**0.21(X 교차 + X자 호)**·0.37(35°)·0.53(140°).
- **DASH 확인샷**: `out/v_cand_dash/` 20컷 — `sword_shield`/`dagger_shield` 0.00·0.25(방패 +16°·눈 위로), `dagger_dual`/`claw` 0.00·0.25(양팔 뒤로 닌자 대시), `DASH_2H` great/spear 0.00·0.25(고개 56°), `staff` 0.00/0.10/0.17/0.22/0.27/0.30/0.36/0.44(텔레포트 8컷)·`wand_grimoire` 0.30·`wand_shield` 0.08. 이전(v6.4.9) 비교: `out/v_before_shield/DASH_sword_0.png`·`out/shield_zoom_before.png`·`out/shield_zoom_big.png`.
- **목 이음새 3×**: `out/seam_before.png` → `out/seam_after1.png`(DASH_1H great t0 · DASH_2H spear 0.25) — 얼굴 목축이 몸통 목선과 정렬(angH 56°), 깃 위로 뜬 틈 없음.
- **CAST 완드/지팡이**: `out/cast_before.png` → `out/cast_after.png`(0.32 차지 링·별이 완드 보석 위, 0.56 방출 플래시 칼끝 일치; 지팡이·마도서·방패 동일).
- **클로 VFX**: `out/clawvfx_before.png` → `out/clawvfx_after3.png`(SLASH_1H 0.24 · FLURRY claw F1 0.16/B 0.34 · CROSS claw 0.21) — 3줄 굵기 12·간격 25.5·길이 290.
- **미니앱**: `f5185b12-8d14-4281-bf58-6e8f68ab1281` 갱신 완료(새 `seen` `p9RhbEo0UQoG_WG6PaKsSgaO8CQVfBUK5mCTdLKEyHds`).

### 7.10 v6.4.11-class4 검수(`DASH` 고개 −16° · `clawScratchInto` 확대)
- **스윕**(17애니×10로드아웃, headless Chromium, 미니앱 뷰어): UI 클릭 **170** `#errMsg` 0 · API `drawAt` **850**(VFX 포함) 예외 0 · 비유한 0 · 콘솔/페이지 오류 0 · 4xx 0 · 390×844·360×800 가로넘침 0 · 버튼 <44px 0(41개). 엔진·부제 `v6.4.11-class4`. (`out/verify_report.json`)
- **VFX 스윕**(`FLURRY`·`CROSS_DAGGER` × dagger_dual/claw/staff/wand_grimoire/wand_shield, `DASH_1H`/`DASH_2H` mage 3종 & dagger_dual/claw, `SLASH_1H`/claw — 19조합 × 101 = 1,919 draw): 예외 0 · 비유한 0.
- **포즈 수치 diff**(17×10×61=10,370 샘플 `poseInfo`): 달라진 것은 **14쌍 = `DASH_1H`·`DASH_2H` × 비마법사 7로드아웃의 `ang.head` 뿐**(−30°), 나머지 필드·좌표·다른 15모션·마법사 3로드아웃(`mage_keys`) 0 diff. (`out/pose_diff.json`)
- **픽셀 해시 회귀(VFX OFF, v6.4.10 → v6.4.11, 850샘플)**: 변경 **70 = `DASH_1H`·`DASH_2H` × 7로드아웃 × 5시점**. 나머지 780 해시 동일 ⇒ 다른 15모션·마법사 DASH 픽셀 동일. VFX ON 해시: 변경 **78** = 위 70 + `FLURRY`/`CROSS_DAGGER`/`SLASH_1H` × `claw`(각 0.25·0.50·0.75) 뿐 — 클로 외 다른 로드아웃·다른 모션 VFX 무변. (`out/hash_report.json`, `out/hash_vfx_report.json`)
- **드리프트**: v6.4.10 과 동일(최대 `handF−weapon` 0.000 / 양손 B 0 / 활 −90 / 시위 0 / `dagger_o` 역수 180±0.1 반올림; `DIE` `wpn_drop`·클로 무주먹만 예외).
- **목 이음새**: 2× 확대 비교 `out/seam_final_3x.png`(before 14° | final −16° | old −34° — DASH_1H sword_shield helm0/1 · claw 0.25 · DASH_2H great helm0/1 · spear 0.25 helm1): final 전부 턱이 깃 윗단을 덮음. 배경 `#ff00ff` 폐색 배경(뚫린 틈) 검사 `out/gap_final_*.png` → **0px**(before 도 0). 뷰어 스테이지 `out/vf_dash/` 12컷 — DASH_1H claw 0/0.25 · sword_shield 0/0.25 · dagger_dual 0.25 · staff 0.10/0.33 · wand_shield 0.09 · DASH_2H great 0/0.25 · spear 0.25 · wand_grimoire 0.30: 눈이 앞을 봄(angH 24~29°), 마법사 텔레포트 무변.
- **클로 VFX 뷰어 스테이지**: `out/vf_claw/` 12컷(1.0× 7컷 + 0.8× 5컷) — `SLASH_1H` 0.16/0.24 · `FLURRY` 0.16(F1)·0.34(B)·0.52(F3) · `CROSS_DAGGER` 0.21(X 교차)·0.37. before 비교 `out/vb_claw/`. 1.0×에서 `SLASH_1H` 는 완전히 화면 안(끝 (388,−56)), FLURRY/CROSS 는 우측 끝이 경계 밖, 0.8× 에서 전체 확인.
- **미니앱**: `f5185b12-8d14-4281-bf58-6e8f68ab1281` 갱신(새 `seen` — 최종 보고 참조).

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
- 포즈 수정(`DASH_1H` 방패돌격, `DASH_2H`, `THRUST_1H/2H/SPEAR`, `SHOOT` 손 회전, 보조무기 가드 오버레이, v6.4.4 `FLURRY`·`CROSS_DAGGER` 타격대 상향·`SWEEP_SPEAR` 대형화)은 **키프레임 값 수정 + 조건부 오버레이**다. 게임 쪽 통합 시 같은 `DATA.anims` 값과 `applyEquipPose` 를 그대로 옮긴다.
- **v6.4.4 추가 통합 필수**: ① `fistAngles()` + 상수 3개(주먹↔무기 고정, 6.1 (11)) — 게임 `HERO_RIG` 의 `PH` 도 반드시 이걸 쓰게 바꿔야 한다. ② `FLURRY.claw_keys`·`CROSS_DAGGER.claw_keys` + `evalKeysArr/poseAtTa` 분기(6.1 (12), 6.3). ③ `clawScratchInto` + `vfxState`/`drawVfx` 클로 스크래치(6.1 (13)). ④ `SWEEP_SPEAR`·`FLURRY`·`CROSS_DAGGER` 키 값(6.2). ⑤ 창 등 긴 무기의 큰 스윕은 뷰어 기본 확대(1.0×)에서 오른쪽 끝이 조금 잘릴 수 있다 — 필요하면 뷰어 축소(0.7×)로 확인.
- 미니앱 뷰어는 Android 성능을 위해 단순 회전 드로잉을 쓴다(브레이서-전완 정렬·손목 고정은 엔진과 동일).
- **v6.4.6 추가 통합 필수**: ① `FLURRY`·`CROSS_DAGGER` 의 `keys`·`claw_keys` 전체 교체(§6.4) + **반동 키 0.215·0.395** 포함 ② 두 애니 `freeze: null`(v1.0.19 게임 엔진의 `FLURRY.freeze` 이중 차감 되감김도 함께 해소) ③ `version: '6.4.6-class4'` ④ `arcInto`·`clawScratchInto`·`fistAngles`·`poseAtTa` 는 v6.4.5 그대로(수정 없음). 게임 쪽 `HERO_RIG` 도 `animTa` 가 `freeze` 를 쓰므로 두 애니 `freeze` 를 반드시 `null` 로 옮긴다.
- **v6.4.7 추가 통합 필수**: ① `SLOT.dagger_o` 에 **`rot: 180`** ② `vfxState()` 의 `offTip` 을 `rot(SWORD_TIP[off], SLOT[off].rot)` 으로 (§6.5 (2)) ③ `poseInfo().ang.off` 에 `+ SLOT[off].rot` (§6.5 (3)) ④ `FLURRY` B 키·`claw_keys` B, `CROSS_DAGGER` F/B 키·`claw_keys` 값 교체(§6.5 (4)) ⑤ `version: '6.4.7-class4'` + 뷰어 부제. `fistAngles()`·`arcInto`·`clawScratchInto`·`swordFrame` 은 **무수정**. 게임 VFX 가 보조단검 칼끝 좌표를 따로 계산한다면 `swordB.ang + 180°` 로 써야 한다.
- **v6.4.10 추가 통합 필수(최종)**: ① `SLOT.dagger_o` 를 **`rot: 180`** 으로 되돌리고 `OFF_BLADE_FLIP`·`offBladeFlipAt`·`pose.offBladeFlip`·`offFlip`·`poseInfo` 의 `offBladeFlip` 항을 **모두 삭제**(§6.8 (1)) — `handB − ang.off = 180°` 전 프레임 고정. ② `FLURRY` `keys` B `wristB` 0.215/**262**·0.250/**233**·0.300/**155**·0.340/**169**·0.360/**181**·0.395/**228** + **0.33 키 신설(lin, 0.30/0.34 보간 자세 + `wristB 170`)** (§6.8 (2)). ③ `CROSS_DAGGER` `keys` B `wristB` 0.060/**225**·0.110/**210**·0.160/**195**·0.210/**250**·0.270/**250**·0.370/**200**·0.530/**210** + `vfx.swings` B 창 **`[0.13, 0.21, "B"]`** (§6.8 (3)). ④ `DASH_1H`·`DASH_2H` `keys` 의 `head` 전 키 **14**; `DASH_1H.shield_pose` `{armB_upper 94, armB_fore 30, shield_dx −40, shield_dy 30, shield_ang −98}`; `DASH_1H.ninja_pose` `{armF_upper −50.5, armF_fore −18, wristF 0, armB_upper −8.5, armB_fore −8, wristB 170}`; `DASH_1H`/`DASH_2H` `mage_keys`(8키) + `isMageEquip()`·`teleportAt()`·`poseAtTa`/`applyEquipPose` 분기·`drawAnim` 알파/가로압축·`vfxState` dash 텔레포트 분기 (§6.8 (4)). ⑤ `clawScratchInto` 1.5× (`min(290, max(200, L*0.80))`·간격 ×1.5·`w 12`·`bulge 0.17`) (§6.8 (5)). ⑥ `SWORD_TIP.wand [0,−230.74]`·`claw [18.19,−183.53]`·`claw_off [−18.19,−183.53]` (§6.8 (6)). ⑦ `version: '6.4.10-class4'` + 뷰어 부제. **v6.4.9 항목 ①~④는 전부 무효(삭제)**; v6.4.8 항목 ②(FLURRY/CROSS B wristB)·①(rot 0)은 v6.4.10 값으로 대체. `fistAngles`·`arcInto`·`clawScratchInto`(구조)·`swordFrame`·`fistAngles`·다른 9종 무기는 v6.4.9 그대로.
- **v6.4.9 추가 통합 필수(최종)**: [v6.4.10 에서 폐기 — ①~④ 모두 §6.8 로 대체] ① `OFF_BLADE_FLIP = { FLURRY: [[0.215, 0.395]] }` + `offBladeFlipAt(anim, ta)` + `evalAnim()` 에서 `if (offBladeFlipAt(anim, ta)) pose.offBladeFlip = 1;` (§6.7 (1)) ② `drawCharacter()` 보조무기 드로우를 `const offFlip = (off === 'dagger_o' && pose.offBladeFlip) ? 180 : 0; P(off, F.swordB.p, F.swordB.ang + offFlip);` 로 ③ `poseInfo().ang.off` 에 `((eq.off === 'dagger_o' && rp.pose.offBladeFlip) ? 180 : 0)` 추가(선택·판독기 정합) ④ `version: '6.4.9-class4'` + 뷰어 부제. **`SLOT.dagger_o.rot: 0`·`FLURRY`/`CROSS_DAGGER` `keys`·`claw_keys`·`fistAngles()`·`swordFrame`·`vfxState()`·`arcInto`·`clawScratchInto` 는 v6.4.8 그대로 무수정.** 게임 VFX 가 보조단검 칼끝을 따로 계산할 때 창 안에서도 v6.4.8 좌표(호 끝·플래시)를 그대로 쓴다(칼 그림 끝만 반대쪽).
- **v6.4.8 추가 통합 필수**: ① `SLOT.dagger_o` 를 **`rot: 0`** 으로(v6.4.7의 `rot: 180` 제거) ② `FLURRY` B `wristB` 0.215/**465**·0.250/**450**·0.300/**360**·0.340/**390**·0.360/**390**·0.395/**450**, `CROSS_DAGGER` B `wristB` 0.060/**460**·0.110/**445**·0.160/**390**·0.210/**430**·0.270/**430**·0.370/**380**·0.530/**390** (§6.6 (2)) ③ `version: '6.4.8-class4'` + 뷰어 부제 ④ v6.4.7 통합 항목 ②③(`vfxState` `offTip` 의 `rot(SWORD_TIP[off], SLOT[off].rot)`, `poseInfo().ang.off` 의 `+ SLOT[off].rot`)은 유지해도 `rot: 0` 이라 0°로 동일 — 게임 VFX 가 보조단검 칼끝을 따로 계산할 때 v6.4.7 문서의 `swordB.ang + 180°` 는 **쓰지 않는다**(`swordB.ang + 0°`). `claw_keys`·F 키·`arcInto`·`clawScratchInto`·`fistAngles` 는 v6.4.7 그대로.
- **v6.4.7 통합 항목 중 대체된 것**: ① `rot: 180` → v6.4.8 `rot: 0`, ④ B `wristB` 값 → v6.4.8 표. 나머지(②③ ⑤)는 유효.
- **v6.4.11 추가 통합 필수(최종)**: ① `DASH_1H`·`DASH_2H` `keys` 의 `head` 전 키 **−16** (14 → −16; `angH 26/29/26`, `24/27/24`) — 다른 값·오버레이·`mage_keys` 무변. ② `clawScratchInto`: `Ls = min(440, max(360, L*1.05))`, `bulge ±Ls*0.20`, lanes `CLAW_SCRATCH_OFF*2.0`, `w 17.5`, 시작점 전방 이동 `clearX = max(swordFrame(anim,t1).torso.p[0]+105, .head.p[0]+110)` (§6.9 (2)). ③ `version: '6.4.11-class4'` + 뷰어 부제. v6.4.10 항목은 전부 유효(대체 없음).
- 3차 FLURRY 임팩트(x 518)·호 상단은 뷰어 기본 1.0× 에서 끝·상단이 1~수 px 접근/접침 — 큰 스윕 공통 사항이며 0.8× 이하에서 전체가 보인다. v6.4.7 `FLURRY` 2타(역수 상승) 호는 R 362 · 스윕 190° 로 발밑 지면선을 수~十 px 지난다(칼끝 자체는 지면 위 y −17.5, 0.8×·1.0× 확인샷 정상).
