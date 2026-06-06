# 연재의 다이어리 (Yeonjae's Diary)

연재가 아이폰에서 쓰는 1인용 그림일기 PWA입니다. **단일 `index.html`** 한 파일이 앱 전체이고, 데이터는 폰의 **localStorage**에만 저장됩니다(서버·DB 없음). 매월 배경은 연재의 수채화 그림으로 바뀝니다.

---

## 1. 폴더 구조

```
(저장소 루트)
├── index.html              ← 앱 본체 (이 파일 하나가 전부)
└── calendar_images/
    ├── cover_01.png        ← 표지(진입 화면) 1장
    ├── c_01.png            ← 1월 배경
    ├── c_02.png            ← 2월 배경
    ├── ...
    └── c_12.png            ← 12월 배경
```

- `index.html`은 `calendar_images/cover_01.png` 와 `calendar_images/c_01.png` ~ `c_12.png`를 **상대경로**로 불러옵니다.
- 아직 없는 달의 그림은 **샘플 그림(1월 그림 축소본)이 자동 대체**됩니다. 그래서 그림을 다 안 넣어도 앱은 정상 동작합니다. 그림을 채울수록 그 달이 진짜 그림으로 바뀝니다.
- 지금 `calendar_images/c_01.png`에 업로드해 주신 1월 그림을 예시로 넣어 뒀습니다. 나머지 그림을 같은 규칙의 파일명으로 추가하면 됩니다.

### 그림 준비 팁
- **세로로 긴 그림**(아이폰 화면용)을 권장합니다. 업로드해 주신 1월 그림 비율(가로:세로 ≈ 1 : 1.78)을 기준으로 맞추면 가장 잘 맞습니다.
- **위쪽 약 35%에 그림, 아래쪽 약 65%는 연한 배경**으로 두면, 그 아래에 달력/일기 카드가 자연스럽게 얹힙니다.
- 파일 형식은 `png` 또는 `jpg`. 파일명은 위 규칙을 정확히 지켜주세요(`c_01.png` … 한 자리 수도 `0`을 붙여 두 자리).

---

## 2. GitHub Pages로 배포

1. GitHub에 저장소를 만들고 위 폴더 구조 그대로 올립니다.
   ```bash
   git init
   git add index.html calendar_images
   git commit -m "연재 다이어리"
   git branch -M main
   git remote add origin https://github.com/<아이디>/<저장소>.git
   git push -u origin main
   ```
2. 저장소 **Settings → Pages** → *Build and deployment* 의 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 지정하고 저장.
3. 잠시 뒤 `https://<아이디>.github.io/<저장소>/` 주소가 생깁니다. 이 주소가 연재가 들어갈 곳입니다.

> 모든 경로가 상대경로라서 프로젝트 하위 경로(`/<저장소>/`)에서도 그대로 동작합니다.

---

## 3. 아이폰(아이폰 11)에 설치

1. **Safari**로 위 GitHub Pages 주소를 엽니다. (크롬 말고 사파리여야 홈 화면 추가가 깔끔합니다.)
2. 하단 **공유 버튼** → **홈 화면에 추가** → 추가.
3. 홈 화면 아이콘으로 열면 주소창 없는 전체화면 앱처럼 실행됩니다.

---

## 4. 백업 / 복원 (가장 중요)

> ⚠️ 일기는 **이 폰 안에만** 저장됩니다. iOS는 앱(웹앱 포함)을 한동안 열지 않으면 저장된 데이터를 정리해버릴 수 있습니다. **가끔씩 내보내기로 백업**해 두는 걸 권합니다. (앱이 7일 넘게 백업이 없으면 달력 위에 알림을 띄웁니다.)

- **내보내기 (공유하기)**: 설정 ⚙️ → *내보내기*. iOS **공유 시트**가 떠서 **에어드랍 · 메일 · 메시지 · "파일"에 저장 · iCloud Drive** 등으로 백업 파일(`yeonjae-diary-YYYYMMDD.json`)을 보낼 수 있습니다. 메일로 보낼 땐 이 공유 시트의 "메일"을 고르면 파일이 첨부됩니다.
  - 공유 기능을 지원하지 않는 환경에서는 자동으로 **파일 다운로드**로 넘어갑니다.
  - 설정에 *백업 파일 저장*(다운로드) 항목도 따로 있습니다.
- **불러오기 (합치기)**: 설정 → *불러오기* → 백업 `.json` 파일 선택. 기존 일기를 지우지 않고 **합칩니다**.

### 불러오기(병합) 규칙
같은 날짜에 대해 해시(내용 지문)를 비교합니다.
- 내용이 **완전히 같으면** → 건너뜀(중복 방지).
- 같은 날짜인데 **내용이 다르면** → 어느 쪽도 버리지 않고 **두 내용을 모두 보존**합니다. 구체적으로 글은 `— ✦ —` 구분선으로 이어 붙이고, 스티커는 합치며(합집합), 기분·날씨는 더 최근에 수정된 쪽을 사용합니다.
- 그 날짜가 한쪽에만 있으면 → 그대로 추가.

> 7번 결정사항을 "데이터를 잃지 않는 합치기"로 해석한 결과입니다. 혹시 "같은 날짜면 새 파일로 덮어쓰기" 쪽을 원하셨다면 `combineEntries()` 부분만 바꾸면 됩니다.

---

## 5. 공휴일 수정 방법

2026년 대한민국 공휴일은 `index.html` 안의 `HOLIDAYS` 객체 한 곳에 모여 있습니다. (`'MM-DD': '이름'` 형식)

반영된 2026년 빨간날: 신정, 설날(2/16~18), 삼일절+대체(3/2), **근로자의날(5/1)**, 어린이날, 부처님오신날+대체(5/25), **지방선거(6/3)**, 현충일, **제헌절(7/17, 18년 만에 부활)**, 광복절+대체(8/17), 추석(9/24~26), 개천절+대체(10/5), 한글날, 성탄절. 일요일은 자동으로 빨간색 처리됩니다. 연재 생일(10/27)은 별도로 🎂 표시됩니다.

날짜를 더하거나 빼려면 `HOLIDAYS`에서 한 줄만 고치면 됩니다.

---

## 6. (선택) 오프라인 완전 지원

지금도 한 번 연 뒤에는 대체로 오프라인에서 열리지만, 비행기/지하철에서 **확실한 오프라인**을 원하면 서비스워커를 추가하세요. (단일 파일 유지를 원하면 생략해도 됩니다.)

`sw.js`를 `index.html` 옆에 두고:
```js
const C='yeonjae-v1';
const ASSETS=['./','./index.html',
  './calendar_images/cover_01.png',
  './calendar_images/c_01.png','./calendar_images/c_02.png','./calendar_images/c_03.png',
  './calendar_images/c_04.png','./calendar_images/c_05.png','./calendar_images/c_06.png',
  './calendar_images/c_07.png','./calendar_images/c_08.png','./calendar_images/c_09.png',
  './calendar_images/c_10.png','./calendar_images/c_11.png','./calendar_images/c_12.png'];
self.addEventListener('install',e=>e.waitUntil(caches.open(C).then(c=>c.addAll(ASSETS).catch(()=>{}))));
self.addEventListener('fetch',e=>{
  const u=new URL(e.request.url);
  if(u.hostname.includes('open-meteo')) return;            // 날씨는 항상 네트워크
  e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request)));
});
```
`index.html`의 `init()` 끝에 한 줄 추가:
```js
if('serviceWorker' in navigator){ navigator.serviceWorker.register('./sw.js').catch(()=>{}); }
```

---

## 7. 데이터 구조 (유지보수용)

localStorage 키 `yeonjae-diary:v1` 안에 JSON 한 덩어리로 저장됩니다.

```json
{
  "schemaVersion": 1,
  "profile":  { "displayName": "김연재", "birthday": "10-27" },
  "settings": { "useGeo": false, "lastBackupAt": 1730000000000 },
  "entries": {
    "2026-01-01": {
      "text": "오늘은…",
      "mood": "😊",
      "weather": { "i": "🌨️", "l": "눈", "temp": -2, "place": "용인 동천동", "source": "auto" },
      "decor": [ { "e": "🐴", "x": 50, "y": 45, "sc": 1.2, "r": 15 } ],
      "createdAt": 1730000000000,
      "updatedAt": 1730000000000
    }
  }
}
```

- `entries` 키는 `YYYY-MM-DD`. 한 날짜에 한 건.
- 글·기분·스티커가 하나도 없는 날은 저장되지 않습니다(달력 점 ●은 이 "내용 있는 날"에만 찍힘). 날씨만으론 일기로 치지 않습니다.
- `decor`의 좌표 `x`,`y`는 일기 페이지 기준 **퍼센트**, `sc`는 크기 배율, `r`는 회전(도).
- 날씨는 [Open-Meteo](https://open-meteo.com) 무료 API를 브라우저에서 직접 호출합니다(키 불필요). 기본 좌표는 용인 동천동, 설정에서 "현재 위치"로 바꿀 수 있습니다.

---

### 1차 버전에 들어가지 않은 것
사진 첨부, 비밀번호 잠금은 1차에서 제외했습니다(결정사항 2·5). 사진을 넣게 되면 용량이 커져 localStorage만으론 부족하니, 그때는 IndexedDB로 구조를 바꾸는 걸 권합니다.
