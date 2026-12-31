# prod-parts/unique-gear-weapons — 4직업 고유 무기(Unique) 12종 단독 크로마키 파츠

생성일: 2026-12-31 · 원본 작업 폴더: `.work-unique-weapons/` (`src/` 스크립트 · `raw/` 생성 원본 · `raw_alt/` 1차 롤 · `qa/` QA JSON · `logs/gen_log.jsonl`)

- 결과물: `prod-parts/unique-gear-weapons/{png,raw}/{id}.png` (12장) + `manifest.json`
- 검수 시트: `downloads/unique_gear_weapons_grid.png` (4직업별 그룹 · 체커/다크(0f172a) · 피벗 십자 · 4× 엣지 확대 · QA 표)

## 제작 방식

- 각 무기는 **해당 슬롯의 `equip-linear-10/<slot>/raw/*_gi0.png` 를 크로마키로 뽑아 타깃 키 배경에 같은 구도로 재합성한 레퍼런스 1장만** `images --edit` 로 입력(방향·프레이밍·슬롯 비율 앵커). 디자인·재질·색은 프롬프트에서 전부 새로 그대로 교체(linear10 과 다른 독창적 실루엣).
- `images` CLI 1024×1024 RGB → 자동 크로마키(magenta `#FF00FF` 8 / green `#00FF00` 4: `flamelord_great`·`bloodmoon_claw`·`abyss_wand`·`firehawk_bow`) → 언프리멀티플라이·디스필 → 엣지 링 키틴트 디스필(`despill_boundary_ring`) → `bleed_edge_colors` → 알파 bbox + **10px 패딩** 트림 RGBA.
- 파이프라인 함수는 `.work-equip-linear-10/chromakey.py` 를 수정 없이 재사용(`chroma.py`).

## 대상 12종

| 직업 | id | 이름 | 슬롯 | 키 | 고유 효과 |
|---|---|---|---|---|---|
| 전사 | `u_w_flamelord_great` | 화염군주의 대검 | great | green | 회전베기 → 화염 회오리 변환 |
| 전사 | `u_w_frostwall_sword` | 서리방벽 한손검 | sword | magenta | 방패 돌진 시 주변 빙결 |
| 전사 | `u_w_holylight_spear` | 성광의 용창 | spear | magenta | 찌르기 시 성광 관통파 추가 |
| 도적 | `u_w_frostfang_dagger` | 서리송곳니 단검 | dagger_m | magenta | 출혈 대상 빙결 폭발 |
| 도적 | `u_w_bloodmoon_claw` | 혈월의 클로 | claw | green | 할퀴기 치명타 시 흡혈·혈폭발 |
| 도적 | `u_w_thunder_dagger` | 뇌전의 단검 | dagger_o | magenta | 연타베기 3타마다 연쇄 번개 |
| 마법사 | `u_w_supernova_staff` | 초신성 지팡이 | staff | magenta | 운석 낙하 폭발 범위 +40% |
| 마법사 | `u_w_frostocean_staff` | 빙해의 지팡이 | staff | magenta | 서리 파도 2회 연속 발동 |
| 마법사 | `u_w_abyss_wand` | 심연의 완드 | wand | green | 마법 시전 시 쿨타임 -20% |
| 궁수 | `u_w_storm_bow` | 폭풍우 강궁 | bow | magenta | 화살비에 연쇄 낙뢰 3발 추가 |
| 궁수 | `u_w_firehawk_bow` | 화염매의 활 | bow | green | 치명타 화살이 착탄 폭발 |
| 궁수 | `u_w_armorpierce_crossbow` | 철갑파쇄 석궁 | crossbow | magenta | 단일 저격 시 방어 무시 +50% |

## 슬롯 피벗 (`HERO_RIG` SLOT, class4-rig-spec v6.4.10-class4)

| 슬롯 | H (rig px) | fx | fy | rot | sx |
|---|---|---|---|---|---|
| great | 518 | 0.498 | 0.84784 | 0 | 1 |
| sword (`sword_c`) | 326 | 0.506 | 0.84049 | 0 | 1 |
| spear | 817 | 0.500 | 0.52898 | 0 | 1 (PNG 자체 슬림) |
| dagger_m | 287 | 0.499 | 0.83874 | 0 | 1 |
| claw / claw_off | 290 | 0.46471 | 0.64390 | 0 | 1 |
| dagger_o | 303 | 0.498 | 0.83248 | 0 | 1 |
| staff | 672 | 0.500 | 0.40470 | 0 | 1 |
| wand | 320 | 0.500 | 0.80169 | 0 | 1 |
| bow | 586 | 0.500 | 0.500 | -90 | 1 |
| crossbow | — | — | — | 0 | 1 (HERO_RIG SLOT 미정의 · 가로 우향 +x, 통합 시 SLOT 추가 필요) |

`manifest.json` 의 각 무기 `slot_fit.pivot_px` = 트림 PNG 및 `fx·fy` 적용 좌표 · `slot_fit.pivot_in_content` 로 그 좌표가 실제 불투명 픽셀 위인지 기록(세로 10종 전부 true · `firehawk_bow` 는 linear10 활과 같은 경계상자 중심 규약이라 false).

## 창(`u_w_holylight_spear`) 슬림 규격 — 843px 정규화

| 항목 | 규격 | 실측 | 판정 |
|---|---|---|---|
| 자루 폭 | 14~18 px | **15.3** | ✓ |
| 창날 최대 폭 | 38~46 px | **43.2** | ✓ |
| 창날 길이 | 190~230 px | **212.3** | ✓ |
| 전체 최대 폭(날개 포함) | ≤ 120 px | **90.0** | ✓ |

생성 원본은 자루 15.3 / 창날 57.6 px(창날이 넓음) → `spear_head_slim.py` 로 상단 약 25% 창날 행만 가로 k=0.7294 배(축 x 고정, 22px 스무스 전환)로 축소 후 재키잉. 자루·드래곤 머리 칼라·날개는 무변. 원본 raw 는 `raw_alt/u_w_holylight_spear_r1.png`, 슬림 raw 가 `raw/`에 저장.

## QA (12/12 통과)

- 잔여 크로마 0px · 크로마 스필(keyness>40) 0px · 키 프린지 0px · 내부 투명 구멍 0 · 단일 컴포넌트 · 캔버스 경계 알파 0 · 보더 클립 0(raw 여백 최소 33px) · 10px 패딩 정확 · 엣지 keyness p90 최대 5.0(≤10) · `bleed_edge_colors` 적용 · 외곽선 중앙값 3~17px.
- 활 2종(`u_w_storm_bow`·`u_w_firehawk_bow`): 세로 활대, 배가 오른쪽(+x) 볼록, 시위·화살 없음 (`string_baked=false · arrow_baked=false`).
- 석궁(`u_w_armorpierce_crossbow`): 가로 우향, 오른쪽 활채 스팬 506px > 왼쪽 개머리 194px, 시위·볼트 없음, 밀폐 구멍 0(방아쇠울 포함) (`string_baked=false · bolt_baked=false`).
- 리롤: `u_w_holylight_spear`(창날 폭 57.6→43.2 슬림), `u_w_armorpierce_crossbow`(1차 롤은 방아쇠울 구멍 2곳·앞끝 볼트형 돌기 → 2차 롤로 밀폐 구멍 0·볼트 없음).

## 건드리지 않은 것

- 기존 `prod-parts/equip-linear-10/`·다른 `prod-parts/` 팩·`mini-apps/`·`main`(GitHub) 무수정 (원본 gi0 raw 는 읽기 전용 참고).
- GitHub 푸시 없음 — `art/unique-gear-weapons` 브랜치 푸시는 메인 검수 후.
