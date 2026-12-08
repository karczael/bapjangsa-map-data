# 거리 지도 데이터 (`osm.bin`) — OpenStreetMap 파생 데이터베이스

CoreCode Economy Engine과 그 게임(밥장사 등)은 서울 각 구의 길·횡단보도·건물·물·공원·철도 선을 기기 안에서 지도로 그리고,
사람이 실제 길을 따라 걷게 하는 데 씁니다.

## 출처와 이용 조건

- 원천: **© OpenStreetMap contributors** — https://www.openstreetmap.org/copyright
- 이 파일들은 OpenStreetMap 데이터베이스에서 만든 **파생 데이터베이스(Derivative Database)**이며
  **Open Database License (ODbL) 1.0** 으로 제공합니다 — https://opendatacommons.org/licenses/odbl/1-0/
  이 파일을 받은 사람도 ODbL에 따라 쓰고, 고치고, 다시 나눌 수 있습니다(출처 표시, 같은 조건 유지).
- 게임 화면의 지도 그림(타일)은 이 데이터로 만든 결과물(Produced Work)이며, 지도가 보이는 화면에
  「© OpenStreetMap contributors」를 표시합니다.
- ODbL은 데이터에만 적용됩니다. 엔진과 게임의 프로그램 코드에는 적용되지 않습니다.

## 파일

`data/packs/seoul-<구>/osm.bin` — 서울 25개 구, 구마다 하나(구 경계 바깥 약 1km 포함), 합계 약 20MB.
게임은 이 파일들을 앱에 넣고, 같은 파일을 내려받을 수 있게 둡니다(ODbL 4.6: 파생 데이터베이스 전체를 기계가 읽을 수 있는 형태로 제공).

## 만드는 방법

1. `python -I tools/fetch_osm.py --all` — 구마다 Overpass API로 길(highway)·건물·물·공원·철도를 받는다
   (구 범위 + 0.01°, `data/raw/osm/<구>_overpass.json`).
2. `python -I tools/build_osm_vectors.py` — 피처마다 종류·도로 등급·표시를 정하고 좌표를 아래 형식으로 저장한다.
   고친 것은 분류와 좌표 정밀도(1e-6도)뿐이며, 다른 자료를 섞지 않는다.

## 형식 (CEOM v1, little endian)

```
b"CEOM"  u8 version(=1)  i32 min_lon  i32 min_lat  i32 max_lon  i32 max_lat   (1e-6 도)
u32 피처 수
피처: u8 kind  u8 class  u8 flags  varint 점 수  점마다 zigzag varint (Δlon, Δlat)  (1e-6 도, 앞 점과의 차이,
      파일의 첫 점은 (0, 0)에서)
kind  : 1 길  2 건물  3 물(면)  4 물(선)  5 공원  6 철도
class : 길 등급 — 0 보행로(footway·path·steps·pedestrian·cycleway)  1 이면도로(service·living_street·unclassified·residential)
        2 tertiary  3 secondary  4 primary·trunk·motorway
flags : 1 횡단보도(footway=crossing)  2 닫힌 고리(면)  4 터널·실내·지하
varint = LEB128, zigzag = (n << 1) ^ (n >> 63)
```

읽는 코드: `crates/world-map/src/lib.rs` (`OsmMap::parse`), 게임 창구 메시지 `local_map`
(`docs/design/06-game-contract.md`).
