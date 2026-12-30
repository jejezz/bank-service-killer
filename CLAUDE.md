릴리스·버전·패키징·정보 창·아이콘·라이선스·UI/UX·글꼴·언어·테마는
https://github.com/jejezz/application-release-templates/tree/main/conventions
규약을 따른다. 이 앱에 적용된 규약 버전: conventions-v1 (미적용: 아이콘 소품 글리프는 임시, README 스크린샷·GIF)

- 아이콘은 연두 윤곽 방패 + 전원 기호 + 오른쪽 아래 고양이 발자국 도장(트레이 아이콘 `assets/icon/tray_icon.ico`는 도장·판 없이 방패 글리프만이며 같은 스크립트가 만든다)이다(2026-12-18, 규약 icons.md의 "도장 방식"). `python3 tool/icon/make_bank_icon.py`가 만든다. 판은 크림색 단색, Windows·Linux는 판 없이 모양만. 도장은 모든 앱이 같은 크기(마스터 1024px에서 388px)다. 손으로 고치지 않는다. `generate_icons.py`는 공통 파일 사본이라 건드리지 않는다. 고양이 원본·`cat.json`은 쓰지 않는다.

# Bank Service Killer

금융보안·키보드보안 같은 상주 서비스를 뱅킹할 때만 켜고 끄고, 실제로 on/off 되었는지 검증하는 **Windows 전용** Flutter 앱.
macOS/Linux 플랫폼은 만들지 않는다 (릴리스 워크플로도 Windows 잡만 둔다). 서비스 제어에 관리자 권한이 필요해 `runner.exe.manifest`가 `requireAdministrator`를 요청한다.
서비스 제어는 `sc.exe`/PowerShell/`reg.exe` 호출 (`lib/service_manager.dart`), 감시 목록은 `%APPDATA%\BankServiceKiller\watchlist.json`.

## 제목 표시줄과 앱 바

- 공통 규약 `conventions/title-bar.md` 적용(2026-12-30). OS가 그리는 제목 표시줄을 바로 아래 앱 바와 같은 색으로 잇고, 창 테두리는 구분선 색을 그 위에 섞어 그린다(`lib/window/title_bar_style.dart`, `windows/runner/title_bar.*`). 제목은 숨기고 첫 화면 앱 바에 아이콘과 앱 이름을 둔다(`lib/window/app_bar_title.dart`). `main.cpp`가 창 제목으로 이미 떠 있는 창을 찾으므로 창 제목은 앱 이름 그대로 둔다. `FocusTint`는 다시 넣지 않는다.
