# Stage Light 설치 파일

무대 조명 연출을 짜서 Unity 애니메이션 클립(.anim)으로 굽는 프로그램 Stage Light 의 설치 파일을 두는 곳입니다.

## 받기

[최신 버전](../../releases/latest)에서 받습니다.

| 파일 | 쓰는 곳 |
|---|---|
| `StageLight-Setup-…-win-x64.exe` | 윈도우 설치판. 새 버전이 나오면 스스로 받아 두고, 앱을 끌 때 설치합니다 |
| `StageLight-…-win-x64-portable.exe` | 윈도우 무설치판. 받아서 바로 실행합니다. 새 버전이 나오면 알려만 줍니다 |
| `StageLight-…-mac-arm64.dmg` | 맥 (애플 실리콘: M1 이후). 새 버전이 나오면 알려만 줍니다 |
| `StageLight-…-mac-x64.dmg` | 맥 (인텔). 새 버전이 나오면 알려만 줍니다 |

`latest.yml` 과 `.blockmap` 은 자동 업데이트가 쓰는 파일입니다. 받지 않아도 됩니다.

서명이 없는 프로그램이라 처음 실행할 때 Windows 가 "PC 보호" 창을 띄울 수 있습니다. "추가 정보" → "실행"을 누르면 됩니다.

맥에서는 dmg 를 열어 `Stage Light` 를 `응용 프로그램` 폴더로 끌어다 놓습니다. 애플 개발자 서명이 없는 앱이라 처음 한 번은 macOS 가 막습니다.

- macOS 15 이후: 한 번 열어 본 뒤(막힙니다) **시스템 설정 → 개인정보 보호 및 보안** 을 아래로 내려 **그래도 열기**.
- macOS 14 이전: Finder 에서 앱을 **오른쪽 클릭 → 열기 → 열기**.
- 그래도 안 열리거나 "손상되었다"고 나오면 터미널에서: `xattr -dr com.apple.quarantine "/Applications/Stage Light.app"`

무대 읽기와 굽기에는 Unity 가 필요합니다 (기준 2022.3.62f3, 없으면 깔려 있는 다른 버전으로 돌립니다).
