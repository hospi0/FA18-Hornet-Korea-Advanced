# FA18 Hornet Korea Advanced

**[한국어](#한국어) | [English](#english)**

# 한국어

**FA18 Hornet Korea Advanced**는 F/A-18 코리아(1997)와 F/A-18 호넷 3.0을 **게임 하나로 합치고**, 요즘 컴퓨터에 맞게 고친 뒤 한글화한 설치 프로그램입니다. dgVoodoo 같은 외부 프로그램은 필요 없습니다.

게임 자체는 들어 있지 않습니다. **두 게임의 CD 이미지를 직접 가지고 계셔야 합니다.**

## 필요한 것
- F/A-18 코리아 CD 이미지, F/A-18 호넷 3.0 CD 이미지 (iso, img, bin, cue, ccd)
- 윈도우 10 또는 11
- 디스크 남은 공간 1GB (훈련 동영상을 빼면 550MB)

## 설치
1. `FA18_Hornet_Korea_Advanced_v1.02.zip`을 풀고 `FA18_Hornet_Korea_Advanced_Setup_v1.02.exe`를 실행해 언어를 고릅니다.
2. 두 CD 이미지와 설치할 폴더를 고릅니다. 이미지는 창에 끌어다 놓아도 되고, 맞는 파일이면 ✔ 표시가 나옵니다.
3. 훈련 동영상, 조이스틱 지원, 바탕 화면 바로 가기를 넣을지 고르고 설치합니다.
4. 바로 가기나 설치 폴더의 `F18korea.exe`로 실행합니다.

서명이 없는 파일이라 «Windows의 PC 보호» 창이 나올 수 있습니다. «추가 정보» → «실행»을 누르시면 됩니다.

**CD는 어떻게 되나요?** 이 게임은 코리아 CD가 있어야 실행됩니다. 설치할 때 고른 이미지를 게임 폴더에 `KOREA.iso`로 넣어 두고, 게임을 켜면 CD 드라이브로 자동 연결했다가 끄면 뺍니다. `KOREA.iso`는 지우지 마십시오. 이미지가 아니라 실제 CD로 설치하셨다면 게임할 때도 CD를 넣어 두셔야 합니다.

## 달라진 점

### 두 게임을 하나로
- 전역 메뉴에서 **한국**과 **쿠웨이트(호넷 3.0)** 를 골라 두 게임의 임무 56개를 모두 할 수 있습니다.
- 조종사, 계급, 점수, 훈장, 설정을 두 전역이 함께 씁니다.
- 쿠웨이트 전역은 사막 땅으로 나옵니다.

### 화면
- 와이드 화면(16:9, 21:9)과 모니터 해상도를 지원합니다. 3Dfx를 켜도 꺼도 됩니다.
- 초당 화면 수를 30부터 240까지, 또는 모니터에 맞춰 고를 수 있습니다. 비행 계산은 원래 방식 그대로입니다.
- 와이드에서 비는 2D 조종석 양옆을 조종석 그림으로 채웠습니다.
- 창 모드를 넣었고, 비행 중에도 다른 창으로 나갈 수 있습니다.

### 조종석
![계기와 HUD가 작동하는 3D 조종석](images/cockpit-3d.png)

- 계기와 HUD의 글자와 선을 화면 해상도에 맞춰 선명하게 그립니다.
- 3D 조종석에서 계기판이 실제로 작동하고, HUD가 2D 조종석과 같은 기준으로 나옵니다.
- 3D 조종석에서 시점을 앞뒤로 옮길 수 있고, TrackIR 머리 추적을 지원합니다.

### 한글화
![한글 메뉴와 자막이 나오는 훈련 동영상](images/training-video.png)

- 조종석에 들어가기 전의 메뉴, 설정, 임무 이름, 브리핑, 결과 글을 한글화했습니다.
- 훈련 동영상 63편에 한글 자막을 넣었습니다.
- 설치할 때 English를 고르면 영문으로 나옵니다.

### 조이스틱 (고르신 경우)
- 스틱과 스로틀처럼 장치가 여러 개여도 하나로 합쳐서 씁니다.
- 스로틀의 아이들과 애프터버너 자리를 레버의 걸림턱에 맞출 수 있습니다.
- 러더 페달을 쓸 수 있습니다. 레이싱 페달도 왼쪽과 오른쪽 페달을 러더로 바꿔 씁니다.
- `FA18ButtonMap.exe`에서 장치를 고르고 버튼마다 글쇠를 정할 수 있습니다.

## 사용법

| 조작 | 하는 일 |
|---|---|
| `Alt` + `Enter` | 창 모드와 전체 화면 바꾸기 |
| `Alt` + `Tab` | 다른 창으로 나가기 |
| `9` / `0` | 3D 조종석에서 시점을 앞으로 / 뒤로 |

- **해상도와 초당 화면 수:** 게임 설정 화면의 VIDEO MODE 자리에서 고릅니다.
- **한국과 쿠웨이트 고르기:** 메뉴의 전역에서 고릅니다.
- **TrackIR:** TrackIR 프로그램을 켜 두면 3D 조종석에서 바로 작동합니다. 끄려면 `fa18tour.ini`의 `[fa18tour]` 아래에 `TrackIR=0`을 적으십시오.
- **조이스틱:** `FA18ButtonMap.exe`에서 장치와 버튼을 정한 뒤 게임을 실행합니다.

## 알아 두실 점
- 오프닝 동영상, 음성, 제작진 명단, 계기판 표시, 비행 중에 나오는 글은 영어 그대로입니다.
- 그림으로 된 훈련 강의 21편은 자막만 한글이고 그림 속 이름표는 영어입니다.
- 네트워크 게임은 확인하지 못했습니다.

## 지우기
게임을 끄고 설치 폴더와 바로 가기를 지우시면 됩니다. 레지스트리에는 아무것도 남기지 않습니다. 조종사 기록은 `Korea.cfg`, 다시 보기는 `Replays` 폴더에 있습니다.

## 글꼴
한글 그림에 나눔고딕, 나눔명조, 나눔손글씨 펜(네이버), 검은고딕, 개구, Neo둥근모를 썼습니다. 모두 SIL 오픈 폰트 라이선스(OFL) 글꼴입니다.

---

# English

**FA18 Hornet Korea Advanced** is a setup program that **combines F/A-18 Korea (1997) and F/A-18 Hornet 3.0 into one game**, updates it for modern PCs and adds an optional Korean translation. No external wrapper such as dgVoodoo is needed.

The games themselves are not included. **You need your own CD images of both games.**

## What you need
- CD images of F/A-18 Korea and F/A-18 Hornet 3.0 (iso, img, bin, cue or ccd)
- Windows 10 or 11
- 1 GB of free disk space (550 MB without the training movies)

## Installing
1. Unzip `FA18_Hornet_Korea_Advanced_v1.02.zip`, run `FA18_Hornet_Korea_Advanced_Setup_v1.02.exe` and choose your language. Choose English to play in English.
2. Choose the two CD images and a folder to install to. You can also drag the images onto the window. A ✔ appears when a file is the right one.
3. Choose whether to add the training movies, joystick support and a desktop shortcut, then install.
4. Start the game from the shortcut, or run `F18korea.exe` in the game folder.

The files are not signed, so Windows may show "Windows protected your PC". Click "More info", then "Run anyway".

**What about the CD?** The game needs the Korea CD to run. Setup puts the image you chose in the game folder as `KOREA.iso`. It is connected as a CD drive when the game starts and removed when the game closes. Do not delete `KOREA.iso`. If you installed from a real CD instead of an image, keep the CD in the drive when you play.

## What is new

### Two games in one
- Choose **Korea** or **Kuwait (Hornet 3.0)** from the theater menu and fly all 56 missions from both games.
- Both theaters share your pilots, ranks, scores, medals and settings.
- The Kuwait theater has desert terrain.

### Display
- Widescreen (16:9 and 21:9) and your monitor's resolution, with 3Dfx on or off.
- Frame rates from 30 to 240, or matched to your monitor. The flight model still runs exactly as it did originally.
- In widescreen, cockpit artwork fills the empty space on both sides of the 2D cockpit.
- Window mode, and you can switch to other windows during a flight.

### Cockpit
![3D cockpit with working instruments and HUD](images/cockpit-3d.png)

- Text and lines on the instruments and HUD are drawn sharply at your screen resolution.
- The instrument panel works in the 3D cockpit, and the HUD lines up the same way as in the 2D cockpit.
- You can move the view forward and back in the 3D cockpit, and TrackIR head tracking is supported.

### Korean translation (optional)
![Training movie with Korean menus and subtitles](images/training-video.png)

- Menus, settings, mission names, briefings and debriefings are translated, up to the point where you enter the cockpit.
- All 63 training movies have Korean subtitles.

### Joysticks (optional)
- Several devices, such as a separate stick and throttle, work together as one.
- You can match idle and afterburner to the detents on your throttle.
- Rudder pedals are supported. Racing pedals work too, with the left and right pedals acting as the rudder.
- `FA18ButtonMap.exe` lets you choose your devices and assign a key to each button.

## How to use it

| Control | What it does |
|---|---|
| `Alt` + `Enter` | Switch between window and full screen |
| `Alt` + `Tab` | Switch to another window |
| `9` / `0` | Move the view forward / back in the 3D cockpit |

- **Resolution and frame rate:** set them under VIDEO MODE on the game's settings screen.
- **Korea or Kuwait:** choose from the theater menu.
- **TrackIR:** it works in the 3D cockpit whenever the TrackIR software is running. To turn it off, add `TrackIR=0` under `[fa18tour]` in `fa18tour.ini`.
- **Joysticks:** set up your devices and buttons in `FA18ButtonMap.exe` before you start the game.

## Good to know
- Network play has not been checked.
- With the Korean translation, the intro movie, voices, credits, instrument labels and in-flight messages stay in English. So do the labels inside the pictures of 21 slide-style training lessons.

## Uninstalling
Close the game, then delete the game folder and the shortcut. Nothing is left in the registry. Your pilot records are in `Korea.cfg` and your replays are in the `Replays` folder.

## Fonts
The Korean graphics use Nanum Gothic, Nanum Myeongjo and Nanum Pen Script (NAVER), Black Han Sans, Gaegu and NeoDunggeunmo. All are licensed under the SIL Open Font License (OFL).
