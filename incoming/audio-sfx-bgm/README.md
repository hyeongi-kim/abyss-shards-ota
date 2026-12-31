# 🎵 audio-sfx-bgm — BGM·환경음·SFX 경량 오디오 팩

《심연의 파편 : 균열 키우기》용 실제 재생 가능한 경량 오디오 팩입니다. 생성: 2026-12-31 18:50:46 · 파일 66개 · **총 용량 4,422,695 bytes (4.22 MB)**

- 브랜치 안내: 메인 검수 후 `art/audio-sfx-bgm` 별도 브랜치 푸시 예정 (main 수정·GitHub 푸시 없음)
- 상세 데이터(파일별 재생시간·용량·비트레이트·피크/RMS·sha256): [`manifest.json`](manifest.json)
- 포맷: 전부 MP3 (MPEG-1 Layer III, libmp3lame CBR, 44.1 kHz). BGM 스테레오 112 kbps / 환경음 모노 64 kbps / SFX 모노 64~96 kbps

## 용량 요약

| 카테고리 | 개수 | 용량 | 비고 |
|---|---:|---:|---|
| `bgm/` · BGM 루프 | 5 | 3147.1 KB (3,222,669 B) | 스테레오 112 kbps, 45~46 s 루프 |
| `amb/` · 바이옴 환경음 루프 | 8 | 754.3 KB (772,376 B) | 모노 64 kbps, 12 s 무이음 루프 |
| `sfx/` · 발소리 SFX | 8 | 19.0 KB (19,421 B) | 모노 64 kbps |
| `sfx/` · 무기·동작 SFX | 22 | 82.6 KB (84,601 B) | 모노 64/80 kbps |
| `sfx/` · 속성·스킬 SFX | 14 | 141.0 KB (144,383 B) | 모노 64/80 kbps |
| `sfx/` · 보스·UI·징글 SFX | 9 | 175.0 KB (179,245 B) | 모노 64/80 kbps |
| **합계** | **66** | **4319.0 KB (4.22 MB)** | 전 파일 디코드 실측 통과 |

## 1. BGM 루프 (5트랙, `bgm/`)

| 파일 | 설명 | 추정 BPM | 길이 | 비트레이트 | 크기 | 루프 |
|---|---|---:|---:|---:|---:|:---:|
| `bgm/bgm_boss.mp3` | 보스전 웅장한 루프 (타이코 드럼·스타카토 스트링·브라스 팡파르·합창) | 130.8 | 45.87s | 112k | 627.9 KB | ✔ |
| `bgm/bgm_field_forest.mp3` | 일반 사냥터 — 숲·성채 (스트링 피치카토·낮은 목관·핸드드럼·하프) | 140.6 | 46.08s | 112k | 630.7 KB | ✔ |
| `bgm/bgm_field_ice.mp3` | 일반 사냥터 — 동굴·빙결 (차가운 패드·유리종·얼음 아르페지오·합창 패드) | 82.7 | 46.42s | 112k | 635.7 KB | ✔ |
| `bgm/bgm_field_lava.mp3` | 일반 사냥터 — 용암·심연 (무거운 부족 드럼·저음 브라스·첼로 오스티나토) | 119.7 | 46.12s | 112k | 631.4 KB | ✔ |
| `bgm/bgm_title.mp3` | 타이틀·캐릭터 선택 다크판타지 테마 (첼로 드론·합창 패드·먼 종·느린 전쟁북) | 100.4 | 45.40s | 112k | 621.4 KB | ✔ |

- 제작: `music` CLI로 60초 다크판타지 기악 트랙을 생성한 뒤, 무음 트림 → 추정 BPM 기반 4박(바) 정렬 → 꼬리→머리 2.0 s equal-power 크로스페이드 → 소프트 리미팅 → 피크 -1.5 dBFS 정규화 → 112 kbps MP3 인코딩.
- 루프 seam 실측 점프 ≤ 0.011 (샘플값), 크로스페이드로 이음새 없음. HTMLAudio `loop=true`로 그대로 반복 재생 가능.

## 2. 바이옴 환경음 루프 (8종, `amb/`, 12.0 s · 모노 64 kbps · 무이음)

| 파일 | 설명 | 길이 | 크기 | 루프 |
|---|---|---:|---:|:---:|
| `amb/amb_abyss_altar.mp3` | 심연 제단 — 초저음 드론·메아리 스웰·속삭임·심장 박동 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_frost_cave.mp3` | 서리 동굴 — 찬 공기·동굴 공명·물방울 메아리·얼음 삐걱임 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_ice_hall.mp3` | 얼음 홀 — 유리질 바람·얼음 차임·서리 쉬머·차가운 드론 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_lava_fortress.mp3` | 용암 요새 — 저음 럼블·기포·증기 히스·불티 크래클 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_moonlight_forest.mp3` | 달빛 숲 — 밤바람·나뭇잎·귀뚜라미·먼 올빼미 울음 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_moss_forest.mp3` | 이끼 숲 — 축축한 저풍·물방울·개구리·잎바람 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_red_citadel.mp3` | 붉은 성채 — 돌바람·저음 드론·깃발 펄럭임·먼 사슬/금속 | 12.00s | 94.3 KB | ✔ |
| `amb/amb_throne_hall.mp3` | 옥좌의 홀 — 깊은 홀 울림·합창 패드·먼 종·나무 삐걱임 | 12.00s | 94.3 KB | ✔ |

- 제작: Python/numpy 물리 합성. 배경 노이즈(`band_noise`)·지속음(`tone`, 루프 길이에 정수 사이클로 양자화)·이벤트(귀뚜라미·올빼미·물방울·개구리·사슬·금속·깃발·종·얼음·기포·증기·심장박동·속삭임)를 12 s 모듈로 wrap 배치하고 에코도 wrap 배치해 **원형 주기 신호**로 합성 → 루프 이음새가 원천적으로 없음.
- RMS -19 dBFS(피크 ≤ -2.5 dBFS)로 BGM(평균 약 -15 dBFS) 아래 깔리도록 설계.

## 3. SFX (53종, `sfx/`, 모노 64~96 kbps)

### 3-1. 발소리 (8종, `fs_*`)

| 파일 | 설명 | 길이 | 크기 | 비트레이트 | 피크 dBFS |
|---|---|---:|---:|---:|---:|
| `sfx/fs_dirt.mp3` | 발소리 — 흙길: 낮은 쿵 + 모래 알갱이 크런치 | 0.24s | 2.4 KB | 84k | -2.5 |
| `sfx/fs_moss.mp3` | 발소리 — 이끼: 부드러운 스쿼시 + 저음 퍼석 | 0.26s | 2.4 KB | 77k | -2.4 |
| `sfx/fs_stone.mp3` | 발소리 — 돌바닥: 짧고 단단한 클릭 + 돌 공명 | 0.17s | 1.8 KB | 88k | -3.1 |
| `sfx/fs_marble.mp3` | 발소리 — 대리석: 밝은 고음 클릭 + 유리질 공명 | 0.21s | 2.2 KB | 88k | -2.8 |
| `sfx/fs_ice.mp3` | 발소리 — 얼음: 균열 크래클 + 차가운 링 | 0.26s | 2.4 KB | 77k | -1.9 |
| `sfx/fs_snow.mp3` | 발소리 — 눈: 고운 눈 알갱이 바스락 | 0.28s | 2.7 KB | 78k | -1.8 |
| `sfx/fs_basalt.mp3` | 발소리 — 현무암: 무겁고 어두운 쿵 + 자갈 | 0.30s | 2.9 KB | 78k | -2.6 |
| `sfx/fs_slab.mp3` | 발소리 — 석판: 납작하고 마른 짝 소리 | 0.19s | 2.0 KB | 88k | -2.7 |

### 3-2. 무기·동작 (22종)

| 파일 | 설명 | 길이 | 크기 | 비트레이트 | 피크 dBFS |
|---|---|---:|---:|---:|---:|
| `sfx/sword_swing.mp3` | 검 휘두름 — 중고음 날카로운 휘프 + 금속 울림 | 0.30s | 2.9 KB | 78k | -2.0 |
| `sfx/sword_hit.mp3` | 검 타격 — 금속 링 + 절단 크런치 | 0.38s | 3.5 KB | 75k | -2.6 |
| `sfx/greatsword_swing.mp3` | 대검 휘두름 — 길고 무거운 저중음 휘프 | 0.54s | 4.7 KB | 71k | -2.7 |
| `sfx/greatsword_hit.mp3` | 대검 타격 — 깊은 쿵 + 금속 울림 + 파편 | 1.09s | 9.0 KB | 67k | -2.4 |
| `sfx/spear_swing.mp3` | 창 휘두름/찌르기 — 빠른 고음 휘프 + 자루 울림 | 0.26s | 2.4 KB | 77k | -2.1 |
| `sfx/spear_hit.mp3` | 창 타격 — 찌르기 천공음 + 짧은 금속 링 | 0.32s | 3.1 KB | 78k | -2.5 |
| `sfx/dagger_swing.mp3` | 단검 휘두름 — 짧고 가벼운 고음 스윕 | 0.18s | 1.8 KB | 84k | -1.2 |
| `sfx/dagger_hit.mp3` | 단검 타격 — 얇은 절단 + 작은 팅 | 0.22s | 2.2 KB | 84k | -3.4 |
| `sfx/claw_swing.mp3` | 클로 휘두름 — 3연속 날카로운 스위시 | 0.32s | 3.1 KB | 78k | -3.0 |
| `sfx/claw_hit.mp3` | 클로 타격 — 3연속 할퀴기 + 저음 충격 | 0.34s | 3.3 KB | 78k | -2.3 |
| `sfx/staff_swing.mp3` | 지팡이 휘두름 — 나무 몽둥이 바람 + 노킹 | 0.34s | 3.3 KB | 78k | -2.5 |
| `sfx/staff_cast.mp3` | 지팡이 발사 — 저음에서 상승하는 아르카나 캐스트 + FM | 0.60s | 5.1 KB | 70k | -3.2 |
| `sfx/wand_cast.mp3` | 완드 발사 — 경쾌한 상승 마력 볼트 + 스파클 | 0.38s | 3.5 KB | 75k | -2.4 |
| `sfx/wand_hit.mp3` | 완드 타격 — 마력 팝 + 스파클 | 0.34s | 3.3 KB | 78k | -2.2 |
| `sfx/bow_draw.mp3` | 활 당기기 — 시위 텐션 크리크 | 0.45s | 4.1 KB | 74k | -2.3 |
| `sfx/bow_shot.mp3` | 활 발사 — 시위 튕김 + 화살 휘프 | 0.42s | 3.9 KB | 76k | -2.4 |
| `sfx/bow_hit.mp3` | 활 명중 — 화살 박힘 + 나무 크랙 | 0.28s | 2.7 KB | 78k | -2.4 |
| `sfx/crossbow_load.mp3` | 석궁 장전 — 5단 래칫 클릭 + 크리크 | 0.55s | 4.9 KB | 73k | -2.7 |
| `sfx/crossbow_shot.mp3` | 석궁 발사 — 기계 클랙 + 강한 시위 + 휘프 | 0.42s | 3.9 KB | 76k | -3.2 |
| `sfx/crossbow_hit.mp3` | 석궁 명중 — 묵직한 볼트 박힘 + 팁 링 | 0.30s | 2.9 KB | 78k | -2.4 |
| `sfx/dash.mp3` | 대시 — 빠른 공기 가르기 + 옷자락 펄럭 | 0.34s | 3.3 KB | 78k | -3.0 |
| `sfx/flask_drink.mp3` | 성배(물약) 마시기 — 유리 잔 울림 + 3번 꿀꺽 | 0.72s | 6.1 KB | 70k | -2.6 |

### 3-3. 속성·스킬 (14종)

| 파일 | 설명 | 길이 | 크기 | 비트레이트 | 피크 dBFS |
|---|---|---:|---:|---:|---:|
| `sfx/fire_cast.mp3` | 화염 시전 — 타오르는 불길 휘프 + 불티 크래클 | 0.55s | 4.9 KB | 73k | -2.9 |
| `sfx/fire_burst.mp3` | 화염 폭발 — 저음 폭발 + 화염 러시 + 불티 | 1.41s | 11.6 KB | 68k | -2.7 |
| `sfx/ice_cast.mp3` | 빙결 시전 — 상승하는 수정 화음 + 찬 공기 | 0.58s | 5.1 KB | 72k | -5.1 |
| `sfx/ice_burst.mp3` | 빙결 폭발 — 유리 파편 산산조각 + 저음 쿵 | 1.27s | 10.4 KB | 67k | -4.4 |
| `sfx/lightning_cast.mp3` | 번개 시전 — 전기 버즈 + 고음 방전 + 크래클 | 0.48s | 4.3 KB | 73k | -3.7 |
| `sfx/lightning_burst.mp3` | 번개 폭발 — 날카로운 천둥 크랙 + 저음 회전 | 1.66s | 13.5 KB | 66k | -4.0 |
| `sfx/dark_cast.mp3` | 암흑·혈 시전 — 저음 스웰 + 드론 + 속삭임 | 0.66s | 5.7 KB | 71k | -2.5 |
| `sfx/dark_burst.mp3` | 암흑·혈 폭발 — 서브 붐 + 그르렁 + 스플래시 | 1.80s | 14.5 KB | 66k | -2.4 |
| `sfx/holy_cast.mp3` | 성광 시전 — 장조 합창 화음 스웰 + 공기 반짝임 | 0.62s | 5.3 KB | 70k | -2.9 |
| `sfx/holy_burst.mp3` | 성광 폭발 — 밝은 종 화음 + 방사형 버스트 | 1.68s | 13.7 KB | 67k | -3.6 |
| `sfx/poison_cast.mp3` | 독 시전 — 부글거리는 히스 + 기포 | 0.56s | 4.9 KB | 72k | -2.9 |
| `sfx/poison_burst.mp3` | 독 폭발 — 산성 스플랫 + 거품 웅웅 | 0.88s | 7.3 KB | 68k | -2.7 |
| `sfx/charge.mp3` | 차지 — 점점 상승하는 에너지 + 가속 떨림 (차지 중 재생) | 1.65s | 13.5 KB | 67k | -1.2 |
| `sfx/ultimate_release.mp3` | 궁극기 릴리즈 — 서브 드롭 + 대형 폭발 + 화음 임팩트 | 3.31s | 26.3 KB | 65k | -1.6 |

### 3-4. 보스·UI·징글 (9종)

| 파일 | 설명 | 길이 | 크기 | 비트레이트 | 피크 dBFS |
|---|---|---:|---:|---:|---:|
| `sfx/boss_warning.mp3` | 보스 텔레그래프 경고음 — 3연속 불협 저음 호른 + 고음 경고 | 2.69s | 21.6 KB | 66k | -2.5 |
| `sfx/boss_slam.mp3` | 보스 대형 강타 — 초저음 드롭 + 대지 크런치 + 잔해 | 3.00s | 23.9 KB | 65k | -1.4 |
| `sfx/level_up.mp3` | 레벨업 — 상승 벨 아르페지오 + 스윕 | 2.80s | 28.1 KB | 82k | -2.5 |
| `sfx/drop_legendary.mp3` | 전설 드랍 징글 — 황금빛 상승 아르페지오 + 화음 베드 | 3.98s | 39.5 KB | 81k | -2.4 |
| `sfx/drop_unique.mp3` | 고유 드랍 징글 — 보랏빛 4음 벨 아르페지오 | 2.78s | 27.8 KB | 82k | -2.3 |
| `sfx/ui_click.mp3` | UI 클릭 — 짧고 선명한 틱 | 0.07s | 1.0 KB | 111k | -3.7 |
| `sfx/equip.mp3` | 장비 장착 — 옷/가죽 러스트 + 금속 클링크 + 버클 | 0.48s | 4.3 KB | 73k | -1.7 |
| `sfx/enhance_success.mp3` | 강화 성공 — 밝은 금속 딩 + 반짝임 | 2.15s | 21.7 KB | 83k | -2.5 |
| `sfx/enhance_fail.mp3` | 강화 실패 — 하강 3음 + 둔탁한 퍽 | 0.85s | 7.1 KB | 69k | -2.5 |

- 제작: Python/numpy 물리 합성 — 모달 공명(금속·돌·유리·종), Karplus-Strong(활·석궁 시위), 처프/드론(저음 쿵·폭발·상승), STFT 시간가변 밴드 스위프(휘두름·불·바람), 컨볼루션 리버브(징글·폭발), 소프트 리미팅. 무작위 시드 고정으로 재현 가능.
- 모든 SFX는 시작 1.5 ms 페이드인·끝 12 ms 페이드아웃으로 클릭 없이 시작·종료.

## 4. QA 실측 결과

- 파일 수: **66** · 정상 디코드: **66** · 깨진/무음 파일: **0**
- 클리핑 샘플(|x|≥0.999) 합계: **0**
- 디코드 피크 범위: **-6.38 ~ -0.79 dBFS** (0 dBFS 초과 없음)
- 최대 무음 프레임 비율(10 ms 프레임, -55 dBFS 미만): 0.47 (짧은 타격음의 감쇠 꼬리 구간)
- 루프 파일 최대 seam 점프: 0.092
- 측정: ffprobe(메타) + ffmpeg 전체 디코드(f32le) → numpy 피크/RMS/클리핑(샘플 |x|≥0.999)/무음프레임/루프 seam 실측

## 5. 게임 연동 메모 (참고 — 코드는 수정하지 않음)

- 현재 게임 상태: index.html은 BGM_TRACKS = { town: 'audio/bgm_town.mp3', battle: 'audio/bgm_battle.mp3' } 를 HTMLAudio loop=true로 재생하고, SFX는 WebAudio 합성 playSfx(kind) 엔진을 쓴다. 이 팩 파일명은 게임 코드와 아직 연결되지 않았다.
- BGM 제안 매핑: `town` → `bgm/bgm_title.mp3`, `battle` → `bgm/bgm_boss.mp3`, `field_forest` → `bgm/bgm_field_forest.mp3`, `field_ice` → `bgm/bgm_field_ice.mp3`, `field_lava` → `bgm/bgm_field_lava.mp3`
- 환경음: 바이옴 진입 시 amb/amb_<biome>.mp3를 loop=true, volume≈0.35~0.5로 재생하고 BGM(volume 0.46)과 함께 믹싱
- SFX: playSfx(kind) 주요 키 매핑 예: slash→sword_swing/sword_hit, chopDown/chopDiag→greatsword_*, daggerWind→dagger_swing, bow/bowDraw→bow_draw/bow_shot, arrowShot→bow_shot, boltShot→crossbow_shot, magic/magicBolt→wand_cast/staff_cast, boss→boss_warning, bossSlam→boss_slam, enhOk→enhance_success, enhDestroy→enhance_fail, legend/mythic→drop_legendary, fanfareG/fanfareI/fanfareT→level_up/drop_unique/drop_legendary, tap→ui_click

## 6. 폴더 구조

```text
prod-parts/audio-sfx-bgm/
├── manifest.json   # 카테고리·파일명·재생시간·크기·포맷·루프·피크/RMS·sha256 실측
├── README.md
├── bgm/  (5)  amb/  (8)  sfx/  (53)
```
