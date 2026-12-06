# 용사 키우기

HTML5 방치형 RPG. 한 파일(`index.html`)로 동작하고, 폰에 앱처럼 설치(PWA)할 수 있어요.

▶ 플레이: https://ykim99281-debug.github.io/hero-idle/

## 폴더 구조
| 경로 | 내용 |
|---|---|
| `index.html` | 게임 전체 |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | 앱 설치·오프라인 (PWA) |
| `terms.html`, `privacy.html` | 이용약관, 개인정보 처리방침 (게임 안 내용과 같음) |
| `twa-manifest.json` | 구글 플레이용 앱(TWA) 빌드 설정 |
| `store/` | 스토어 등록 자료: 소개 문구(`listing.md`), 스크린샷, 피처 그래픽, 아이콘 원본 |
| `docs/PLAY_STORE.md` | 구글 플레이 출시 순서 |

Firebase 보안 규칙은 이 저장소에 두지 않아요.
