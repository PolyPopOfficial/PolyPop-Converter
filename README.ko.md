[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

PolyPop!의 `.polypop` 프로젝트를 메시, UV, 머티리얼, 텍스처와 함께 FBX로 내보내는 가벼운 3D 프로젝트 변환기입니다.

- **버전:** 0.0.2
- **입력 / 출력:** `.polypop` (형식 1, 스키마 1) → `.fbx` (바이너리 7400)

![스크린샷](docs/screenshot.png)

## 1. PolyPop! Converter 소개

PolyPop! Converter는 PolyPop! 프로젝트(`.polypop`)를 Blender 등 3D 도구에서 열 수 있는 실제 FBX 파일로 바꿔 줍니다. 컴퓨터에서 완전히 오프라인으로 동작하며, 프로젝트를 편집하거나 업로드하지 않습니다.

## 2. 지원 플랫폼과 다운로드

| 플랫폼 | 파일 | 상태 |
| --- | --- | --- |
| Windows 10 / 11, 64비트 (x64) | `PolyPop-Converter-v0.0.2-Windows-x64.zip` | **정식 지원** |
| Linux, 64비트 (x64) | `PolyPop-Converter-v0.0.2-Linux-x64.AppImage` | **정식 지원** |
| macOS, Apple 실리콘 (arm64) | `PolyPop-Converter-v0.0.2-macOS-arm64.dmg` | **정식 지원** (공증 없음) |
| macOS, Intel (x64) | `PolyPop-Converter-v0.0.2-macOS-x64.dmg` | Experimental (빌드만 됨, 실제 기기에서 실행하지 않음) |
| Linux, ARM64 (arm64) | `PolyPop-Converter-v0.0.2-Linux-arm64.AppImage` | Experimental (빌드만 됨, 실제 기기에서 실행하지 않음) |

**정식 지원**은 빌드한 패키지를 실제 빌드 러너에서 실행하여 한글, 중국어, 일본어 파일명이 포함된 `.polypop`을 FBX로 변환한 플랫폼입니다. **Experimental**은 빌드만 되었고 실행하지 않은 플랫폼입니다. Experimental 패키지는 동작하지 않을 수 있으니 변환 전에 `.polypop` 프로젝트를 백업해 두세요.

파일은 [Releases 페이지](../../releases/latest)에서 받을 수 있습니다. `SHA256SUMS.txt`에 각 파일의 SHA-256 체크섬이 들어 있습니다.

## 3. 기능

- 바이너리 FBX(버전 7400)를 직접 작성합니다. 변환에 Blender, FBX SDK 등 다른 도구가 필요하지 않습니다.
- `.polypop` 형식 1 / 스키마 1(Zstandard 또는 비압축)을 읽고 SHA-256 체크섬 두 개를 모두 검사합니다. 다른 버전은 명확한 메시지와 함께 거부합니다.
- 메시 정점, 삼각형, 저장된 노멀, 코너별 UV, 오브젝트 이름, 위치, 회전, 크기, 피벗, 그룹과 계층, 오브젝트 색상, 면별 색상, 머티리얼, RGBA 텍스처를 내보냅니다.
- 텍스처는 원본 해상도의 PNG로 쓰며, 직선 알파를 사용하고 FBX에서 상대 경로로 참조합니다.
- 궤도 회전, 이동, 확대/축소, 자동 프레이밍, 와이어프레임, 카메라 초기화를 지원하는 실시간 3D 미리보기. 모델 정보는 파일에서 읽습니다.
- 9단계 진행 표시, 취소, 경과 시간, 오류 메시지를 갖춘 백그라운드 변환. 쓰기 후 결과를 검증하며, 실패하거나 취소된 변환은 결과물을 남기지 않습니다.
- 이전 내보내기를 바꾸기 전에 확인합니다. 원본 프로젝트는 수정하지 않습니다.
- 여섯 가지 언어: 한국어, 简体中文, 日本語, English, Español, Français.

## 4. 시스템 요구 사항

- **Windows:** Windows 10 또는 Windows 11, 64비트
- **macOS:** macOS 15에서 테스트했습니다 (arm64 파일은 Apple 실리콘, x64 파일은 Intel). 이전 버전은 테스트하지 않았습니다.
- **Linux:** 데스크톱 환경이 있는 64비트 배포판. AppImage 실행에는 FUSE 2가 필요합니다 (아래 참고).
- 프로그램 설치에 약 400 MB의 여유 공간
- 변환에는 인터넷 연결이나 다른 소프트웨어가 필요하지 않습니다.
- Blender는 필요하지 않습니다. 결과물을 열 때만 Blender(또는 FBX를 가져오는 다른 프로그램)를 사용하세요.

## 5. 설치

### Windows

1. `PolyPop-Converter-v0.0.2-Windows-x64.zip`을 받고, 원하면 `SHA256SUMS.txt`와 SHA-256을 비교하세요(`Get-FileHash .\file.zip`).
2. ZIP을 원하는 폴더에 풉니다.
3. `PolyPop Converter.exe`를 실행합니다. 설치 프로그램은 없습니다.
4. 프로그램에 코드 서명이 없어서 Windows SmartScreen이 "Windows의 PC 보호" 경고를 띄울 수 있습니다. "추가 정보"를 누른 뒤 "실행"을 선택하세요.

### macOS

1. 사용하는 Mac에 맞는 `.dmg` 파일을 여세요(Apple 실리콘은 arm64, Intel은 x64). 칩 종류는 Apple 메뉴 > 이 Mac 정보에서 확인할 수 있습니다.
2. **PolyPop Converter**를 응용 프로그램 폴더로 드래그합니다.
3. Apple의 공증을 받지 않았습니다. 처음 실행할 때는 앱을 Control-클릭하고 **열기**를 두 번 누르세요. macOS가 여전히 앱이 손상되었다고 하면 터미널에서 아래 명령을 실행한 뒤 다시 시도하세요.
   `xattr -dr com.apple.quarantine "/Applications/PolyPop Converter.app"`

### Linux

1. 컴퓨터에 맞는 `.AppImage`를 받으세요(대부분의 PC는 x64, ARM 컴퓨터는 arm64).
2. 실행 권한을 주고 실행합니다.
   `chmod +x PolyPop-Converter-v0.0.2-Linux-x64.AppImage` 후 `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage`
3. FUSE가 없다는 메시지가 나오면 FUSE 2를 설치하세요(Ubuntu 22.04는 `sudo apt install libfuse2`, Ubuntu 24.04는 `sudo apt install libfuse2t64`). 또는 FUSE 없이 실행할 수 있습니다: `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage --appimage-extract-and-run`

## 6. 빠른 시작

1. 프로그램을 실행합니다.
2. `.polypop` 파일을 창에 드래그하거나 파일 찾아보기를 선택합니다.
3. 미리보기와 모델 정보를 확인합니다.
4. 출력 폴더와 파일 이름을 고르고 필요하면 설정을 조정합니다.
5. FBX로 변환을 누릅니다. 완료되면 출력 폴더 열기를 선택합니다.
6. Blender에서 파일 > 가져오기 > FBX를 선택하고 `ProjectName/ProjectName.fbx`를 고릅니다. `Textures` 폴더는 FBX 옆에 그대로 두세요.

## 7. 내보내기 설정

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| 출력 형식 | FBX | 고정. 바이너리 FBX 7400. |
| 출력 폴더 | 문서\PolyPop Converter | 그 안에 파일 이름과 같은 폴더가 만들어집니다. |
| 파일 이름 | 프로젝트 이름 | `.fbx`와 그 폴더의 이름. 파일 이름에 쓸 수 없는 문자는 바뀝니다. |
| 배율 | 1 | 위치에 곱해집니다. 1이면 1 스터드 = FBX 1 단위. |
| 위 축 / 앞 축 | Y / -Z | Roblox 규칙으로 고정. 비활성으로 표시. |
| 계층 유지 | 켜짐 | 그룹은 부모 노드가 됩니다. |
| 피벗 유지 | 켜짐 | 각 오브젝트 피벗을 FBX 회전 피벗으로 저장합니다. 형상은 움직이지 않습니다. |
| 노멀 내보내기 | 켜짐 | 저장된 코너 노멀을 씁니다. |
| UV 내보내기 | 켜짐 | 코너별 UV 좌표를 씁니다(FBX용으로 V를 한 번 뒤집음). |
| 머티리얼 내보내기 | 켜짐 | 오브젝트마다 색상과 투명도를 가진 머티리얼 하나와 면별 정점 색상. |
| 텍스처 내보내기 | 켜짐 | PNG 파일을 `Textures/`에 쓰고 머티리얼에 연결합니다. |
| 삼각형화 | 켜짐 | 항상 켜짐. 비활성으로 표시. |
| 텍스처 포함(Embed) | 꺼짐 | 이 버전에서는 사용할 수 없습니다. 비활성으로 표시. |
| 텍스처 형식 / 해상도 | PNG / 원본 | 고정. |

출력 구조: `ProjectName/ProjectName.fbx`, `ProjectName/Textures/Material_001.png` ..., `ProjectName/conversion_report.json`.

## 8. 지원 언어

한국어, 중국어 간체, 일본어, 영어, 스페인어, 프랑스어를 지원합니다. 시스템 언어를 지원하면 그 언어를 쓰고, 아니면 영어를 씁니다. 설정에서 바꿀 수 있으며 즉시 적용되고 컴퓨터에 저장됩니다.

## 9. 알려진 제한 사항

- `.polypop` 형식 1 / 스키마 1만 지원합니다. 다른 버전은 거부됩니다.
- 축(Y 위, -Z 앞), PNG 텍스처, 원본 해상도는 고정입니다. 삼각형화는 항상 켜져 있습니다. Embed 텍스처는 사용할 수 없습니다.
- 지우기 기준 텍스처(erase-baseline)는 프로젝트에 남으며 이미지로 내보내지 않습니다.
- Blender는 FBX 정점 색상을 가져올 때 sRGB에서 선형으로 바꾸므로 더 어둡게 보일 수 있습니다. FBX에는 원래 값이 저장되어 있습니다.
- 프로그램에 코드 서명과 공증이 없습니다(설치 항목 참고).
- 3D 미리보기는 오브젝트 색상과 텍스처를 보여주며, 면별 색상은 보여주지 않습니다.
- 이 릴리스의 설정 "정보" 문구에는 아직 버전 0.0.1이 표시됩니다. 프로그램 자체는 0.0.2입니다.

## 10. 문제 해결

- **"지원하지 않는 파일 형식 버전"**: 다른 PolyPop! 형식 버전으로 만든 파일입니다. 버전 1만 지원합니다.
- **"파일이 손상되었습니다" 또는 체크섬 오류**: 파일이 바뀌었거나 잘렸습니다. PolyPop!에서 프로젝트를 다시 내보내세요.
- **Blender에서 텍스처가 없음**: `Textures` 폴더를 FBX 옆에 두고 PNG 파일 이름을 바꾸지 마세요.
- **3D 미리보기가 비어 있거나 검정**: 그래픽 드라이버를 업데이트하세요. 미리보기는 WebGL이 필요합니다.
- **Windows SmartScreen 경고**: 프로그램에 서명이 없습니다. 설치 항목을 참고하세요.
- **macOS에서 앱이 손상되었다고 함**: 설치 항목의 macOS 단계를 따르세요.
- **Linux AppImage가 실행되지 않음**: FUSE 2를 설치하거나 `--appimage-extract-and-run`을 사용하세요. 설치 항목을 참고하세요.

## 11. 버그 신고

[이슈](../../issues)를 열어 주세요. 프로그램 버전, 운영체제, 한 일, 표시된 메시지, 가능하면 `conversion_report.json`을 함께 알려 주세요. 비공개 프로젝트는 공유해도 괜찮을 때만 첨부하세요.

## 12. 라이선스 및 제3자 고지

Copyright (c) PolyPop!. All rights reserved. 변환기 소스 코드는 공개되지 않습니다. 제3자 구성 요소는 `THIRD_PARTY_NOTICES.txt`에 나열되어 있습니다.
