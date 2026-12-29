# 장비·티어 전체 인벤토리 — `v2/hero/`

> **기준**: `hyeongi-kim/abyss-shards-ota` `main` 커밋 `fe79c3b` (2026-12-28 12:31 KST, 라이브 `v1.0.18.1`) — **읽기 전용 조회, `main` 무수정**
> **조회 시각**: 2026-12-30 03:30~03:38 KST
> **방법**: GitHub Git Trees API(recursive, `truncated=false`)로 `v2/hero/` 전체 blob 목록·바이트 크기 수집 → 1,062장 전부의 PNG IHDR 해상도 실측 → 코드·슬롯 사실은 `fe79c3b:index.html`(라이브 번들, 1,442,006 B, manifest `v1.0.18.1`)의 `SD2_L4F`·`SD2_L4F_FAMILY`·`sd2L4fAtkSet`·`drawSd2HeldWeapon`·렌더 합성 순서를 grep으로 확인. 추측 항목은 "추정"으로 표시했다.

---

## 0. 한눈 요약

| 항목 | 값 |
|---|---|
| `v2/hero/` 총 파일 | **1,062장** (루트 22 + 하위 6폴더 1,040) |
| 활성 공격 레이어 세트 `sd2_l4f/` | **324장** = 6무기(단검·한손검·대검·도끼·창·활) × 남/여 (남 157 + 여 167) |
| `sd2_l4f/` 안에서 규격 대비 누락 | **2장** — `f_dagger_hair_moon.png`, `f_dagger_hair_sakura.png` |
| `sd2_l4f/`에 아예 없는 세트 | **지팡이(staff)** 남 26 + 여 28 = 54장, **주먹(fist)** 남 22 + 여 24 = 46장, **idle/walk 4f 세트** 92장 |
| `art/incoming-*` 크로마키 브랜치 총계 | **504장** (그중 `main` 반영 324 = 6무기 l4f, **미반영 180** = m_staff 26 + f_staff 16 + fist 46 + idle/walk 92) |
| 추가 생성 필요 | **f_staff 잔여 12장** (base·base_mannequin·armor 4·cape cloth/leather·helm 4) + (선택) f_dagger 유료 헤어 2장 |
| 라이브 코드가 아는 무기 세트 | 6종뿐 — `SD2_L4F`에 `staff` 키 없음(지팡이는 legacy `sd2/{g}_atk_staff_0..2` 폴백) |
| 방패 자산 | `sd2_l4f/{g}_sword_shield.png` **2장(성별 1장씩, 티어 없음)** + legacy 루트 `{g}_weapon_shield.png` 2장 — **한손검 전용** |
| 기준 `main`에서 바뀐 것 | 없음 (`main` = `fe79c3b` 그대로) |

---

## 1. 폴더별 파일 수 집계 표

| 폴더(`v2/hero/` 하위) | 파일 수 | 포맷 | 라이브(v1.0.18.1) 사용 | 비고 |
|---|---:|---|---|---|
| 루트 `v2/hero/{g}_weapon_*.png` | 22 | 244×320 **단일 프레임** | **사용 중** — idle/walk 손에 든 무기 레이어(`layer_` 키) | 11종 × 남/여 |
| `sd2/` | 70 | 공격 3프레임 각각 별도 파일(무기별 가변 크기) + 단일 포즈 11장(남 202×226 / 여 211×220) | **사용 중** — legacy 3프레임 공격(`atk_*_0..2`)·기본 포즈·l4f 미적용 시 폴백 | 지팡이·주먹 포함 8클래스 |
| `sd2_l4f/` | **324** | **4프레임 가로 시트**, `4×Wc × Hc` (무기·성별마다 Wc/Hc 다름) | **사용 중** — 공격 4f 레이어드 세트(주 경로) | 6무기 × 남/여 |
| `sd2_man/` | 220 | 단일 프레임, 남 202×226 / 여 211×220 | **사용 중** — 만니킨 몸·헤어·표정 11포즈(공격 외 포즈 + 만니킨화) | 남 99 + 여 121 |
| `sd2_mix/` | 42 | 단일 프레임, `sd2` 공격 프레임과 동일 크기 | 사용 — legacy 공격의 장비 마스크(`mask_{g}_atk_{w}_{0..2}`) | 7무기(주먹 없음) |
| `sd2_mod/` | 288 | 단일 프레임(helm만 세로 연장) | 폴백 전용 — `sd2_vivid` 없을 때 장비 레이어 | 구형·폐기 대상 |
| `sd2_vivid/` | 96 | 단일 프레임, 남 202×226 / 여 211×220 | **사용 중** — idle/walkpose/atkpose/hit 4포즈 장비 레이어 | 구형 `sd2_mod` 대체 |
| **합계** | **1,062** | | | |

### 포즈/모션 축

| 폴더 | 모션/포즈 키 | 프레임 수 |
|---|---|---:|
| `sd2_l4f/` | 공격 1종(`atk`) — 무기별 고유 4프레임 시트 1장에 전 프레임 포함 | 4 |
| `sd2/{g}_atk_{w}_*.png` | 공격(무기·주먹마다 `0,1,2`) | 3 |
| `sd2/{g}_{pose}.png` · `sd2_man/` | `idle, walkpose, atkpose, hit, walk_0..3, jump, fall, die` | 11포즈(각 1장) |
| `sd2_mod/` | `idle, hit, atkpose` (walkpose는 v1.0.12 삭제) | 3포즈 |
| `sd2_vivid/` | `idle, walkpose, atkpose, hit` | 4포즈 |
| `sd2_mix/` | `atk_{w}_{0..2}` 마스크 | 3 |
| 루트 `{g}_weapon_*` | idle/walk 손 무기(단일 정지 이미지) | 1 |
| `art/incoming-idle-walk` (미병합) | `idle`, `walk` (무기 토큰 없는 포즈 세트) | 1(포즈별 시트 1장, 1344×756 원본) |

---

## 2. 전체 장비 품목 매트릭스

### 2.1 `sd2_l4f/` — 성별 × 무기 × 슬롯 × 티어 (핵심 표)

명명: `{g}_{weapon}_{slot}_{variant}.png` / 단독 슬롯은 `{g}_{weapon}_base.png`, `_man.png`, `_shield.png`.
`base` = **몸+무기 합본(폴백용)**, `man` = **무기 없는 만니킨 몸**(분리 무기 레이어를 얹는 기준 층). (근거: `sd2L4fAtkSet` 주석 "#12264 만니킨 몸 + … 없으면 기존 base 시트로 폴백", 렌더 합성 `l4f.man || l4f.base`)

| 키 | 1프레임 Wc×Hc | 시트 = 4×Wc × Hc | base | man | armor (4) | cape (4) | helm (4) | face (3) | hair | weapon (4) | shield | 합계 |
|---|---|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| `m_dagger` | 298×263 | 1192×263 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | 0 | 26 |
| `f_dagger` | 308×261 | 1232×261 | 1 | 1 | 4 | 4 | 4 | 3 | **5 (moon/sakura 없음)** | 4 | 0 | 26 |
| `m_sword` | 390×263 | 1560×263 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | **1** | 27 |
| `f_sword` | 346×265 | 1384×265 | 1 | 1 | 4 | 4 | 4 | 3 | 7 | 4 | **1** | 29 |
| `m_great` | 454×297 | 1816×297 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | 0 | 26 |
| `f_great` | 558×322 | 2232×322 | 1 | 1 | 4 | 4 | 4 | 3 | 7 | 4 | 0 | 28 |
| `m_axe` | 460×286 | 1840×286 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | 0 | 26 |
| `f_axe` | 424×300 | 1696×300 | 1 | 1 | 4 | 4 | 4 | 3 | 7 | 4 | 0 | 28 |
| `m_spear` | 400×262 | 1600×262 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | 0 | 26 |
| `f_spear` | 394×271 | 1576×271 | 1 | 1 | 4 | 4 | 4 | 3 | 7 | 4 | 0 | 28 |
| `m_bow` | 248×255 | 992×255 | 1 | 1 | 4 | 4 | 4 | 3 | 5 | 4 | 0 | 26 |
| `f_bow` | 264×264 | 1056×264 | 1 | 1 | 4 | 4 | 4 | 3 | 7 | 4 | 0 | 28 |
| **소계** | | | 12 | 12 | 48 | 48 | 48 | 36 | 70 | 48 | 2 | **324** |

※ Wc×Hc는 라이브 번들 `SD2_L4F[key].Wc/Hc`와 12키 전부 일치(예: `m_sword` Wc 390·Hc 263). 시트 실측 폭 = 4×Wc, 높이 = Hc.
※ 남 157장 / 여 167장. `sd2_l4f` 12세트 안의 모든 파일은 같은 (g,w) 세트에서 **동일 캔버스**임을 324장 IHDR로 확인.

### 2.2 슬롯·변형 규격 (`sd2_l4f` 및 신규 l4f 파츠 공통)

| 슬롯 | 변형(티어) | 개수 | 비고 |
|---|---|---:|---|
| `armor` | `cloth`, `leather`, `light`, `plate` | 4 | 4계열 |
| `cape` | `cloth`, `leather`, `light`, `plate` | 4 | `sd2_vivid`도 같은 4계열 |
| `helm` | `cloth`, `leather`, `light`, `plate` | 4 | |
| `face` | `base`, `crimson`, `emerald` | 3 | `SD2_L4F_FACES`·`SD2_MAN_FACES` 동일 |
| `hair` | 공용 `base`, `celestial`, `navy`, `silver`, `wolf` (5) + **여캐 전용** `moon`, `sakura` (2) | 남 5 / 여 7(단검만 5) | 코드 상수 `SD2_L4F_HAIRS`(5) / `SD2_MAN_HAIRS_F`(7) |
| `weapon` | `c`, `e`, `i`, `t` | 4 | 등급 등급 `gi` → `gi≤1: c`, `≤3: e`, `≤5: i`, 그 외 `t` (라이브 코드 `wk3` 식) |
| `shield` | 없음(성별 1장) | 1 | **한손검(`sword`) 전용**, 티어 변형 0 |
| `base` / `man` | 없음 | 각 1 | 합본 폴백 / 무기 없는 만니킨 |
| (l4f 무기 외) | staff · fist | 없음 | 미구축(§4) |

### 2.3 그 외 폴더 매트릭스

**루트 `v2/hero/{g}_weapon_*.png` — 11종 × 2성별 = 22장 (244×320, 단일 프레임)**

| 성별 | 무기 레이어 | 개수 |
|---|---|---:|
| m / f (각각) | `weapon_axe`, `weapon_bow`, `weapon_daggers`, `weapon_daggers_main`, `weapon_daggers_off`, `weapon_greatsword`, `weapon_shield`, `weapon_spear`, `weapon_staff`, `weapon_sword`, `weapon_sword_shield` | 11 |
| 합계 | | 22 |

- `weapon_sword_shield` = 합본, 렌더러는 `weapon_sword` + `weapon_shield`로 나눠 그린다.
- `weapon_daggers` = 합본, 렌더러는 `weapon_daggers_main` + `weapon_daggers_off`로 나눠 그린다(티어 변형 없음).
- `weapon_staff`는 **여기(루트)에만** 남·여 모두 존재.

**`sd2/` — 70장 (남 35 + 여 35)**

| 축 | 값 | 성별당 | 비고 |
|---|---|---:|---|
| 공격 3프레임 | `atk_{sword,great,axe,spear,bow,staff,dagger,fist}_{0,1,2}` | 24 | 8클래스, 프레임별로 **다른 파일 크기** |
| 단일 포즈 11 | `idle, walkpose, atkpose, hit, walk_0, walk_1, walk_2, walk_3, jump, fall, die` | 11 | 남 202×226 / 여 211×220 |

**`sd2_mix/` — 42장**: `mask_{g}_atk_{w}_{0,1,2}` (m/f × 7무기 `axe, bow, dagger, great, spear, staff, sword` × 3). **주먹 마스크 없음.** 크기는 `sd2` 같은 무기 공격 프레임과 동일.

**`sd2_man/` — 220장**: `{g}_{man | hair_{style} | face_{style}}_{pose}.png` × 11포즈.

| 성별 | 슬롯 | 슬롯 수 | 파일 수 |
|---|---|---:|---:|
| m | man 1 + face 3 (`base, crimson, emerald`) + hair 5 (`base, celestial, navy, silver, wolf`) | 9 | 99 |
| f | man 1 + face 3 + hair 7 (`+ moon, sakura`) | 11 | 121 |

**`sd2_mod/` — 288장 (구형)**: `{g}_{line}_{variant 0..3}_{part}_{pose}` = 2성별 × 4계열(`cloth, leather, light, plate`) × 4변형(`0..3`) × 3파츠(`armor, cape, helm`) × 3포즈(`atkpose, hit, idle`). armor·cape는 202×226/211×220, **helm만 202×271/211×265**. `walkpose` 96장은 v1.0.12에 삭제됨.

**`sd2_vivid/` — 96장**: `{g}_{line}_{part}_{pose}` = 2 × 4계열 × 3파츠(`armor, cape, helm`) × 4포즈(`idle, walkpose, atkpose, hit`). 무기 레이어 없음.

---

## 3. 파일 수 집계 표 (상세)

| 구분 | 슬롯/종류 | 남 | 여 | 합계 |
|---|---|---:|---:|---:|
| sd2_l4f | base | 6 | 6 | 12 |
| sd2_l4f | man | 6 | 6 | 12 |
| sd2_l4f | armor (4티어 × 6무기) | 24 | 24 | 48 |
| sd2_l4f | cape (4티어 × 6무기) | 24 | 24 | 48 |
| sd2_l4f | helm (4티어 × 6무기) | 24 | 24 | 48 |
| sd2_l4f | face (3종 × 6무기) | 18 | 18 | 36 |
| sd2_l4f | hair 공용 5종 × 6무기 | 30 | 30 | 60 |
| sd2_l4f | hair 여캐 전용 moon·sakura (5무기, dagger 제외) | 0 | 10 | 10 |
| sd2_l4f | weapon (4티어 × 6무기) | 24 | 24 | 48 |
| sd2_l4f | shield (sword 전용) | 1 | 1 | 2 |
| **sd2_l4f 소계** | | **157** | **167** | **324** |
| 루트 | `{g}_weapon_*` | 11 | 11 | 22 |
| sd2 | `atk_*_0..2` | 24 | 24 | 48 |
| sd2 | 단일 포즈 11 | 11 | 11 | 22 |
| sd2_man | man·face·hair × 11포즈 | 99 | 121 | 220 |
| sd2_mix | 마스크 7무기 × 3프레임 | 21 | 21 | 42 |
| sd2_mod | 4계열 × 4변형 × 3파츠 × 3포즈 | 144 | 144 | 288 |
| sd2_vivid | 4계열 × 3파츠 × 4포즈 | 48 | 48 | 96 |
| **총계** | | | | **1,062** |

---

## 4. 누락 항목 목록

### 4.1 `sd2_l4f/` 내부 규격 대비 누락 (2장)

| 누락 파일 | 세트 | 근거 |
|---|---|---|
| `f_dagger_hair_moon.png` | `f_dagger` | 여캐 다른 5무기(sword·great·axe·spear·bow)는 moon/sakura 보유(각 2/2), `f_dagger`만 0/2. `sd2_man/f_hair_moon_*` 11포즈는 존재. 라이브 코드도 `f_dagger`만 5종(`SD2_L4F_HAIRS`) 로드 — 유료 헤어 착용 시 단검 공격 자세에서만 해당 헤어 레이어 부재 |
| `f_dagger_hair_sakura.png` | `f_dagger` | 위와 동일 |

### 4.2 `sd2_l4f/`에 없는 무기·세트 (main 기준 0장)

| 세트 | 규격상 필요 수 | main 보유 | 미병합 브랜치 보유 | 추가 생성 필요 |
|---|---:|---:|---:|---:|
| **지팡이 `m_staff`** | 26 (base, man, armor 4, cape 4, helm 4, face 3, hair 5, weapon 4) | 0 | 26 (`art/incoming-l4f-staff-m`, 26/26 완전) | 0 |
| **지팡이 `f_staff`** | 28 (위 + hair moon/sakura 2) | 0 | 16 (`art/incoming-v119`) | **12** — `base`, `base_mannequin`, `armor_{cloth,leather,light,plate}`, `cape_{cloth,leather}`, `helm_{cloth,leather,light,plate}` |
| **주먹 `m_fist`** | 22 (무기 레이어 없음: man, armor 4, cape 4, helm 4, face 3, hair 5) | 0 | 22 (`art/incoming-fist`) | 0 |
| **주먹 `f_fist`** | 24 (위 + hair moon/sakura 2) | 0 | 24 (`art/incoming-fist`) | 0 |
| **idle / walk l4f 세트** (무기 토큰 없는 포즈 세트) | 92 (m idle 22 + m walk 22 + f idle 24 + f walk 24) | 0 | 92 (`art/incoming-idle-walk`, 92/92 완전) | 0 |
| **합계** | 54 + 46 + 92 = **192** | 0 | **180** | **12** |

- `sd2_l4f`에 지팡이·주먹·idle/walk 세트가 한 장도 없어서, 라이브 `v1.0.18.1` 번들에는 `SD2_L4F` 키가 6무기(`m/f_dagger, sword, great, axe, spear, bow`)뿐이다. `SD2_L4F_FAMILY`에는 `'지팡이': 'staff'` 매핑이 있으나 `SD2_L4F['m_staff']`가 없어 렌더러는 legacy `sd2/{g}_atk_staff_0..2` 3프레임 경로로 폴백한다.
- `art/incoming-v119`(f_staff 16장)는 `cape_light`, `cape_plate`, `face` 3, `hair` 7, `weapon` 4만 올라와 있다 → 위 12장 결손.

### 4.3 다른 폴더의 결손 (참고)

| 위치 | 결손 | 비고 |
|---|---|---|
| 루트 `{g}_weapon_*` | 주먹(맨손) 무기 레이어 없음 | 설계상 무기 없음 |
| `sd2_mix/` | `mask_{g}_atk_fist_{0..2}` 6장 없음 | `sd2/{g}_atk_fist_*`는 있음 |
| `sd2_l4f/` | 남캐 `hair_moon`, `hair_sakura` 없음 | 여캐 전용(`SD2_MAN_HAIRS_F`) 설계 — 누락 아님 |
| `sd2_l4f/` | 방패 티어 변형 없음(성별 1장) | §5·§6 참고 |
| `sd2_l4f/` | 왼손 단검(이도류 오프핸드) 분리 레이어 없음 | legacy 루트에만 `_daggers_main/_off` |
| `sd2_mod/` | `walkpose` 없음 | v1.0.12에 96장 삭제(구형) |

---

## 5. 명명 불일치·포맷 불일치 목록

| # | 위치 | 사례 | 규격과의 차이 | 비고 |
|---:|---|---|---|---|
| 1 | 루트 `v2/hero/` | `{g}_weapon_greatsword.png` | l4f는 `great` | 아키타입 토큰 불일치 |
| 2 | 루트 | `{g}_weapon_daggers.png` (+`_daggers_main`, `_daggers_off`) | l4f는 `dagger`(단수) | 복수형 + 합본/분리 3종 공존 |
| 3 | 루트 | `{g}_weapon_sword_shield.png` (합본) + `{g}_weapon_sword.png` + `{g}_weapon_shield.png` | l4f는 `{g}_sword_weapon_{t,i,e,c}` + `{g}_sword_shield` | 합본/분리 이중 규격 |
| 4 | 루트 | `{g}_weapon_staff.png` 있음, l4f `staff` 없음 | — | 유일하게 루트·sd2에만 있는 무기 |
| 5 | 루트 | 244×320 단일 정지 이미지 | l4f는 `4×Wc×Hc` 4프레임 시트 | 레거시 경로, 스케일 0.73 |
| 6 | `sd2/` | `atk_{w}_{0..2}` 프레임별로 크기가 다름 (예: `m_atk_sword_0` 258×235, `m_atk_bow_0` 294×230, `m_atk_staff_0` 264×220) | `sd2_l4f`는 세트 내 캔버스 통일 | 3프레임 각각 별도 파일 |
| 7 | `sd2/` vs `sd2_mix/` | `f_atk_fist_0..2`는 있는데 `mask_f_atk_fist_*` 없음 | 7무기 마스크와 짝이 안 맞음 | 주먹 공격은 마스크 경로 없음 |
| 8 | `sd2_mod/` | `{g}_{line}_{0..3}_{part}_{pose}` — 변형이 숫자 `0..3` | l4f 티어는 `cloth/leather/light/plate` 및 `c/e/i/t` | 4계열×8등급 중 4변형만 파일화 |
| 9 | `sd2_mod/` | `helm`만 202×271 / 211×265, armor·cape는 202×226 / 211×220 | 같은 포즈인데 캔버스 높이 상이 | `sd2_vivid`는 전 파츠 202×226 / 211×220 |
| 10 | `sd2_mod/` | `walkpose` 없음(3포즈) vs `sd2_vivid` 4포즈 | — | v1.0.12 삭제 |
| 11 | `sd2_l4f/` | `{g}_{w}_base.png`(합본), `{g}_{w}_man.png`(만니킨), `{g}_{w}_shield.png` — 슬롯 토큰 없이 접미사 | 장비 슬롯은 `_{slot}_{variant}` | `man`과 `base` 의미 구분 주의 |
| 12 | `art/incoming-*` 공통 | `l4f_{g}_{w}_{slot}` — `l4f_` 접두 + `base_mannequin`(→main `man`) | main l4f는 접두 없음, `man` | 반입 시 슬라이서가 이름 변환 |
| 13 | `art/incoming-dagger-ck` | `l4f_base_f_dagger.png` (여캐 `base`인데 `base`가 맨 앞, 남캐 `l4f_m_dagger_base.png` 없음) | `l4f_{g}_{w}_base` 규칙 위반 | female 전용 |
| 14 | `art/incoming-dagger-ck` | `l4f_m_dagger_man_nw.png` (남캐 `base`에 해당) | `base_mannequin`/`base` 규칙 위반, `nw` 뜻 미문서 | 추정: "no weapon" 계열 만니킨/합본 — 파일명만으로 확정 불가 |
| 15 | `art/incoming-dagger-ck` | `l4f_{g}_dagger_base_face_{f}.png`, `l4f_{g}_dagger_base_hair_{h}.png` (중간에 `base_` 삽입) | 다른 무기는 `l4f_{g}_{w}_face_{f}` | 얼굴·헤어만 규칙 다름 |
| 16 | `art/incoming-*` vs main | 원본 시트 전부 **1344×756** (프레임 336×756 × 4) | main `sd2_l4f`는 `4×Wc×Hc` (예: m_sword 1560×263) | 반입 시 `reclean_l4f.py`·`matte_lib.py`로 슬라이스·정규화 |
| 17 | `art/incoming-idle-walk` | `l4f_{g}_{idle|walk}_{slot}` — 무기 토큰 자리에 포즈 이름 | `<g>_<w>_<slot>` | 무기 무관 포즈 세트 |
| 18 | `art/incoming-fist` | `l4f_{g}_fist_*` — `weapon_*` 파일 없음 | 무기 4티어 없음 | 맨손 |
| 19 | `art/incoming-l4f-staff-m` | 디렉터리 `incoming/assets/l4f_ck/m_staff/` (여: `incoming/assets/v119_f_staff/`) | 경로 규칙 다름 | m_staff는 `ck` 하위, f_staff는 별도 루트 |
| 20 | `art/chromakey-test` | `incoming/assets/chromakey_test/l4f_f_fist_helm_leather.png` (디렉터리는 `chromakey_test`, 파일명은 `l4f_f_fist_*`) | 샘플 4장 | 검수 샘플, 병합 대상 아님 |
| 21 | `sd2_l4f` vs `sd2_man` | 여캐 헤어 7종 기준이 `sd2_man`은 전 여캐 적용, `sd2_l4f`는 dagger만 5종 | §4.1 | 코드도 dagger만 5종 로드 |
| 22 | `sd2_l4f` | `hair_*` 파일명 중 `skin/hair` 팔레트와 등급 무관 — `celestial/navy/silver/wolf/sakura/moon` | — | 표정·헤어는 모션별 레이어(티어 개념 없음) |

---

## 6. 리깅(`오른손 주무기 / 왼손 보조장비`) 전환 시 참고 포인트

### 6.1 현재 라이브(`v1.0.18.1`) 구조 — 파일·코드 사실

- **무기 클래스 7종**: `WEAPON_CLASS_LAYER = { 한손검: weapon_sword_shield, 대검: weapon_greatsword, 도끼: weapon_axe, 창: weapon_spear, 단검/쌍검: weapon_daggers, 활: weapon_bow, 지팡이: weapon_staff }` + 맨손(`fist`).
- **공격 경로(`sd2L4fAtkSet`)**: `key = g + '_' + fam`, `SD2_L4F[key]` 존재 + 착용 armor의 line 레이어 존재가 전제. 무기는 **한 장의 `weapon_{t,i,e,c}` 레이어**를 등급으로 고르고, 방패는 `st.shield`가 있을 때만 `l4fman_shield_{key}`를 합성(`sword`에만 존재).
- **합성 순서(뒤→앞)**: `cape → (man || base) → hair(투구 없을 때) → face → weapon(man일 때) → armor → helm → shield(man && shield)`. → 방패는 가장 앞, 무기는 몸·헤어·얼굴 위·갑옷·투구 아래.
- **방향**: l4f 시트는 오른쪽을 향해 그려져 있음(`heroFrameNativeFace`: `F.l4f → 1`). 구 3프레임 `sd2/atk_*`는 무기별 방향 플래그(`SD2_ATK_NATIVE_FACE`) 사용.
- **레거시 손 앵커(idle/walk 경로)**: `SD2_HAND = { m: { main: [67,161], off: [138,160] }, f: { main: [67,153], off: [143,153] } }`, 레거시 캔버스 244×320, 스케일 `SD2_WEAPON_SCALE = 0.73`, pivot x ≥ `SD2_LEGACY_MID_X`(131.5)면 `off` 앵커.
- **팔 명칭(렌더 코드 주석)**: `arm_l = viewer-left (weapon hand) · arm_r = viewer-right (shield / off-hand hand)` — 현재 2D 렌더는 **화면 왼쪽 팔 = 무기 손**, **화면 오른쪽 팔 = 방패/보조 손**.
- **리깅 프로토타입(spine-proto, 12-28, 독립 HTML·본게임 무수정)**: 27본. 무기 팔 `chest→upperArmR→forearmR→handR→weapon`, 방패 팔 `chest→upperArmL→forearmL→handL, forearmL→shield`. 웨이트: `weapon_*` = `weapon` 본 100%(handR 자식), `shield` = `shield` 본 100%(forearmL 자식). 재료는 `art/incoming-sword-ck` 남캐 19장(1344×756)의 프레임0에서 diff로 뜯어낸 파츠. → **프로토타입의 R/L 이름이 새 슬롯안(오른손 주무기 / 왼손 보조장비)과 이미 대응**하나, 한손검 1종만 검증됨.

### 6.2 무기별 `오른손 주무기 / 왼손 보조장비` 자산 매핑 현황

| 무기 클래스 | 오른손(주무기)으로 쓸 수 있는 자산 | 왼손(보조장비)으로 쓸 수 있는 자산 | 슬롯안과의 정합성 | 전환 시 작업 |
|---|---|---|---|---|
| **한손검 `sword`** | `{g}_sword_weapon_{t,i,e,c}.png` (4f, 4티어/성별) | `{g}_sword_shield.png` (1장/성별, **티어 없음**, 세로 방어 자세 고정 — `v1.0.14` 주석 "외형 전용") | ✅ 파일상 `주무기+보조(방패)` 분리 존재 | 방패 티어(보조장비 4티어) 필요 여부 결정 |
| **단검/쌍검 `dagger`** | `{g}_dagger_weapon_{t,i,e,c}.png` (4티어/성별) — **쌍단검 일체형 베이크**(분리 레이어 0장) | **없음** (l4f에 오프핸드 단검 레이어 0) | ⚠️ 개별 단검 이도류안과 불일치 | 왼손 단검 레이어 신규(티어별 또는 단품) + 오른손 레이어에서 왼손 분리 |
| **대검 `great`** | `{g}_great_weapon_{t,i,e,c}.png` (4티어/성별) — 양손 베이크 | 없음(방패 레이어 없음) | ✅ 양손·왼손 잠금과 일치 | 무기 레이어가 4f 프레임에 양손 포함 → 리깅 단독 파츠로는 재제작/교체 필요 |
| **도끼 `axe`** | `{g}_axe_weapon_{t,i,e,c}.png` | 없음 | ✅ 양손·왼손 잠금 | 위와 동일 |
| **창 `spear`** | `{g}_spear_weapon_{t,i,e,c}.png` | 없음 | ✅ 양손·왼손 잠금 | 위와 동일 |
| **활 `bow`** | `{g}_bow_weapon_{t,i,e,c}.png` | 없음 | ✅ 양손·왼손 잠금 (순수 활+시위) | 위와 동일 (화살·섬광은 별도 레이어로 분리됨) |
| **지팡이 `staff`** | **main l4f 0장** (미병합 m 26 + f 16, f 12장 미생성) | 없음 | ❌ 미구축 | 여캐 12장 생성 + 병합 후 리깅 파츠화 |
| **주먹 `fist`** | l4f 0장 (미병합 46장, `weapon_*` 레이어 자체가 없음) | 없음 | ❌ 미병합 | 병합 후 맨손/보조 없음으로 처리 |

- **레거시 루트 분리 자산**(244×320): `{g}_weapon_daggers_main.png` / `_daggers_off.png`, `{g}_weapon_sword.png` / `_weapon_shield.png` — idle/walk 손 무기로만 쓰이며 티어 변형 없음. 참고용으로만 활용 가능.
- **양손 4종 + 지팡이**: 방패/보조 레이어가 없음 → 왼손 슬롯 잠금안과 파일 구조가 이미 일치. 다만 `sd2L4fAtkSet`는 "armor 필수, helm·cape는 착용 시에만 요구"이고 방패는 `st.shield` 존재 시에만 합성하므로, 왼손 보조장비를 **방패 외(단검 등)로 일반화**하려면 `st.shield` 단일 슬롯 코드를 `offhand` 슬롯으로 확장해야 한다(코드 주석 `v1.0.14 한손검 전용 방패 분리 레이어`).
- **방패 1종·무티어**: 화면상 방패는 한손검 방어 자세 고정(세로). 리깅에서 왼손/전완에 부착해 회전시키려면 방패 단독 파츠(현재는 4f 프레임에 합성된 레이어)가 필요하다. `spine-proto`도 `shield`를 `forearmL` 자식으로 따로 두는 구조다.

### 6.3 리깅 전환 체크리스트(파일 근거)

1. **l4f 공격 시트는 리깅 파츠가 아니다** — 몸·장비·무기가 같은 프레임에 함께 그려진 완성 프레임(4프레임 가로 시트)이다. `spine-proto` NOTES: "시트들이 완성 캐릭터 + 슬롯 1개 교체 형태(플랫)라 픽셀 diff로 파츠 추출 → 변종 간 1~2px 안티앨리어스 드리프트, 무기 칼날 침식" → 12-28 결론이 **단독 크로마키 파츠 + 다각도/프레임 분리 시트**. 리깅에는 단독 파츠(무기·갑옷·망토·투구·헤어·표정·방패)가 필요하다.
2. **만니킨 기준 층**: `{g}_{w}_man.png`(무기 없는 몸)과 `sd2_man/` 11포즈(man·hair·face)가 리깅 바디 재료. `{g}_{w}_base.png`는 무기 포함 합본 폴백이라 리깅 기준층으로 부적합.
3. **2H 무기(great·axe·spear·bow)는 현 무기 레이어에 양손이 함께 베이크**되어 있다 → `handR` 단독 부착 시 팔이 겹친다. 상대 보고(12-30 03:26)에 따르면 `v6.4` 리깅에서 `SLASH_2H` 풀 백스윙 등 1H/2H 분리 모션을 진행 중(저장소 미검증).
4. **단검**: 쌍단검 일체형 1장뿐 → "오른손=개별 단검, 왼손=개별 단검" 이도류안에는 왼손 레이어·개별 단검 파츠가 새로 필요.
5. **방패**: 티어·각도 변형 없는 성별 1장(한손검 전용). 보조장비 슬롯의 티어/방향 자유도 필요 여부 확인.
6. **idle/walk**: main에 l4f `idle`/`walk` 세트가 없어서 지금은 `sd2_vivid`(장비 4포즈) + 루트 `{g}_weapon_*`(244×320, 0.73 스케일, `SD2_HAND` 앵커) 경로다. `art/incoming-idle-walk` 92장이 병합되면 이 레거시 경로와의 폴백 순서를 정리해야 한다.
7. **티어 매핑**: 무기는 등급 `gi≤1→c, ≤3→e, ≤5→i, >5→t`, 방어구 3슬롯은 계열(`cloth/leather/light/plate`) 고정. 새 슬롯안(오른손/왼손)에서 보조장비(방패·단검)의 티어 체계는 아직 자산이 없어 미정 — 단독 파츠 제작 브랜치(`art/equip-tiers-*`, 12-30 03:26 배정 작업 1·2)에서 생성 중.
8. **좌우 반전/방향**: l4f는 오른쪽(→) 기본이고 렌더러가 좌우 반전. 리깅에서 `handR`=주무기 손으로 부착할 때 현재 2D 렌더(`arm_l`=화면 왼쪽=무기 손)와 **화면 좌우가 바뀌는지**를 반드시 확인(프로토타입은 `upperArmR→handR→weapon`).

---

## 7. 보조 섹션 — `art/incoming-*` 브랜치 비교

크로마키 브랜치 총 **504장**(`raw-white-ref` 원본 347장·`chromakey-test` 샘플 4장 제외). `main` 반영 **324장**(= 현 `sd2_l4f` 324장 전체), **미반영 180장**.

| 브랜치 | HEAD | 커밋 시각(KST) | 파일 수 | 내용 요약 | main 반영 | 비고 |
|---|---|---|---:|---|---|---|
| `art/chromakey-test` | `91c99f2` | 12-28 13:12 | 4 | 샘플 4장: `l4f_f_staff_base`, `l4f_f_staff_base_mannequin`, `l4f_f_staff_hair_sakura`, `l4f_f_fist_helm_leather` | — (샘플, 대상 아님) | 1344×756, 크로마키 배경 |
| `art/incoming-v119` | `33750da` | 12-28 13:23 | 16 | **f_staff 부분**: cape_light·cape_plate(2) + face 3 + hair 7 + weapon 4 | **미반영** | 28 중 16, 12장 결손 |
| `art/incoming-fist` | `8bdc4d6` | 12-28 13:26 | 46 | **주먹 풀세트** f 24(armor4·base2·cape4·face3·hair7·helm4) + m 22(hair5) | **미반영** | weapon 레이어 없음 |
| `art/incoming-idle-walk` | `87899d0` | 12-28 13:27 | 92 | **idle·walk 포즈 세트** f_idle 24, f_walk 24, m_idle 22, m_walk 22 | **미반영** | 무기 무관 |
| `art/raw-white-ref` | `98eea90` | 12-28 13:41 | 347 | 흰 배경 **원본** (axe 54, bow 54, dagger 49, great 54, m_staff 26, spear 54, sword 56) | — (원본 보관) | 크로마키 아님 |
| `art/incoming-l4f-staff-m` | `245d842` | 12-28 13:52 | 26 | **m_staff 풀세트** (armor4·base2·cape4·face3·hair5·helm4·weapon4) | **미반영** | 26/26 완전 |
| `art/incoming-sword-ck` | `49995c4` | 12-28 14:24 | 56 | sword f 29 + m 27 (방패 2 포함) | **반영** → `sd2_l4f` sword 56 | `l4f_` 접두, `base_mannequin`→`man` |
| `art/incoming-dagger-ck` | `5531a2c` | 12-28 21:23 | 52 | dagger f 26 + m 26 (m leather 3 포함) | **반영** → `sd2_l4f` dagger 52 | 명명 불일치 3건(§5 #13~15) |
| `art/incoming-great-ck` | `f6df668` | 12-28 21:37 | 54 | great f 28 + m 26 | **반영** → `sd2_l4f` great 54 | |
| `art/incoming-axe-ck` | `96802fd` | 12-28 21:38 | 54 | axe f 28 + m 26 | **반영** → `sd2_l4f` axe 54 | |
| `art/incoming-spear-ck` | `e2923db` | 12-28 21:52 | 54 | spear f 28 + m 26 | **반영** → `sd2_l4f` spear 54 | |
| `art/incoming-bow-ck` | `ecc7d10` | 12-28 21:55 | 54 | bow f 28 + m 26 | **반영** → `sd2_l4f` bow 54 | |

- 브랜치 간 **파일 중복 없음**: 반영 6무기 324장 = `main` `sd2_l4f` 324장, 미반영 4브랜치 180장은 `main`에 0장.
- 미반영 4브랜치 180장 + f_staff 결손 12장을 합치면 **7무기 + 주먹 + idle/walk** l4f 체계가 완성된다(지팡이 54 + 주먹 46 + idle/walk 92 = 192장 신규 병합, 그중 180장 준비됨·12장 미생성).
- 미반영분의 캔버스는 전부 1344×756(336×756 프레임 × 4) — `main` l4f(`4×Wc×Hc`)로 들어가려면 슬라이스·캔버스 정규화가 필요하다(`reclean_l4f.py`·`matte_lib.py`, v1.0.18.1에서 도입).
- 참고(저장소 미검증, 상대 보고 12-29 11:33·12-30 03:26): `@kimhyeongi309` 쪽은 `v6.4` 리깅(1H/2H 분리, `SLASH_2H` 풀 백스윙), 투구 4티어, 검·도끼·대검 및 창·단검 티어별(`_t/_i/_e/_c`) 단독 크로마키 파츠를 별도 브랜치(`art/equip-tiers-bow-staff`, `art/equip-tiers-armor-cape` 등)로 진행 중이며, `main` `fe79c3b`는 미병합 유지.

---

## 8. 재현 명령 (검증용)

```
# 1) main 트리(fe79c3b) 1,062개 hero 파일 목록
gh api 'repos/hyeongi-kim/abyss-shards-ota/git/trees/fe79c3b41399a4d13b37e3900c0128be9dcd898f?recursive=1' \
  --jq '.tree[] | select(.type=="blob" and (.path|startswith("v2/hero/"))) | "\(.size) \(.path)"'

# 2) 각 PNG 해상도(1프레임 캔버스) — IHDR 16..24바이트
curl -sL -r 0-32 'https://raw.githubusercontent.com/hyeongi-kim/abyss-shards-ota/fe79c3b/v2/hero/sd2_l4f/m_sword_base.png' | xxd -s 16 -l 8

# 3) 브랜치 목록·커밋 시각
gh api repos/hyeongi-kim/abyss-shards-ota/branches --paginate --jq '.[] | "\(.name) \(.commit.sha)"'

# 4) 라이브 코드 사실 확인(fe79c3b:index.html = v1.0.18.1 번들)
curl -sL 'https://raw.githubusercontent.com/hyeongi-kim/abyss-shards-ota/fe79c3b/index.html' | grep -o "SD2_L4F_FAMILY = {[^}]*}"
```

---

*작성: 2026-12-30 03:38 KST · 기준 커밋 `fe79c3b` (main 무수정) · 브랜치 `docs/equip-inventory`*
