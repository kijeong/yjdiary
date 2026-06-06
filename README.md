# 연재의 다이어리 (Yeonjae's Diary)

연재가 아이폰에서 쓰는 1인용 그림일기 웹앱입니다. 앱 본체는 **단일 `index.html`**이고, 서버나 DB 없이 브라우저의 **localStorage**에만 일기를 저장합니다. GitHub Pages로 배포하며, 아이폰 Safari에서 **홈 화면에 추가**해서 PWA처럼 쓰는 것을 기준으로 합니다.

- GitHub 저장소: https://github.com/kijeong/yjdiary
- 배포 URL: https://kijeong.github.io/yjdiary/
- 대상 기기: iPhone Safari
- 구현 방식: HTML + CSS + Vanilla JS, 빌드 없음

---

## 폴더 구조

```text
(저장소 루트)
├── index.html                    # 앱 본체
├── README.md                     # 운영/유지보수 안내
├── docs/
│   └── PRD.md                    # 제품 요구사항 및 구현 명세
├── calendar_images/
│   ├── cover_01.png              # 표지 이미지
│   ├── c_01.png ~ c_12.png       # 1월~12월 달력 배경
│   └── c_MM_*.png                # 보조/후보 이미지, 현재 앱에서는 직접 참조하지 않음
└── .github/workflows/static.yml  # GitHub Pages 배포 워크플로우
```

`index.html`이 실제로 참조하는 이미지는 다음 규칙입니다.

- 표지: `calendar_images/cover_01.png`
- 월별 배경: `calendar_images/c_01.png` ~ `calendar_images/c_12.png`
- 이미지 로드 실패 시: `index.html` 안에 들어있는 샘플 이미지(`SAMPLE`)로 자동 대체

현재 배경 이미지는 모두 `941 x 1672` PNG입니다. 화면에서는 폭을 맞추고 상단 정렬하며, 달력 카드는 이미지 아래쪽의 여백 위에 반투명 카드로 올라갑니다.

---

## 주요 기능

- 표지 화면: `cover_01.png` 배경, 탭하면 달력으로 진입
- 2026년 전용 월간 달력
- 월별 수채화 배경 이미지
- 2026년 대한민국 공휴일 표시
- 연재 생일 `10-27` 특별 표시
- 날짜별 일기 작성
- 기분 이모지 선택
- Open-Meteo 기반 날씨 자동 기록
- 날씨 직접 선택
- 이모지 스티커 붙이기, 이동, 크기 조절, 회전, 삭제
- 자동 저장
- JSON 백업 내보내기/다운로드
- JSON 백업 불러오기 및 병합
- 마지막 백업이 오래된 경우 백업 알림 배너
- 전체 일기 삭제

---

## 데이터 저장

일기는 서버로 전송되지 않고, 사용 중인 브라우저 안에만 저장됩니다.

- 저장소: `localStorage`
- 키: `yeonjae-diary:v1`
- 형식: 전체 상태를 하나의 JSON 객체로 저장

```json
{
  "schemaVersion": 1,
  "profile": {
    "displayName": "김연재",
    "birthday": "10-27"
  },
  "settings": {
    "useGeo": false,
    "lastBackupAt": null
  },
  "entries": {
    "2026-01-01": {
      "createdAt": 1730000000000,
      "updatedAt": 1730000000000,
      "text": "오늘은...",
      "mood": "😊",
      "weather": {
        "i": "☀️",
        "l": "맑음",
        "temp": 3,
        "place": "용인 동천동",
        "source": "auto"
      },
      "decor": [
        { "e": "🐴", "x": 50, "y": 45, "sc": 1, "r": 0 }
      ]
    }
  }
}
```

날씨만 기록된 날은 일기로 보지 않습니다. 글, 기분, 스티커가 하나도 없는 날짜는 달력으로 돌아갈 때 저장 데이터에서 제거됩니다.

---

## 백업과 복원

iOS Safari와 홈 화면 웹앱의 localStorage는 기기/브라우저 정책에 따라 정리될 수 있습니다. 일기는 이 폰 안에만 있으므로 **정기적인 내보내기 백업이 중요합니다.**

설정에서 사용할 수 있는 백업 기능은 두 가지입니다.

- **내보내기 (공유하기)**: Web Share API가 가능하면 iOS 공유 시트로 JSON 파일을 보냅니다.
- **백업 파일 저장**: `yeonjae-diary-YYYYMMDD.json` 파일을 다운로드합니다.

불러오기는 기존 데이터를 지우지 않고 병합합니다.

- 같은 날짜의 내용 해시가 같으면 중복으로 보고 건너뜁니다.
- 같은 날짜지만 내용이 다르면 둘 다 보존합니다.
- 글은 `— ✦ —` 구분선으로 이어 붙입니다.
- 스티커는 합칩니다.
- 기분과 날씨는 더 최근 `updatedAt` 값을 가진 쪽을 우선합니다.

---

## 날씨

날씨는 브라우저에서 Open-Meteo API를 직접 호출합니다. API 키는 필요 없습니다.

- 기본 위치: 용인 동천동 (`37.322`, `127.097`)
- 설정에서 `현재 위치로 날씨`를 켜면 Geolocation API를 사용합니다.
- 위치 권한이 거부되거나 네트워크가 없으면 직접 선택으로 폴백합니다.
- 직접 선택 가능한 날씨: 맑음, 구름조금, 흐림, 비, 천둥번개, 눈, 안개, 무지개, 바람, 추워요, 더워요, 소나기

---

## 공휴일 관리

2026년 공휴일은 `index.html` 안의 `HOLIDAYS` 객체에서 관리합니다.

```js
const HOLIDAYS = {
  '01-01':'신정',
  '02-16':'설날',
  ...
};
```

일요일은 코드에서 자동으로 빨간색 처리하고, 토요일은 파란색으로 표시합니다. 연재 생일 `10-27`은 공휴일 객체와 별도로 특별 표시합니다.

---

## 배포

현재 저장소는 GitHub Pages로 배포됩니다.

- 배포 URL: https://kijeong.github.io/yjdiary/
- 기본 브랜치: `main`
- 배포 방식: `.github/workflows/static.yml`의 GitHub Actions 워크플로우
- 배포 대상: 저장소 전체 정적 파일

변경 후 배포 절차:

```bash
git add .
git commit -m "Update diary app"
git push
```

`main`에 push하면 GitHub Actions가 Pages 배포를 실행합니다.

---

## 아이폰에 설치

1. 아이폰 Safari에서 https://kijeong.github.io/yjdiary/ 를 엽니다.
2. 공유 버튼을 누릅니다.
3. **홈 화면에 추가**를 선택합니다.
4. 홈 화면 아이콘으로 실행합니다.

Chrome이 아니라 Safari에서 추가해야 iOS 홈 화면 웹앱 동작이 가장 안정적입니다.

---

## 개발 메모

- 빌드 단계가 없습니다. `index.html`을 수정하면 앱이 수정됩니다.
- 외부 런타임 의존성은 Google Fonts와 Open-Meteo API뿐입니다.
- PWA manifest는 `index.html`에서 런타임에 Blob으로 주입합니다.
- 서비스워커는 현재 없습니다. 완전한 오프라인 캐시가 필요하면 `sw.js`를 별도로 추가해야 합니다.
- 사진 첨부와 비밀번호 잠금은 1차 범위에서 제외되어 있습니다.
- 사진 기능을 추가하면 localStorage 용량 한계 때문에 IndexedDB 전환을 검토해야 합니다.
