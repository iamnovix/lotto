# 두꺼비가 알려주는 로또당첨번호

로또 6/45 당첨번호 조회·예상번호·QR 당첨확인 사이트(PWA)입니다. 같은 사이트를 iOS·Android 앱으로도 배포합니다.
서버 없이 정적 파일과 GitHub Actions만으로 동작합니다.

> 개인이 만든 비공식 분석 사이트입니다. 로또는 무작위 추첨이라 예상번호가 당첨 확률을 높이지 않습니다.

## 파일 구조

### 페이지
- `index.html` : 메인 — 다음 회차 예상번호 생성기 (설정·번호별 가중치·백테스트)
- `results.html` : 당첨번호 조회 (1회 ~ 최신 회차, 번호별 출현 횟수, 로또 명당 TOP 5·지역별 명당)
- `check.html` : QR 당첨확인 (카메라로 용지 QR 스캔 또는 번호 직접 입력, `vendor/jsQR.js` 사용)
- `saju.html` : 생년월일로 보는 사주 행운번호
- `privacy.html` : 개인정보처리방침 (앱스토어 심사용)
- `predict.html` : 옛 주소 호환용 — 메인(`./`)으로 이동만 함

### PWA·앱 연결
- `manifest.webmanifest`, `sw.js` : 홈 화면 설치·오프라인 지원 (항상 최신 파일 우선, 연결 안 될 때만 캐시 사용)
- `*.png` : 아이콘·로고·공유 이미지(`og.png`)
- `.well-known/assetlinks.json` : Android 앱(TWA)과 사이트 도메인 연결

### 데이터 (`data/`)
- `lotto.csv` : 전체 당첨번호 (엑셀에서 바로 열림)
- `lotto.js` : 웹페이지가 읽는 당첨번호 데이터 (자동 생성, 직접 고치지 마세요)
- `stores.js`, `stores_raw.csv`, `stores_meta.txt` : 1등 판매점(명당) 데이터 (자동 생성)

### 스크립트 (`scripts/`)
- `update.ps1` : 동행복권에서 새 회차를 받아 `lotto.csv`, `lotto.js` 갱신
- `stores.ps1` : 1등 판매점(명당) 데이터 갱신

### 자동화 (`.github/workflows/`)
- `update.yml` : 매주 토요일 22:30(한국시간) 데이터 갱신 후 사이트 배포 (실패 시 일요일 09:00 재시도, push 때도 배포)
- `ios.yml` : (수동 실행) iOS 앱을 빌드해 TestFlight에 업로드
- `appstore-meta.yml` : (수동 실행) `appstore/` 의 설명·키워드·스크린샷을 App Store Connect에 업로드 (심사 제출은 안 함)

### iOS 앱
- `ios/ios-project.zip` : iOS 앱 Xcode 프로젝트 (`Dukkebi`, 푸시 알림 포함)
- `appstore/metadata/` : App Store 스토어 문구 (이름·부제·설명·키워드·URL·카테고리)
- `fastlane/Deliverfile` : fastlane deliver 설정

---

## 1. GitHub에 올리기 (최초 1회)

1. <https://github.com> 에 가입하고 로그인합니다.
2. 오른쪽 위 **+** → **New repository**
   - Repository name: 예) `lotto`
   - **Public** 선택 (무료 계정은 Public 저장소만 Pages 사용 가능)
   - **Create repository**
3. 새 저장소 화면에서 **uploading an existing file** 링크를 누릅니다.
4. 이 폴더(`lotto-site`) **안의 내용 전부**를 선택해 브라우저로 끌어다 놓습니다.
   (`.github`, `.well-known`, `data`, `scripts`, `vendor` 등 모든 폴더와 `*.html`, `*.png`, `sw.js`, `manifest.webmanifest`, `README.md`)
   → 아래 **Commit changes** 클릭
5. 파일 목록에 `.github` 폴더가 보이는지 확인합니다.
   안 보이면: **Add file → Create new file** → 파일 이름 칸에 `.github/workflows/update.yml` 입력 →
   이 폴더의 `.github/workflows/update.yml` 내용을 복사해 붙여넣기 → **Commit changes**

## 2. GitHub Pages 켜기

1. 저장소의 **Settings → Pages**
2. **Build and deployment → Source** 를 **GitHub Actions** 로 바꿉니다.
3. 저장소의 **Actions** 탭 → 왼쪽 **로또 데이터 갱신 및 배포** → **Run workflow** → **Run workflow**
4. 1~2분 뒤 초록색 체크가 뜨면 완료. 주소는 `https://내아이디.github.io/lotto/`
   (Settings → Pages 맨 위에도 표시됩니다)

이후로는 **매주 토요일 22:30**에 새 회차를 받아 자동으로 사이트가 갱신됩니다.
토요일에 실패하면 일요일 09:00에 한 번 더 시도합니다.

## 3. 내 도메인 연결

1. 가비아·후이즈·Cloudflare 등에서 도메인을 구매합니다. 예) `mylotto.com`
2. GitHub 저장소 **Settings → Pages → Custom domain** 에 `www.mylotto.com` 입력 → **Save**
3. 도메인 구매한 곳의 **DNS 관리** 화면에서 아래 레코드를 추가합니다.

   | 타입 | 이름(호스트) | 값 |
   |---|---|---|
   | CNAME | `www` | `내아이디.github.io` |
   | A | `@` (비워두기) | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

   A 레코드 4개는 `www` 없이 `mylotto.com` 으로 들어와도 연결되게 해 줍니다.
4. 몇 분 ~ 최대 하루 뒤 Settings → Pages 에서 DNS 확인이 끝나면 **Enforce HTTPS** 를 체크합니다.
5. (권장) 계정 **Settings → Pages → Add a domain** 에서 도메인 소유 인증을 해 두면
   다른 사람이 내 도메인을 가로채 쓰는 것을 막을 수 있습니다.

## 4. 문제가 생겼을 때

- **Actions 에 노란 경고 "새 회차를 받아오지 못했습니다"**
  동행복권 사이트 점검이거나, 해외(GitHub 서버) 접속이 막힌 경우입니다. 사이트는 기존 데이터로 그대로 유지됩니다.
  계속 실패하면 내 PC에서 직접 갱신하세요:
  ```
  powershell -ExecutionPolicy Bypass -File scripts\update.ps1
  ```
  그다음 바뀐 `data/lotto.csv`, `data/lotto.js` 두 파일을 GitHub `data` 폴더에 다시 업로드하면 자동 배포됩니다.
- **자동 실행이 멈춤**: 저장소에 60일간 활동이 없으면 GitHub가 예약 실행을 끕니다.
  Actions 탭에서 **Enable workflow** 를 누르면 다시 켜집니다.
- **새 회차가 사이트에 안 보임**: 브라우저 캐시 때문일 수 있습니다. 10분쯤 뒤 새로고침(Ctrl+F5) 해 보세요.

## 5. iOS 앱 배포 (수동)

1. 저장소 **Settings → Secrets and variables → Actions** 에 비밀값 4개를 등록합니다.
   - `APPLE_TEAM_ID` : 애플 개발자 팀 ID (10자리)
   - `ASC_KEY_ID` : App Store Connect API 키 ID
   - `ASC_ISSUER_ID` : App Store Connect API 발급자(Issuer) ID
   - `ASC_KEY_P8` : 내려받은 `AuthKey_XXXX.p8` 파일 내용 전체
2. **Actions → iOS 앱 빌드 및 TestFlight 업로드 → Run workflow** : 앱을 빌드해 TestFlight에 올립니다.
3. 스토어 문구나 스크린샷을 바꾸려면 `appstore/` 폴더를 수정한 뒤
   **Actions → App Store 스토어 정보 올리기 → Run workflow** 를 실행합니다. 심사 제출은 App Store Connect에서 직접 합니다.
