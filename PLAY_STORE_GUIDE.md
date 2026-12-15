# 내일찾기 (CareerPath Finder) Google Play 스토어 출시 가이드 (TWA / PWABuilder)

이 프로젝트는 **TWA(Trusted Web Activity)** 방식으로 Google Play 스토어에 무료 공개 앱(`.aab`)으로 출시할 수 있도록 PWA 설정이 구성되어 있습니다.

---

## 1. 배포 전 1분 체크

1. `public/privacy.html` 파일의 **5. 이용자 권리 및 개인정보 보호 문의처** 항목을 열어 `[개발자 공개 문의 이메일 입력 — 예: contact@example.com]` 부분을 **실제 Google Play 개발자 프로필에 등록할 공개 문의 이메일**로 변경하세요.
2. 변경 사항을 Git에 커밋/푸시하여 Vercel 프로덕션 배포를 완료하세요.

---

## 2. Vercel 배포 후 4개 경로 정상 확인

배포된 도메인(예: `https://your-domain.vercel.app`)에서 아래 4개 주소가 모두 정상 응답(`200 OK`)하는지 브라우저로 확인하세요.

- `https://<내도메인>/manifest.webmanifest` (앱 이름·아이콘 JSON 표시)
- `https://<내도메인>/sw.js` (서비스 워커 자바스크립트 표시)
- `https://<내도메인>/privacy` (개인정보처리방침 페이지 표시)
- `https://<내도메인>/.well-known/assetlinks.json` (Digital Asset Links JSON 표시)

---

## 3. PWABuilder로 `.aab` 및 서명 키(keystore) 생성하기

1. [PWABuilder](https://www.pwabuilder.com/)에 접속합니다.
2. 배포된 Vercel HTTPS 주소를 입력하고 **Start**를 클릭합니다.
3. Manifest / Service Worker 점수가 확인되면 **Package For Stores** → **Android**를 선택합니다.
4. 패키지 설정을 입력합니다.
   - **Package ID**: `kr.careerahead.twa` (또는 본인 도메인 역순 ID. 단, `public/.well-known/assetlinks.json`의 `package_name`과 정확히 일치해야 합니다.)
   - **App name / Short name**: `내일찾기`
   - **Signing key**: **New** 선택 (최초 생성 시)
   - **Fallback**: `Custom Tabs` 유지
5. 생성된 ZIP 파일을 다운로드하고 압축을 풉니다.
   - 안드로이드 앱 패키지: `*.aab`
   - 서명 키 파일: `signing.keystore` (및 비밀번호/별칭 정보가 담긴 텍스트)
   - ⚠️ **주의**: `signing.keystore`와 비밀번호는 분실하면 이후 앱 업데이트가 불가능하므로 안전한 곳에 반드시 백업하세요. (GitHub 등 공개 저장소에는 절대 올리지 마세요.)

---

## 4. Play Console 업로드 & 상단 주소창 제거 (`assetlinks.json`)

1. [Google Play Console](https://play.google.com/console)에서 개발자 계정 등록(일회성 \$25) 및 신원 확인을 완료합니다.
2. **앱 만들기** → 앱 이름(`내일찾기`), 기본 언어(`한국어`), **앱**, **무료**를 선택합니다.
3. **테스트 → 비공개 테스트**(또는 내부 테스트) 트랙에 PWABuilder에서 받은 `.aab` 파일을 먼저 업로드합니다.
4. Play Console 좌측 메뉴 **설정 → 앱 무결성(또는 앱 서명)** 화면에서 **앱 서명 키 인증서**의 **SHA-256 인증서 지문**(`AA:BB:CC:...` 형태)을 복사합니다.
   - ⚠️ 업로드 키(Upload key)가 아니라 **앱 서명 키(App signing key)**의 SHA-256 지문을 사용해야 합니다.
5. `public/.well-known/assetlinks.json` 파일을 열어 아래 두 값을 실제 값으로 수정한 뒤 Vercel에 재배포합니다.
   - `package_name`: PWABuilder에서 입력한 Package ID (기본값 `kr.careerahead.twa`)
   - `sha256_cert_fingerprints`: Play Console에서 복사한 앱 서명 키의 SHA-256 지문
6. 재배포 후 실제 안드로이드 기기에서 테스트 앱을 실행했을 때 **크롬 상단 주소창 없이 전체화면**으로 열리면 Digital Asset Links 인증이 완료된 것입니다.

---

## 5. Play Console 필수 설문 및 출시 체크리스트

### A. 앱 콘텐츠(정책) 설문
- **개인정보처리방침 URL**: `https://<내도메인>/privacy`
- **광고 포함 여부**: 아니요 (광고 없음)
- **콘텐츠 등급 (IARC)**: 교육/정보 앱 기준 설문 작성
- **타깃 연령층 및 가족 정책 주의**:
  - 본 앱은 초·중학생을 위한 교육 앱입니다. 타깃 연령에 **만 13세 미만**을 포함할 경우 Google Play **가족 정책(Families Policy)** 심사가 적용됩니다.
  - 가족 정책 심사를 받을 때는 앱 내 외부 링크, 개인정보 입력(선택 이메일 포함), 콘텐츠 등급 등이 어린이 보호 기준에 부합하는지 엄격히 검토되므로 심사 피드백에 맞춰 대응하세요.
- **데이터 보안(Data Safety) 설문 작성 기준**:
  - 회원가입/실명/연락처 등 필수 개인정보 수집: **없음**
  - 설문 결과·찜 목록·활동 통계: 사용자 기기 로컬 저장소(`localStorage`)에만 저장(외부 서버 전송 없음)
  - **미등록 직업 조사 요청(`/api/request-job`)**: 사용자가 선택적으로 이메일 주소를 직접 입력하는 경우에만 수집·전송됨 (`이메일 주소` - 선택 사항 / 앱 기능·사용자 지원 목적)
  - **Vercel Web Analytics**: 비식별 접속 집계 통계 활용

### B. 스토어 등록정보 그래픽 에셋
- **앱 아이콘**: `public/icons/icon-512.png` (`512 × 512` PNG)
- **그래픽 이미지(배너)**: `1024 × 500` PNG 별도 제작 필요
- **휴대전화 스크린샷**: 최소 2장 이상 (홈 화면, 8단계 퀘스트/캐릭터 결과 카드, 직업 도감, 생활비 시뮬레이터 화면 권장)

### C. 개인 개발자 계정 필수: 비공개 테스트 (12명 × 14일)
1. **비공개 테스트** 트랙에 `.aab` 출시 및 심사 제출
2. 테스터 이메일 목록 등록 후 **12명 이상의 테스터가 옵트인**하여 **14일 연속** 유지
3. 14일 경과 후 **프로덕션 액세스 신청** 질문 작성 → 승인되면 **프로덕션(공개)** 트랙에 출시 제출
