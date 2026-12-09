# 김소희 캐릭터 소개 사이트

이 저장소는 GitHub Pages로 공개할 수 있는 정적 웹사이트입니다.

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 ZIP 파일의 압축을 풉니다.
3. 압축을 푼 폴더 안의 `index.html`, `README.md`, `.nojekyll` 파일을 저장소의 **최상위(root)** 에 업로드합니다.
   - `index.html`이 저장소 최상위에 있어야 첫 화면으로 표시됩니다.
4. 저장소의 **Settings → Pages** 로 이동합니다.
5. **Build and deployment**에서 **Deploy from a branch**를 선택합니다.
6. Branch는 `main`, 폴더는 `/(root)`로 선택하고 **Save**를 누릅니다.
7. 잠시 기다린 뒤 Pages 설정 화면에 표시되는 사이트 주소로 접속합니다.

## 참고

- 캐릭터 이미지는 `index.html` 안에 포함되어 있어 별도 이미지 파일을 올릴 필요가 없습니다.
- 글꼴은 Google Fonts를 사용하므로 인터넷 연결이 없으면 기본 글꼴로 표시될 수 있습니다.
- 수정할 때는 `index.html`을 편집한 뒤 같은 파일을 저장소에 다시 업로드하면 됩니다.
