# Were you rushing or were you dragging?

기타 연습용 윈도우 메트로놈입니다. 곡을 열면 박자를 찾아, 그 곡에 맞춰 클릭을 울립니다.

[English](#english)

### [내려받기 (최신 버전)](https://github.com/yjw3165/RushingOrDragging/releases/latest)

무료이고 설치가 필요 없습니다. Windows 11 64비트에서 확인했습니다.

<img src="images/screen-ko.png" width="360" alt="곡을 연 화면. 위에 BPM과 배속, 가운데에 박자 설정과 곡의 파형, 아래에 녹음 버튼이 있다">

## 기능

- **메트로놈**: 20 ~ 300 BPM, 1~12박, 4분·8분·셋잇단·16분 분할, 프리카운트
- **곡에 맞추기**: 음원 파일이나 유튜브 주소를 열면 박자를 자동으로 찾음
- **배속**: 0.25~2.00배를 0.01 단위로, 음높이는 그대로
- **구간 반복**: 파형을 끌어서 그 부분만 반복
- **곡 저장**: 연 곡을 저장해 두고 목록에서 바로 열기
- **녹음**: 메트로놈, 틀어 둔 곡, 악기를 따로 녹음하고 따로 듣기
- **언어**: 한국어, English, 日本語

박자를 늘 맞게 찾지는 못합니다. 템포나 박자가 자주 바뀌는 곡, 드럼이 없는 곡은 틀리기 쉽습니다. 두 배나 절반으로 잡혔으면 `÷2`와 `×2`로, 첫 박이 어긋났으면 `첫 박`으로 고칩니다.

## 사용법

1. 위 링크에서 `RushingOrDragging-(버전)-win-x64.zip`을 받아 압축을 모두 풉니다.
2. `Were you rushing or were you dragging.exe`를 켭니다. 같은 폴더의 다른 파일도 필요하니 exe만 따로 옮기지 마세요.
3. 사용법과 단축키는 앱에서 F1을 누르면 나옵니다.

**윈도우가 경고를 보여 주면**: 코드 서명을 하지 않은 앱이라 처음 켤 때 경고가 나올 수 있습니다. 이 페이지에서 받은 파일이 맞는지 확인한 뒤 `추가 정보` → `실행`을 누르세요. zip의 SHA-256은 릴리즈 설명에 있습니다.

**유튜브 등의 주소로 곡을 열려면**: yt-dlp를 따로 설치해야 합니다. 음원 파일만 쓴다면 필요 없습니다.

```powershell
winget install yt-dlp.yt-dlp
```

## 저장되는 곳

| 저장되는 것 | 위치 |
|---|---|
| 저장한 곡 (`.rushdrag`) | `음악\Metronome\Library` |
| 녹음 | `음악\Metronome\녹음 날짜 시각` |
| 설정 | `%LOCALAPPDATA%\Metronome\settings.ini` |

`.rushdrag` 파일은 저장한 PC의 같은 윈도우 계정에서만 열립니다. 원본 음원은 따로 보관하세요.

## 사용 조건

- © 2026 sheep. 무료로 쓸 수 있고, 레슨·합주·공연에 써도 됩니다. 판매, 재배포, 고쳐서 배포하는 것은 안 됩니다. 소개할 때는 이 페이지의 링크를 알려 주세요. 전체 조건은 [License.txt](License.txt)에 있습니다.
- 인터넷에서 음원을 받을 때는 그 서비스의 약관을 확인하세요. 받은 음원이나 그 음원이 섞인 녹음을 인터넷에 올리면 저작권 문제가 될 수 있습니다. 자세한 내용은 [Notice.txt](Notice.txt)에 있습니다.
- 코드는 Claude(AI)가 작성했습니다. 소스 코드는 공개하지 않습니다.
- 함께 들어 있는 것: [ONNX Runtime](https://github.com/microsoft/onnxruntime), [Beat This!](https://github.com/CPJKU/beat_this), [beat_this_cpp](https://github.com/mosynthkey/beat_this_cpp) (모두 MIT), Microsoft Visual C++ 런타임. 라이선스 전문은 zip의 `licenses` 폴더에 있습니다.

오류나 의견은 [Issues](https://github.com/yjw3165/RushingOrDragging/issues)에 남겨 주세요.

---

<a id="english"></a>

## English

A Windows metronome for guitar practice. Open a song and the app finds its beat, then clicks along with it.

### [Download (latest version)](https://github.com/yjw3165/RushingOrDragging/releases/latest)

Free, no installation needed. Tested on 64-bit Windows 11.

<img src="images/screen-en.png" width="360" alt="The app with a song open: BPM and speed at the top, beat settings and the song's waveform in the middle, recording buttons at the bottom">

### Features

- **Metronome**: 20–300 BPM, 1–12 beats, quarter, eighth, triplet and sixteenth divisions, count-in
- **Plays along with songs**: open an audio file or a YouTube address and the app finds the beat
- **Speed**: 0.25x to 2.00x in steps of 0.01, without changing the pitch
- **Looping**: drag on the waveform to repeat that part
- **Saved songs**: save a song you opened and reopen it from a list
- **Recording**: records the click, the song and your instrument separately, so you can listen to each on its own
- **Languages**: 한국어, English, 日本語

The app does not always find the right beat. Songs that often change tempo or meter, and songs without drums, are the most likely to go wrong. Use `÷2` and `×2` if the tempo comes out doubled or halved, and `First beat` if the bar starts in the wrong place.

### How to use

1. Download `RushingOrDragging-(version)-win-x64.zip` from the link above and extract everything.
2. Run `Were you rushing or were you dragging.exe`. It needs the other files in the folder, so keep them together.
3. Press F1 in the app for help and shortcuts.

**If Windows shows a warning**: the app is not code-signed, so you may see one the first time you run it. Check that you downloaded the file from this page, then choose `More info` → `Run anyway`. The SHA-256 of the zip is in the release notes.

**To open songs from YouTube or other web addresses**: install yt-dlp separately. You don't need it for audio files.

```powershell
winget install yt-dlp.yt-dlp
```

### Terms

- © 2026 sheep. Free to use, including for lessons, rehearsals and performances. You may not sell, repost or modify and redistribute the app. To recommend it, please share a link to this page. Full terms are in [License.txt](License.txt).
- When you download music, check the terms of the service it comes from. Posting downloaded music, or recordings that contain it, may infringe copyright. See [Notice.txt](Notice.txt).
- The code was written by Claude (AI). The source code is not public.
- Includes [ONNX Runtime](https://github.com/microsoft/onnxruntime), [Beat This!](https://github.com/CPJKU/beat_this) and [beat_this_cpp](https://github.com/mosynthkey/beat_this_cpp) (all MIT), and the Microsoft Visual C++ runtime. License texts are in the `licenses` folder of the zip.

Please report problems and ideas in [Issues](https://github.com/yjw3165/RushingOrDragging/issues).
