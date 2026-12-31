# tier10 동료 전용 외형 파츠 — A(아스트랄) 3 + X(창세) 3 = 6종 (`tier10-allies-ax`)

《심연의 파편 : 균열 키우기》 `v1.0.22` 신규 상위 2등급(A 아스트랄 · X 창세) 동료 전용 외형 파츠.
기준 마네킹은 `v2/hero/rig` (main @ `8ef9d9078c2ba91b7ce57e85b5af787eb3829b35`, `mini-apps/spine-demo/assets/` 와 바이트 동일) — 배치 3·4(al18~al33)와 100% 동일 캔버스/피벗/앵커 좌표계.
기존 `al1~al33`은 건드리지 않았고, 이 문서는 `README_ax.md`, 통합 요약은 `manifest_ax.json` 으로 분리했다.
**ID `al34~al39` 는 임시 번호(`"provisional_id": true`)** — 기존 `al1~al33` 다음 번호로 충돌 방지용이며 게임 측 `ALLY_ROWS` 확정 시 재매핑될 수 있다. `tag`·`skill` 은 게임 데이터 미확정이라 매니페스트에서 `null`.

## 폴더

| 폴더 | 이름 | 등급 | 색 | 무기 슬롯 | 크로마 키 | 파일 |
|---|---|---|---|---|---|---|
| `al34/` | 별빛 대사제 | A 아스트랄 | `#38bdf8` | `staff` | `#FF00FF` | `torso` `helm` `weapon` + `manifest.json` |
| `al35/` | 성계 수호기사 | A 아스트랄 | `#60a5fa` | `sword_c` + `shield` | `#FF00FF` | `torso` `helm` `weapon` `shield` `shield_back` + `manifest.json` |
| `al36/` | 아스트랄 마도사 | A 아스트랄 | `#818cf8` | `staff` (마도서 머리 지팡이) | `#00FF00` | `torso` `helm` `weapon` + `manifest.json` |
| `al37/` | 창세의 심판자 | X 창세 | `#f59e0b` | `great` | `#FF00FF` | `torso` `helm` `weapon` + `manifest.json` |
| `al38/` | 창세의 용기사 | X 창세 | `#f43f5e` | `spear` + `shield` | `#00FF00` | `torso` `helm` `weapon` `shield` `shield_back` + `manifest.json` |
| `al39/` | 창세의 성녀 | X 창세 | `#fef08a` | `staff` | `#FF00FF` | `torso` `helm` `weapon` + `manifest.json` |

각 폴더: `png/`(최종 RGBA 8bit) + `raw/`(1024² 크로마 원본 RGB) + `manifest.json`.
검수 시트: `downloads/tier10_allies_ax_grid.png` (1760×8744) — 6종의 개별 PNG(체커+다크, torso·helm·weapon·shield·shield_back), `face_idle.png` 착용 합성, HERO_RIG v6.4 IDLE 풀바디 착용 프리뷰, 4× 엣지 확대(helm·weapon·torso), QA 라인, 22장 전수 QA 표.

## 규격 (rig 와 동일)

- `torso.png` **183×230** — origin `91.5,213.4` · neck `78.91,21.78` · shoulderB `27.0,57.0` · shoulderF `125.0,52.0`
- `helm.png` **306×314** — origin `141,170` · open `186,240` → `HELM_FIT.helm` 그대로. 얼굴 개구부(눈·코·입) 완전 투명
- `shield.png` / `shield_back.png` **182×236** — origin `91.28,108` / `90.72,108` (shield_back = shield 좌우 거울반전: fliplr + 1px 롤, 배치 1 `al2` 규칙)
- `weapon.png` (배치 2·3·4 와 동일한 843px 정규화 + SLOT `H/fx/fy` 피벗): `staff` H672 fx0.50 fy0.40470 · `sword_c` H326 fx0.506 fy0.84049 · `great` H518 fx0.498 fy0.84784 · `spear` H817 fx0.50 fy0.52898 (슬림 정규화: 자루 16px · 창날 42px · 길이 206px)

## 크로마키 · QA

- 키(브리프 추천 그대로): `#FF00FF` — al34·al35·al37·al39 / `#00FF00` — al36(인디고·성운 퍼플)·al38(진홍·적금) → 언프리멀티플라이 · 디스필 · ring despill · `bleed_edge_colors`
- 22개 파일(파츠 20 + shield_back 2): 잔여 크로마 **0px** · 스필 **0px** · 내부 구멍 **0** · 단일 컴포넌트 · 투명 RGBA 8bit · 보더 클립 0 (`shield_back` 은 거울반전 1px 롤 규칙상 오른쪽 끝 열이 닿음 — 배치 1 `al2` / 배치 4 와 동일)
- 실루엣 IoU(vs rig): torso 0.756~0.986 · helm 0.501~0.762 (초승달 후광·날개·뿔·베일 등 의도된 실루엣 확장) · shield 0.993~0.998 · shield_back 0.925~0.928
- `helm` 얼굴 개구부 코어 투명도: al34 94.6% · al35 97.3% · al36 96.3% · al37 99.1% · al38 98.6% · al39 98.5% (전부 ≥90%), 보더 클립 0
- `al38` 창 슬림 정규화: 자루 16 · 창날 42 · 길이 206 (규격 14~18 / 38~46 / 190~230)
- 무기·방패·투구 안 화살·볼트·시위·투사체·떠다니는 오라/파티클 베이크 0 (별자리·성광·균열·무지개는 표면 음각/평면 도색/고정 장식만)
- `al37 helm`: 뒤 후광 링 안쪽 닫힌 영역은 어두운 외곽선 대신 **밝은 성광 그라데이션**으로 채움 (`fill_holes_halo`)
- `al36` 무기: 브리프의 "wand + grimoire (또는 staff)" 중 rig 에 wand/grimoire 슬롯이 없어 `staff` 슬롯 + 마도서(펼친 책) 머리 지팡이로 제작

## 재현

작업 폴더 `.work-allies-ax/` — `src/prompts.py`(20 프롬프트) · `src/gen.py`(images --edit) · `src/ally_ck.py`(크로마키·QA) · `src/build.py`(크로마키·정렬·QA·산출) · `src/tune_helm.py`(투구 핏 탐색 → `helm_adj.json`) · `src/make_shield_back.py` · `src/preview.py`(착용 합성) · `src/rigpose.py`+`src/fullbody.py`(HERO_RIG IDLE 풀바디) · `src/make_manifest.py` · `src/make_sheet.py` · `raw/`(1024 원본) · `raw_v1/`(al34 무기 초안) · `qa/`(QA JSON)
