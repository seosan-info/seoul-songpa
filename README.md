# 송파구 생활정보 (seoul-songpa)

## 배포·정비 (2026-12-21)

- GitHub `seosan-info/seoul-songpa` 공개 저장소 개통 · GitHub Pages(`main /`) 활성화 · `https://seosan-info.github.io/seoul-songpa/`
- `index.html` 인라인 DATA 를 `data/*.json` 으로 외부화(2MB 이하 경량화), `tools/gen_guide.py` 가 `data/*.json` 을 읽도록 패치
- 지도: Leaflet/OSM 제거 → NAVER Maps API v3(`ncpKeyId=rsoqu5pd31`), `naverBusUrl` 모바일(`m.map.naver.com/bus/search`)·PC 분기
- 9번째 탭 `🎁 무료퀴즈`(free-quiz 링크)로 통일, 2026-12-21 기준 만료 할인·종료 축제 정리·신규 할인 반영


서울 송파구의 생활 정보를 한 장에 모은 정적 사이트입니다. 2026-12-21 GitHub 저장소 개통·Pages 배포·정비를 마쳤습니다.

## 수록 (2026-12-13 기준)

| 구분 | 건수 | 출처 |
|---|---|---|
| 병의원·약국 | 1,761 | 건강보험심사평가원 공개자료(2026.9.) 병원·약국·세부정보(진료시간)·진료과목 |
| 마트·편의 | 699 | 카카오맵 공개 검색(대형마트·슈퍼·편의점·전통시장·생활용품) |
| 운동·체육 | 666 | 카카오맵 공개 검색(공공체육·수영·헬스·요가·골프·무예) |
| 놀이터·키즈 | 187 | 카카오맵 공개 검색(근린공원·놀이터·키즈카페·실내놀이터) |
| 아이 나들이 | 1,200 | 기존 지역 사이트 수집 풀 + 송파구청 출발 OSRM 도로 소요시간(1h/2h · 수도권 2시간 기준) |
| 축제·공연·전시 | 16 | 송파구청·송파문화재단·한성백제박물관·롯데물산·KOPIS·서울문화포털 (2026-12-21 만료 정리) |
| 내주변할인 | 47개 브랜드·552개 지점 | 12월 공용 할인 마스터(2026-12-13) + 카카오맵 송파구 매장 대조 |
| 버스노선 | 42개 노선(정류소 2,329곳) | OpenStreetMap 공개 노선·정류소 자료(2026-12-13 조회) |
| 지하철역 | 22곳 | OpenStreetMap 역 노드 |

- 동별 정적 가이드: `/guide/dong/{slug}/` 13곳(잠실·신천·풍납·삼전·송파·석촌·가락·문정·장지·오금·방이·마천·거여)
- 정적 가이드 전체 23개 URL(`sitemap.xml`).

## 구성

- `index.html` — 9개 탭(병의원·약국 / 마트·편의 / 운동·체육 / 놀이터·키즈 / 나들이 / 축제·공연 / 내주변할인 / 버스노선표 / 🎁 무료퀴즈), 즐겨찾기, 위치(📍) 정렬, PWA(manifest·sw.js)
- `routes.json` — 노선별 정류소 순서(정적)
- `guide/` — 검색 유입용 정적 페이지(`tools/gen_guide.py`로 생성)
- `sitemap.xml` — `tools/gen_guide.py`가 `guide/`와 함께 갱신

## 다시 만들 때

```bash
cd /workspace/work/seoul-songpa-build
python3 build/clinics.py      # 심평원 CSV → data/places.json
python3 build/harvest.py      # 카카오맵 검색 수집 → raw/kakao_places.json
python3 build/shops.py        # → data/shops.json
python3 build/kids.py         # 나들이 거리 밴드 → data/kids_raw.json
python3 build/deals.py        # 할인 브랜드 매장 → data/deals.json
python3 build/events.py       # 축제·공연 → data/events.json
python3 build/bus.py          # 버스·지하철 → data/bus.json, ../seoul-songpa/routes.json
python3 build/build.py        # index.html
cd /workspace/work/seoul-songpa && python3 tools/gen_guide.py --check
```

검증: `build/verify.py`(esprima + Playwright 384/390/1280px).

## 보안·주의

- API 키·인증키·개인정보를 넣지 않습니다. 개인 휴대전화(`010-`) 번호는 병의원·상가·할인 매장 모두에서 제외했습니다.
- 쿠팡 앱 핸드오프(`coupangIntent`/`coupangAppHandoff`, `intent://` 스니펫)는 PWA 먹통 문제로 넣지 않았습니다.
- 서울 시내버스는 TAGO 실시간 도착 대상이 아니어서 실시간 목록을 비우고 서울시 버스정보 안내로 대체했습니다.
