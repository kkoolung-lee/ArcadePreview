# Arcade Preview

## ⬇ 다운로드

### [Windows용 받기 — ArcadePreview-0.74.exe](https://github.com/kkoolung-lee/ArcadePreview/releases/download/v0.74/ArcadePreview-0.74.exe)

### [Android용 받기 — ArcadePreview-0.74.apk](https://github.com/kkoolung-lee/ArcadePreview/releases/download/v0.74/ArcadePreview-0.74.apk)

위 링크를 누르면 바로 다운로드됩니다. 설치는 필요 없습니다.
Windows판은 받은 exe를 더블클릭하면 바로 실행되고, Android판은 받은 APK를 설치하면 됩니다.
두 파일 모두 [같은 다운로드 페이지](https://github.com/kkoolung-lee/ArcadePreview/releases/tag/v0.74)에 있습니다.

---

80~90년대 오락실 감성을 살린 아케이드 프리뷰입니다.
게임을 고르는 동안 그 게임에 맞는 캐비넷과 박스아트, 마퀴, 미리보기 영상이 함께 바뀌어,
실행하기 전부터 오락실 기통 앞에 서 있는 느낌으로 게임을 둘러볼 수 있습니다.

**롬 파일은 포함되어 있지 않습니다.** 본인이 보유한 롬과 미디어(스크린샷·영상·마퀴·박스아트)를 연결해서 쓰는 도구입니다.

### Windows판

![Arcade Preview Windows판](docs/screenshots/arcade-preview-windows.png)

### Android판 (듀얼스크린)

<img src="docs/screenshots/arcade-preview-android-dual.png" alt="Arcade Preview Android판 듀얼스크린" width="420">

## 특징

아래 특징은 Windows판과 Android판에 공통으로 들어 있습니다.
플랫폼에만 있는 기능은 뒤의 **Windows판과 Android판의 차이**에 따로 적었습니다.

### 오락실 감성

- 게임마다 어울리는 캐비넷이 자동으로 바뀝니다. 건슈팅·바이크·레이싱·마작 캐비넷이 먼저 적용되고,
  그다음 CPS·네오지오·세가 아스트로시티·타이토 이글렛 같은 제작사 전용 캐비넷,
  문방구·크라운·나무기통 등이 이어집니다. 세로 게임은 세로 캐비넷으로 표시됩니다.
- 캐비넷 안 미리보기 영상에는 CRT 곡면 왜곡, 스캔라인, RGB 색분리, 글리치 효과를 적용할 수 있습니다.
- 뒤에는 오락실 풍경 사진이 은은하게 흐르고, 여러 게임 소리가 섞인 오락실 소음이 깔립니다.
  오락실 소음은 미리보기 영상 소리와 따로 음량을 조절할 수 있습니다.
- 게임을 실행할 때 동전 삽입 연출을 재생할 수 있습니다.
- 100원 동전 커서, 긴 제목 슬라이딩처럼 작은 연출도 들어 있습니다.

### 내 화면에 맞게 조절

- 화면은 캐비넷·박스아트·게임 목록의 3칸으로 나뉘어 있고, 칸과 칸 사이의 경계를 끌어
  각 공간의 비율을 원하는 대로 바꿀 수 있습니다. 캐비넷을 크게 보고 싶을 때와
  목록을 넓게 쓰고 싶을 때를 자유롭게 오갈 수 있습니다.
- 이렇게 맞춘 화면 비율은 저장되어 다음 실행 때도 그대로 유지됩니다.

### 한글 제목과 미디어 연결

- `gamelist.xml`이 있으면 XML에 적힌 한글 제목과 미디어를 그대로 씁니다.
- XML이 없어도 롬 폴더만으로 쓸 수 있습니다. 내장된 FBNeo+MAME DAT로 제목을 표시하고
  (한글판/영문판 선택 가능), 미디어는 롬 파일명과 같은 이름으로 자동 매칭합니다.
- XML에 없는 롬도 목록에 함께 표시할 수 있고, BIOS는 숨길 수 있습니다.
- 폴더를 고르면 그 폴더 안 게임들의 영상이 랜덤으로 재생되어, 폴더 분위기를 먼저 둘러볼 수 있습니다.
- 즐겨찾기와 검색으로 자주 하는 게임을 빠르게 찾을 수 있습니다.

## Windows판과 Android판의 차이

|  | Windows판 | Android판 |
| --- | --- | --- |
| 실행 파일 | `ArcadePreview-0.74.exe` 하나만 받아 더블클릭 | `ArcadePreview-0.74.apk`를 설치 |
| 게임 실행 | 옵션에서 RetroArch(FBNeo 코어)나 MAME 실행 파일을 지정. 기본 실행기를 **자동 (FBNeo 우선 · 없으면 MAME)** 으로 두면 게임마다 알맞은 쪽으로 실행 | 설치된 RetroArch(FBNeo 코어) 또는 MAME4droid를 자동으로 찾아 실행 |
| 화면 조절 | 3칸 경계를 끌어 비율 조절 | 3칸 비율 조절에 더해, 칸 안에서도 두 손가락으로 캐비넷과 박스아트 크기를 조절하고 목록 글자와 선택 칸 크기도 바꿀 수 있음 |
| 조작 | 마우스·키보드. 즐겨찾기는 F 키 또는 우클릭 | 터치, 방향키·A/B/X/Y·Start/Select |
| 듀얼스크린 | 해당 없음 | RG DS처럼 화면이 두 개인 기기 지원 (아래 참고) |

### Android판 듀얼스크린 지원

- 한쪽 화면에 캐비넷과 박스아트를, 다른 쪽 화면에 게임 목록을 나눠 띄울 수 있고 배치 방식을 고를 수 있습니다.
- 게임을 실행할 화면을 A/B 중 어디로 보낼지 선택할 수 있습니다.
- 게임이 끝난 뒤에는 양쪽 화면 모두 툴이 그대로 남아 있어, 실행했던 게임 위치에서 바로 이어서 고를 수 있습니다.
- 게임 중 다른 화면을 실수로 터치해도 조작이 넘어가지 않도록 터치 잠금을 켜고 끌 수 있습니다.

## 다운로드와 실행

**설치는 필요 없습니다. 파일 하나만 받아서 바로 실행하면 됩니다.**
Python 같은 다른 프로그램을 따로 설치할 필요도 없습니다.

맨 위 **다운로드** 링크를 누르면 바로 받아집니다.
Windows판과 Android판 모두 [같은 다운로드 페이지](https://github.com/kkoolung-lee/ArcadePreview/releases/tag/v0.74)에 있습니다.

- **Windows**: [ArcadePreview-0.74.exe 받기](https://github.com/kkoolung-lee/ArcadePreview/releases/download/v0.74/ArcadePreview-0.74.exe) — 받아서 더블클릭하면 바로 실행됩니다.
- **Android**: [ArcadePreview-0.74.apk 받기](https://github.com/kkoolung-lee/ArcadePreview/releases/download/v0.74/ArcadePreview-0.74.apk) — 받아서 설치하면 됩니다.

## 사용법

### 처음 한 번만 하면 되는 준비

1. 본인이 보유한 롬 폴더를 준비합니다. 스크린샷·영상·마퀴·박스아트 같은 미디어가 있으면 함께 준비합니다.
   미디어 파일명은 롬 파일명과 같게 맞춰 두면 자동으로 연결됩니다.
2. 게임을 실행하려면 에뮬레이터가 따로 필요합니다. 이 도구에는 에뮬레이터가 포함되어 있지 않습니다.
   - Windows: RetroArch(FBNeo 코어) 또는 MAME
   - Android: RetroArch(FBNeo 코어) 또는 MAME4droid

### Windows판

1. `ArcadePreview-0.74.exe`를 실행합니다.
2. 상단 열기 메뉴에서 `gamelist.xml`을 열거나, **롬 폴더 열기 (XML 없이)** 로 롬 폴더를 고릅니다.
   폴더를 창에 끌어놓아도 됩니다.
3. 옵션에서 RetroArch나 MAME 실행 파일을 지정합니다.
   기본 실행기를 **자동 (FBNeo 우선 · 없으면 MAME)** 으로 두면
   FBNeo에 있는 게임은 FBNeo로, 없는 게임은 MAME으로 실행됩니다.
4. 목록에서 게임을 고르고 실행 버튼을 누릅니다.

롬 폴더·미디어 폴더 설정은 XML마다 따로 기억되므로, 다음에 같은 XML을 열면 다시 지정하지 않아도 됩니다.

### Android판

1. APK를 설치합니다. 설치할 때 출처를 알 수 없는 앱 허용이 필요할 수 있습니다.
2. 처음 실행하면 나오는 안내에서 **모든 파일 접근** 권한을 허용합니다.
   SD카드에 있는 롬과 미디어를 읽기 위해 필요합니다.
3. 롬 폴더를 고릅니다. 폴더 안에 `gamelist.xml`이 있으면 XML 제목과 미디어를 쓰고,
   없으면 내장 DAT 제목과 미디어 자동 매칭을 씁니다.
4. 목록에서 게임을 고르고 실행합니다. 설치된 RetroArch 또는 MAME4droid를 자동으로 찾아 실행합니다.

화면이 두 개인 기기에서는 옵션에서 배치 방식과 게임을 실행할 화면(A/B)을 고를 수 있습니다.

### 옵션을 바꿀 때

음량, 오락실 소음, 동전 삽입 연출, CRT 효과, BIOS 숨기기 같은 설정은 옵션에서 바꿀 수 있습니다.
바꾼 설정은 저장되어 다음 실행 때도 유지됩니다.

## 참고

- 이 도구는 롬·미디어를 제공하지 않으며, 에뮬레이터(RetroArch, MAME, MAME4droid)도 포함되어 있지 않습니다.
- 배경 사진과 캐비넷 이미지는 추억 재현을 위해 수집·제작한 자료입니다.

---

## 개발자용 (소스에서 직접 빌드하려는 분만)

일반 사용자는 이 부분을 읽지 않아도 됩니다. 위의 exe / APK만으로 바로 쓸 수 있습니다.

Windows판을 소스로 실행하려면 Python 3와 PySide6, Pillow가 필요합니다.

```bat
pip install -r pc\requirements.txt
python pc\main.py
```

단일 exe 빌드는 `pc\build_muse.bat`를 실행하세요(PyInstaller 필요).

Android판 빌드는 JDK 17 + Android SDK(platform android-34, build-tools 34)가 필요합니다.

```sh
cd android
ANDROID_HOME=~/android-sdk JAVA_HOME=~/android-sdk/jdk ./build_apk.sh
```

서명 키(`signing.keystore`)는 저장소에 포함되어 있지 않습니다. 처음 빌드하면 자동으로 생성되며,
배포본 APK와 서명이 달라 덮어 설치는 되지 않으니 기존 앱을 지우고 설치하세요.
