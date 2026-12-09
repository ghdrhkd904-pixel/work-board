# 업무 보드

개인 업무 할일 관리 앱 (견적설계 · 제조설계 · 인증 · 영업연동 · 루틴 · Follow-up) + 아이디어 메모 (작성 시각 자동 기록, #태그, 업무로 전환) + 캘린더 + 메일 붙여넣기로 업무 정리 (메일 내용은 브라우저 안에서만 처리)

## 앱 주소

**https://ghdrhkd904-pixel.github.io/work-board/**

휴대폰 카메라로 아래 QR코드를 찍으면 바로 열립니다.

<img src="qr.png" width="220" alt="업무 보드 접속 QR코드">

## 처음 연결 (기기마다 한 번만)

앱을 열면 나오는 **GitHub 연결** 창에 입력:

| 항목 | 값 |
|---|---|
| GitHub 아이디 | `ghdrhkd904-pixel` |
| 데이터 저장소 이름 | `work-board-data` |
| 키 | `github_pat_...` (본인이 따로 보관한 키) |

> 키는 이 저장소나 README에 절대 적지 마세요. 이 저장소는 공개(Public)입니다.
> 키를 잃어버렸거나 만료되면 https://github.com/settings/personal-access-tokens 에서 새로 만들고
> 앱의 **설정·루틴 → GitHub 연결 변경**에 넣으면 됩니다.
> (Repository access: `work-board-data`만 선택 / Permissions: Contents → Read and write)

## 홈 화면에 앱 아이콘 만들기

- **갤럭시 (크롬):** ⋮ → 홈 화면에 추가
- **갤럭시 (삼성 인터넷):** ≡ → 현재 페이지 추가 → 홈 화면
- **아이폰 (사파리):** 공유(□↑) → 홈 화면에 추가
- **PC (크롬/엣지):** 주소창 오른쪽 설치 아이콘 → 설치, 또는 Ctrl + D로 즐겨찾기

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 앱 화면 (업무 데이터는 들어 있지 않음) |
| `manifest.json`, `icon-*.png` | 홈 화면 아이콘 설정 |
| `qr.png` | 접속용 QR코드 |

업무와 메모 데이터는 비공개 저장소 `work-board-data`의 `data.json`에 저장됩니다.
