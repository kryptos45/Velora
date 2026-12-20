# Velora

**Windows 11용 YouTube Music 싱크 가사 위젯** · v2.3.0 · Windows x64 · Electron

작업 중에는 현재 가사만 또렷하게 보이는 작은 미니바를 사용하고, 음악에 집중하고 싶을 때는 앨범 아트와 가사를 전체 화면으로 펼칠 수 있습니다.

## 한 곡을 세 가지 화면으로

미니바를 작업 창 아래에 두고 가사를 따라가거나, 앨범 아트와 가사를 전체 화면으로 크게 볼 수 있어요. 앨범 커버를 누르면 미니바로 바뀌고, 미니바의 가운데 가사를 누르면 전체 화면으로 돌아가요.

| 화면 | 단축키 | 사용 방법 |
| --- | --- | --- |
| 미니바 | `1` | 기본 400×50. 가사 세 줄만 표시하고 위아래 줄을 잡아 이동합니다. |
| LP | `2` | 재생 중 회전하는 음반과 함께 가사를 봅니다. |
| 가사 창 | `3` | 원하는 가사를 클릭해 해당 구간으로 이동합니다. `F`로 전체 화면을 전환합니다. |

## 음악 탐색

- **검색과 재생**　곡명, 아티스트, 앨범을 검색하고 좋아요 목록, 재생목록, 대기열을 조회합니다. 곡을 듣는 중에도 다른 곡을 검색할 수 있습니다.
- **싱크 가사**　LRCLIB에서 먼저 찾고 다른 가사 제공처와 YouTube 자막을 확인합니다. 커버곡의 검색 결과가 맞지 않으면 설정에서 LRC 파일을 열 수 있습니다.
- **한국어 번역**　Google 번역 또는 개인 API 키를 사용하는 Gemini 번역을 선택합니다. Gemini 번역 결과는 이 PC에 저장합니다.
- **화면과 재생 제어**　앨범 색상 배경과 이퀄라이저를 지원합니다. 항상 위 표시는 기본으로 꺼져 있습니다.

## 소스와 Git 기록 복원

[Velora.bundle.b64](./archive/Velora.bundle.b64)는 앱 소스, 브라우저 확장, 테스트, 미리보기와 7개 태그를 담은 Git 번들을 텍스트로 변환한 파일입니다. 원본 배포 ZIP에서 소스를 복원하면서 Electron 실행 파일과 설치된 의존성, 외부 가사 제공 코드의 고정 쿠키 값은 제외했습니다. 각 버전 태그는 배포 시점의 소스에 대응합니다.

Git이 설치된 Windows PC에서 이 저장소를 내려받고, `archive` 폴더가 보이는 위치에서 PowerShell로 다음 명령을 실행하세요. 빈 작업 폴더에서 시작하고 기존 `Velora.bundle` 파일이나 `Velora-source` 폴더가 있으면 먼저 다른 경로를 선택하세요.

```powershell
$ErrorActionPreference = "Stop"
$bundle = Join-Path (Get-Location) 'Velora.bundle'
if ((Test-Path $bundle) -or (Test-Path 'Velora-source')) { throw 'Choose a clean folder.' }
$data = [Convert]::FromBase64String((Get-Content -Raw .\archive\Velora.bundle.b64))
[IO.File]::WriteAllBytes($bundle, $data)
$expected = 'cd1f472dab3e3ed164ea5006b2c308aaee3ee420bb61c219aac48d772ec1b09e'
if ((Get-FileHash $bundle -Algorithm SHA256).Hash -ne $expected) { throw 'Checksum mismatch' }
git clone -b main $bundle Velora-source
git -C Velora-source tag --list
```

복원한 `Velora-source` 안의 README에서 미니바 애니메이션, 음악 홈 화면, 실행 방법과 테스트 기록을 볼 수 있습니다.

## 버전별 개발 기록

| 버전 | 배포일 | 주요 변경 |
| --- | --- | --- |
| 2.3.0 | 2026-12-18 | 400×50 미니바, 가사 이동과 흐림 전환, 전용 Google 로그인 창과 호환 모드 |
| 2.2.0 | 2026-12-18 | 앱 자체 음악 홈, 검색과 개인 음악 목록, 가사 전용 미니바 |
| 2.1.0 | 2026-12-18 | 창 조작 버튼 통합, 앨범 커버로 미니바 전환, 영상 모드 제거 |
| 2.0.2 | 2026-12-14 | 로그인과 플레이어 코드 분리, 화면 종료 감지와 복구 |
| 2.0.1 | 2026-12-14 | 한국 Google 로그인 주소 처리와 임시 세션 |
| 2.0.0 | 2026-12-14 | 검색과 가사를 한 창에 통합, 항상 위 표시 기본 해제 |
| 1.0.0 | 2026-12-14 | 싱크 가사, 번역, 미니바, LP, 전체 화면과 브라우저 확장 |

## 사용 방법

Windows용 2.3.0 배포 ZIP을 모두 풀고 `Velora230/Velora.exe`를 실행합니다. 첫 화면의 **데모 듣기**는 로그인 없이 가사와 화면 전환을 확인할 수 있습니다. 프로그램을 업데이트하려면 트레이 아이콘에서 먼저 종료합니다.

| 조작 | 단축키 |
| --- | --- |
| 음악 탐색 ↔ 가사 | `F2` |
| 검색창 선택 | `Ctrl + K` 또는 `Ctrl + L` |
| 재생 · 일시정지 / 음소거 | `Space` / `M` |
| 5초 뒤로 · 앞으로 | `←` / `→` |
| 곡별 가사 싱크 0.1초 조정 | `↑` / `↓` |
| 번역 전환 | `T` |

## 로그인과 확인 범위

Google 인증은 별도 창에서 진행합니다. 로그인 창이 종료되면 **Google 로그인 다시 시도**를 누르세요. 같은 오류가 반복되면 **호환 모드로 다시 시작**을 선택하면 이번 실행에서 그래픽 가속이 꺼집니다.

2.3.0 배포 당시 단위 테스트 32개와 앱 동작 점검 49개를 통과했습니다. Linux Electron에서 테스트 오디오와 모의 응답으로 동작을 점검했습니다. 실제 Google 아이디 입력 화면까지 확인했고, Windows 11 실기에서의 로그인 완료와 스트리밍은 검증하지 못했습니다.

## 출처와 데이터 처리

- 곡 정보가 가사 검색 서비스로 전송됩니다. 번역을 켜면 가사가 번역 서비스로 전송됩니다. Gemini 요금 및 한도는 계정에 따라 다릅니다.
- 비공식 YouTube Music 연동으로 사이트 구조, 계정, 지역 및 이용권에 따라 일부 기능이 제한될 수 있습니다. Apple, Google, YouTube의 공식 제품이 아닙니다.
- [Linea](https://github.com/Saynotrue/Linea) 일부 코드와 [Syncanto](https://github.com/alfzcore/Syncanto)의 가사 제공 코드를 활용했습니다. 각각 ISC와 MIT 라이선스를 따릅니다.
