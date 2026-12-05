# 마인크래프트 조선 궁궐 방탈출

조선 궁궐을 배경으로 한 6개 장의 방탈출 웹 게임입니다.

## 플레이

https://joseon-palace-escape-2026.creamy-zebra-8672.chatgpt.site/

## 실행

별도의 설치나 빌드 없이 `dist/index.html`을 브라우저에서 열 수 있습니다.
로컬 웹 서버를 사용하려면 Python이 설치된 환경에서 다음 명령을 실행합니다.

```sh
python -m http.server 8000 --directory dist
```

브라우저에서 http://localhost:8000 에 접속합니다.

## 파일

- `dist/index.html`: HTML, CSS, JavaScript가 포함된 게임 코드
- `dist/game.html`: 함께 보관된 게임 페이지
- `dist/assets/`: 게임 이미지

진행 상황은 플레이하는 브라우저의 localStorage에 저장됩니다.

현재 Sites 원본 저장소의 파일을 가져왔으며 게임 코드와 이미지를 그대로 보관합니다.
