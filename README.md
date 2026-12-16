# DOHAN 1st Anniversary Café (1920×1080)

## 구성
- `index.html`: 웹페이지와 페이지 전환, 지도 기능
- `assets/home.webp`: 메인
- `assets/profile.webp`: DOHAN 프로필
- `assets/about.webp`: ABOUT
- `assets/menu.webp`: MENU
- `assets/map-background.webp`: MAP 원본 시안

## 동작
- 상단 DOHAN 로고: 프로필 페이지
- ABOUT / MENU / MAP: 각 페이지로 이동
- 메인 이외 페이지의 우측 하단 집 아이콘: 메인 페이지로 이동
- 클릭 시 별도의 선택 실루엣/테두리 표시 없음
- 고정 캔버스 크기: 1920×1080
- MAP: 은행동 65-5 위치의 와인색 마커, 드래그 이동, 휠/더블클릭/슬라이더 확대·축소

## GitHub Pages 배포
1. GitHub에서 새 Repository를 생성합니다.
2. 이 폴더 안의 `index.html`, `README.md`, `assets` 폴더를 저장소 최상위에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Deploy from a branch** 선택 후 Branch `main`, Folder `/ (root)`를 선택하고 Save합니다.
5. 배포가 완료되면 표시되는 GitHub Pages 주소로 접속합니다.

지도는 Leaflet 및 OpenStreetMap 타일을 사용하므로 인터넷 연결이 필요합니다. OpenStreetMap 저작자 표시는 유지해 주세요.


## 지도
MAP 영역은 Google 지도 임베드로 표시되며, 주소 검색 위치는 대전광역시 중구 은행동 65-5입니다. 지도 내부의 Google 지도 기본 컨트롤로 이동 및 확대/축소할 수 있습니다.
