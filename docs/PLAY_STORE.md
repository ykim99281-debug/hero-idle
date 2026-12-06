# 구글 플레이 출시 안내

웹 게임을 안드로이드 앱(TWA)으로 감싸서 올리는 방법입니다. 앱 안에서는 주소창 없이 전체 화면으로 열립니다.

## 준비물
- 구글 플레이 개발자 계정 (등록비 $25, 1회)
- PC (Node.js 18+, JDK 17)

## 순서
1. `npm i -g @bubblewrap/cli`
2. 이 저장소를 받고 `bubblewrap init --manifest=https://ykim99281-debug.github.io/hero-idle/manifest.webmanifest` 실행 (또는 `twa-manifest.json` 사용)
3. `bubblewrap build` → `app-release-bundle.aab` 와 `android.keystore` 생성 (키스토어는 꼭 백업)
4. Play Console에서 앱 만들기 → 프로덕션/비공개 테스트에 `.aab` 업로드
5. Play Console → 설정 → 앱 무결성 → 앱 서명의 **SHA-256 지문** 복사
6. 저장소에 `.well-known/assetlinks.json` 추가 (아래 형식). 이게 있어야 주소창이 사라집니다.

```json
[{"relation":["delegate_permission/common.handle_all_urls"],
  "target":{"namespace":"android_app","package_name":"com.ykim99281.herokeuki",
  "sha256_cert_fingerprints":["여기에 SHA-256 지문"]}}]
```

참고: 프로젝트 사이트 주소(`github.io/hero-idle/`)에서는 `.well-known`이 도메인 루트에 있어야 해서,
정식 출시에는 저장소 이름을 `ykim99281-debug.github.io` 로 만들어 루트에 두거나 커스텀 도메인을 쓰는 것을 권장합니다.

## 스토어 등록 정보
- 개인정보처리방침 URL: https://ykim99281-debug.github.io/hero-idle/privacy.html
- 카테고리: 게임 > 롤플레잉(또는 방치형)
- 콘텐츠 등급 설문, 데이터 보안 섹션(닉네임·게임 진행 데이터 수집, 전송 시 암호화, 삭제 요청 가능) 작성
- 광고/인앱결제 없음
- 스크린샷: 휴대폰 2장 이상(1080x1920 권장), 아이콘 512x512 (`icon-512.png`), 피처 그래픽 1024x500 (`store/` 폴더 참고)
