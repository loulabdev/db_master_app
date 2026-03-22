# 정처기 필기 앱 배포 가이드

## 파일 구성
- index.html
- db_master_app.html

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소를 만듭니다.
2. 이 폴더의 파일 2개를 저장소 루트에 업로드합니다.
3. 저장소의 Settings로 들어갑니다.
4. Pages 메뉴를 엽니다.
5. Build and deployment에서 `Deploy from a branch`를 선택합니다.
6. Branch는 `main`, 폴더는 `/root`를 선택합니다.
7. 저장 후 1~3분 정도 지나면 배포 주소가 생성됩니다.

## 주의
- 첫 화면 파일명은 반드시 `index.html` 이어야 합니다.
- 앱 본문 파일은 `db_master_app.html` 입니다.
- 나중에 2과목, 5과목 앱을 추가할 때는 html 파일만 더 넣고 index.html에 링크를 추가하면 됩니다.
