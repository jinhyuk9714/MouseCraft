<p align="center">
  <img src="App/Assets.xcassets/AppIcon.appiconset/icon_256x256.png" width="128" alt="MouseCraft Icon"/>
</p>

# MouseCraft

MouseCraft는 서드파티 마우스를 macOS에서 더 자연스럽게 쓰기 위한 오프라인 메뉴바 유틸리티입니다. 스크롤 보간, 버튼 리맵, 마우스 제스처, 앱별/기기별 프로필을 제공하며 네트워크 기능 없이 로컬에서 동작합니다.

## 문제 의식

macOS의 트랙패드는 부드럽지만 일반 마우스는 앱마다 스크롤 감각이 달라지고, 사이드 버튼이나 제스처를 원하는 방식으로 쓰기 어렵습니다. MouseCraft는 마우스 입력을 로컬에서 가로채고 조정해, 별도 클라우드 연동 없이 일관된 조작감을 만드는 데 초점을 둡니다.

## 주요 기능

- CVDisplayLink 기반 픽셀 보간 스크롤
- 사이드 버튼(Button 4/5)을 키보드 단축키로 매핑
- 버튼을 누른 채 드래그하는 마우스 제스처
- 앱별 스크롤, 리맵, 제스처 프로필
- HID 기반 디바이스 감지와 기기별 프로필
- 설정 JSON 가져오기/내보내기
- 메뉴바 상태 관리와 온보딩 화면
- Accessibility 권한만 사용하는 오프라인 동작

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 앱 | Swift, SwiftUI, AppKit 연동 |
| 입력 처리 | CGEventTap, HID 디바이스 감지 |
| 렌더/타이밍 | CVDisplayLink |
| 설정 | UserDefaults, JSON import/export |
| 프로젝트 생성 | XcodeGen |
| 자동화 | Makefile, GitHub Actions |
| 테스트 | XCTest |

## 프로젝트 구조

```text
MouseCraft/
├── App/               # 앱 본체, 입력 엔진, 설정 화면, 메뉴바
├── Tests/             # 스크롤/리맵/제스처/설정 테스트
├── docs/              # 추가 문서
├── Makefile           # 빌드, 테스트, 패키징 명령
├── project.yml        # XcodeGen 설정
└── icon.svg
```

## 로컬 빌드

요구 사항:

- macOS 13.0 이상
- Xcode
- XcodeGen

```bash
brew install xcodegen
make gen
make build
make run
```

첫 실행 시 시스템 설정에서 Accessibility 권한을 허용해야 마우스 이벤트를 가로채고 수정할 수 있습니다.

## 검증과 패키징

```bash
make test
make release
make package
```

`make package`는 Release 앱을 빌드한 뒤 DMG, ZIP, SHA256 체크섬을 `.build/` 아래에 생성합니다. 서명된 DMG를 공증하려면 `TEAM_ID`와 `NOTARIZE_KEYCHAIN_PROFILE` 값을 환경에 맞게 넘겨 `make notarize`를 실행합니다.

## 개인정보와 권한

MouseCraft는 마우스 입력을 수정하기 위해 Accessibility 권한을 사용합니다. 저장소 구조상 네트워크 API나 원격 분석 코드는 포함되어 있지 않으며, 설정은 로컬에 저장됩니다.

## 제거

```bash
defaults delete com.jinhyuk9714.MouseCraft
```

앱을 종료한 뒤 `MouseCraft.app`을 삭제하면 됩니다.

## 라이선스

Copyright 2026 MouseCraft contributors. All rights reserved.
