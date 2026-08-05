# Nuclear Option 한국어 패치 (Localization Patch)

Nuclear Option 게임의 한국어 번역 모드입니다. BepInEx 플러그인으로 동작하며, UI·백과사전·힌트·툴팁 등 **3,465개 항목**을 번역합니다.

> **게임 버전 0.34 대응 완료** — 0.34에서 추가·변경된 문자열 623개를 반영했습니다.

## 요구사항

- [Nuclear Option](https://store.steampowered.com/app/2230590/Nuclear_Option/) (Steam, Early Access 0.34)
- [BepInEx 5.x](https://github.com/BepInEx/BepInEx/releases)

## 설치 방법

1. **BepInEx 5.x**를 게임 폴더에 설치합니다.
   ```
   예: C:\Program Files (x86)\Steam\steamapps\common\Nuclear Option\
   ```

2. 게임을 **한 번 실행**한 뒤 종료합니다. (BepInEx 폴더 구조가 생성됩니다)

3. [릴리스](https://github.com/9138noms/NuclearOption-KoreanPatch/releases/latest)에서 `LocalizationPatch_ko.zip`을 받아 압축을 풀고, 안에 있는 `BepInEx` 폴더를 게임 폴더에 그대로 덮어씁니다.

   리포지토리에서 직접 받는 경우에는 모든 파일을 아래 경로에 복사하세요:
   ```
   [게임 폴더]\BepInEx\plugins\LocalizationPatch\
   ```
   > LocalizationPatch 폴더가 없으면 직접 만들어주세요.

4. 게임을 실행하면 **자동으로 한국어가 적용**됩니다.

## 포함된 파일

| 파일 | 설명 |
|------|------|
| `LocalizationPatch.dll` | 패치 플러그인 (v3.5.0) |
| `LocalizationPatchDropdown.dll` | 인게임 언어 선택 드롭다운 (선택) |
| `ko.json` | 한국어 번역 데이터 (3,465개 항목) |
| `Pretendard-Regular.otf` | 한글 표시용 폰트 |

## 인게임 단축키

| 키 | 기능 |
|----|------|
| `F10` | 디버그 오버레이 표시/숨기기 |
| `Ctrl+F10` | 번역 데이터 다시 불러오기 (핫 리로드) |
| `Ctrl+F11` | 게임 문자열 추출 (번역 작업용) |

## 번역 방침

- **제식번호는 영어 유지, 코드네임은 음차합니다.** `A-19 Brawler` → `A-19 브롤러`, `VT-7 Vagrant` → `VT-7 베이그런트`
- 세력 약칭 `PALA`·`BDF`는 그대로 두고, 세력·지명은 음차합니다. `Boscali` → `보스칼리`
- 실제 하드웨어 제품명(`TrackIR`, `Thrustmaster …`)과 워크샵 콘텐츠는 번역하지 않습니다.

## 설정

`BepInEx\config\com.noms.localizationpatch.cfg`

| 항목 | 기본값 | 설명 |
|---|---|---|
| `Language` | `auto` | 언어 코드 직접 지정 가능 (`ko` 등) |
| `ScanInterval` | `0.3` | 화면 텍스트 스캔 주기(초). 성능이 부담되면 올리세요 |

## 다른 언어

이 패치의 다른 언어판은 [번역 툴킷](https://github.com/9138noms/NuclearOption-TranslationToolkit)에서 확인할 수 있습니다.

## 폰트 라이선스

Pretendard (v1.3.9) — [SIL Open Font License 1.1](https://github.com/orioncactus/pretendard)

## Source code

This mod ships `LocalizationPatch.dll`, a BepInEx plugin. Its full source is published
at **https://github.com/9138noms/NuclearOption-LocalizationPatch** — no obfuscation, no network access, no code outside the game folder.

The same plugin binary is shared by every language patch; only the `.json` and the font
differ between them.
