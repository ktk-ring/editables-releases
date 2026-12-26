# Editables

<table>
<tr>
<td width="50%"><img src="docs/screenshots/banner.png" alt="Editables"></td>
<td width="50%"><img src="docs/screenshots/home.png" alt="홈 화면"></td>
</tr>
</table>

스튜디오 make editable의 작업 도구입니다. 영상 · 이미지 변환, 파일 이름 일괄 변경, SVN 형상관리, 텍스처 맵 만들기, 3D 모델 확인을 한 앱에서 할 수 있습니다.

Windows · macOS(Apple Silicon)용이고, 무료로 쓸 수 있습니다.

소개 페이지: **[ktkring.com/editables](https://ktkring.com/editables)**

## 기능

### 홈

- 마지막으로 열었던 목록을 눌러 하던 작업을 바로 이어서 합니다.
- 진행 중인 작업과 최근 결과를 보고, 실패한 작업은 그 자리에서 다시 시도합니다.
- 팀 저장소의 내 변경 · 받을 것 · 내 잠금을 한눈에 봅니다. Writables에 로그인하면 내 업무와 기한도 보입니다.
- 파일이나 폴더를 놓으면 맞는 모듈에서 열립니다.

### 미디어

영상과 이미지를 확인하고 원하는 형식으로 바꿉니다.

미디어 화면은 파일 목록 하나로 미리보기 · 인코딩 · 비교를 오가며 씁니다.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/media-home.png" alt="미디어 홈"></td>
<td width="50%"><img src="docs/screenshots/media-preview.png" alt="미리보기"></td>
</tr>
<tr>
<td align="center">미디어 홈</td>
<td align="center">미리보기</td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/media-upload.png" alt="Writables에 올리기"></td>
<td width="50%"><img src="docs/screenshots/media-compare.png" alt="비교"></td>
</tr>
<tr>
<td align="center">Writables에 올리기</td>
<td align="center">비교</td>
</tr>
</table>

- 미리보기: 영상을 프레임 단위로 넘겨 보며 구간을 지정하고, 지금 화면을 PNG로 저장하거나 구간을 GIF · 영상으로 잘라 냅니다. 구간에 실제로 저장되는 프레임 번호와 장 수를 먼저 보여 주고, F를 누르면 크게 봅니다.
- Writables에 올리기: 영상 · 이미지 시퀀스를 리뷰용 MP4로 변환해 Writables 리뷰 블록에 새 버전으로 올립니다. 리뷰와 댓글의 프레임 번호가 렌더 파일 번호와 같고, 구간만 올릴 수도 있습니다. 올릴 페이지와 리뷰는 파일 이름의 샷 번호로 채웁니다.
- 인코딩: 여러 영상을 한 번에 MP4 · MOV · MKV · WebM · GIF로 변환합니다. 리뷰용 · 웹용 · 편집용 프리셋이 있고, 오디오 · 자막 트랙을 골라 넣거나 자막을 영상에 입힐 수 있습니다. NVIDIA 그래픽 카드와 Mac에서는 H.265 원본을 그래픽 카드로 읽어 더 빨리 변환합니다.
- 이미지 시퀀스: 영상을 PNG · JPG · TIFF · EXR 프레임으로 풀거나, 프레임 묶음을 영상으로 만듭니다.
- 렌더 점검: 렌더 폴더를 놓으면 하위 폴더의 시퀀스마다 빠진 프레임 · 빈 파일 · 열 수 없는 파일 · 해상도가 다른 프레임을 찾고, 한 번에 정밀 검사합니다. 문제 프레임 번호는 렌더러의 프레임 칸에 붙여 넣을 수 있는 형식으로 복사하고, 필요한 시퀀스만 리뷰 영상으로 만듭니다.
- 이미지 변환: 여러 이미지를 PNG · JPG · WebP · TIFF · AVIF · EXR 등으로 한 번에 바꾸고 크기 · 품질을 정합니다. 프레임 묶음은 움직이는 WebP 한 장으로도 만듭니다.
- 비교: 영상을 격자(최대 9칸)나 A/B 분할로 나란히 동시에 재생하고, 비교 화면을 영상 · 이미지로 저장합니다. 칸마다 파일 이름 · 타임코드(시간 · 프레임) · FPS를 표시합니다.
- 색 변환: 리니어 EXR · ACEScct 원본을 ACES 1.2 · 1.3 · 2.0 출력 변환으로 보고 변환합니다. 노출 조절과 범위 밖 색 표시가 있고, 같은 설정을 UE5 OpenColorIO용 OCIO 설정으로 내보냅니다. HDR(PQ · HLG) 영상은 SDR로 바꿔 보여 줍니다.
- 라이브러리: 변환 기록을 날짜별로 보고, 결과 폴더를 열거나 같은 설정으로 다시 변환합니다.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/media-encode.png" alt="인코딩"></td>
<td width="50%"><img src="docs/screenshots/media-image.png" alt="이미지 변환"></td>
</tr>
<tr>
<td align="center">인코딩</td>
<td align="center">이미지 변환</td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/media-check.png" alt="렌더 점검"></td>
<td width="50%"><img src="docs/screenshots/media-library.png" alt="라이브러리"></td>
</tr>
<tr>
<td align="center">렌더 점검</td>
<td align="center">라이브러리</td>
</tr>
</table>

### 리네이머

여러 파일의 이름을 규칙대로 한 번에 바꿉니다. 바뀔 이름을 미리 보고 적용하며, 적용한 뒤에도 전부 또는 일부만 되돌릴 수 있습니다.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/renamer.png" alt="규칙 · 미리보기"></td>
<td width="50%"><img src="docs/screenshots/renamer-history.png" alt="기록 · 되돌리기"></td>
</tr>
<tr>
<td align="center">규칙 · 미리보기</td>
<td align="center">기록 · 되돌리기</td>
</tr>
</table>

- 글자 찾아 바꾸기 · 앞뒤에 붙이기 · 번호 매기기(폴더마다 새로 매길 수도 있음) · 대소문자 · 확장자 · 공백과 특수문자 정리
- UE5 네이밍: 파일 종류에 맞춰 `T_` · `SM_` · `A_` 접두사와 `_D` · `_N` · `_ORM` 같은 텍스처 접미사를 붙입니다.
- 시퀀스 재번호: 프레임 번호를 0001부터 다시 매깁니다.
- 이름 표(CSV): 원래 이름과 새 이름을 엑셀로 정리한 표대로 바꿉니다.
- 사본 만들기: 원본은 그대로 두고 새 이름으로 복사합니다.

### 형상관리 (SVN)

팀 저장소의 파일을 받고, 올리고, 잠급니다. Windows에는 svn이 함께 설치됩니다. Mac은 Homebrew로 svn을 따로 설치합니다(`brew install subversion`).

<table>
<tr>
<td width="50%"><img src="docs/screenshots/vcs-working-copy.png" alt="작업 사본"></td>
<td width="50%"><img src="docs/screenshots/vcs-locks.png" alt="잠금 현황"></td>
</tr>
<tr>
<td align="center">작업 사본</td>
<td align="center">잠금 현황</td>
</tr>
</table>

- 작업 사본: 바뀐 파일 확인 · 커밋 · 업데이트 · 잠금 · 되돌리기 · 충돌 해결. 파일마다 바뀐 내용(텍스트 · 이미지)을 보거나 이전 버전을 받습니다.
- 안전한 업데이트: 내가 바꾼 파일이 서버에서도 바뀌었으면 받기 전에 알려 줍니다. 충돌마다 누가 언제 올린 변경인지 보고 내 파일과 서버 버전 중에서 선택하며, 선택하지 않은 내 파일은 휴지통에 보관합니다.
- 수정 전 잠그기: 작업 사본의 전체 파일에서 아직 수정하지 않은 파일도 찾아 잠급니다. 서버에 새 버전이 있으면 그 파일만 업데이트한 뒤 잠급니다.
- 잠금 현황: 저장소 전체에서 누가 어떤 파일을 잠갔는지 보고, 오래된 잠금을 정리합니다.
- 잠금 필수: UE5 에셋(.uasset · .umap)은 잠근 사람만 수정할 수 있어, 두 사람이 같은 에셋을 동시에 고치지 않습니다.
- 커밋 전 검사: 쓸 수 없는 이름 · 너무 긴 경로 · 큰 파일을 커밋 전에 알립니다. UE5 프로젝트는 Saved 같은 캐시 폴더, 잠그지 않고 고친 에셋, 맞지 않는 접두사도 잡습니다.
- 팀 저장소 받기: 서버에서 프로젝트를 골라 받습니다. 창을 닫거나 앱을 다시 켜도 이어서 받습니다. 저장소 관리자는 팀 설정 준비에서 UE5용 무시 목록과 잠금 필수를 한 번에 정합니다.
- Writables 연동: Writables에 로그인하면 작업 사본 화면에 내 업무 목록이 보이고, 커밋 메시지에 업무 번호(#W-123)를 넣어 커밋과 업무를 잇습니다.


### 텍스처 도구

Base Color(또는 Height) 이미지 한 장으로 PBR 맵을 만듭니다.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/texture-maps.png" alt="맵 만들기"></td>
<td width="50%"><img src="docs/screenshots/texture-pack.png" alt="채널 패킹"></td>
</tr>
<tr>
<td align="center">맵 만들기</td>
<td align="center">채널 패킹</td>
</tr>
</table>

- Normal · Height · Roughness · AO · ORM 맵을 만들고, 구 · 큐브 · 평면에 입혀 확인합니다. 프리셋 값과 고친 값을 버튼 하나로 오가며 비교합니다.
- 심리스: 이어 붙여도 이음매가 보이지 않는 타일 텍스처로 만듭니다.
- 채널 패킹: 여러 이미지의 채널을 골라 한 장으로 합칩니다.
- 언리얼 이름 규칙(`T_이름_N`)으로 PNG · TGA · TIFF를 저장합니다.


### 파이프라인

<table>
<tr>
<td width="50%"><img src="docs/screenshots/pipeline-viewer.png" alt="3D 뷰어"></td>
<td width="50%"><img src="docs/screenshots/pipeline-checker.png" alt="UV 체커"></td>
</tr>
<tr>
<td align="center">3D 뷰어</td>
<td align="center">UV 체커</td>
</tr>
</table>

- 3D 뷰어: FBX · OBJ · glTF · STL 모델을 열어 실제 크기 · 폴리곤 수 · 재질 · UV를 확인합니다. 재질마다 쓰는 텍스처를 보여 주고, 찾지 못한 텍스처는 폴더를 선택해 연결합니다.

### 그 밖에

- 자주 쓰는 설정은 프리셋으로 저장하고, 파일이나 팀 공유 폴더로 팀원과 함께 씁니다.
- 터미널 · 자동화 스크립트 · AI 에이전트에서 쓰는 명령줄 도구(`editables-cli`)가 함께 설치됩니다.
- 실패한 작업은 작업 큐에서 다시 시도하고, 대기 중인 작업은 한 번에 취소합니다.
- 긴 작업(변환 · 비교 · 텍스처 내보내기)이 끝났을 때 창이 뒤에 있으면 OS 알림을 띄웁니다.
- 탭 · 스위치 · 사이드바의 선택 표시를 잡아 끌어 고릅니다. 켜면 나오는 세부 설정은 그 자리에서 부드럽게 펼쳐집니다.
- 사이드바의 모듈은 끌어서 순서를 바꿉니다(열려 있는 모듈은 잠깐 누른 뒤 끌기). 목록은 키보드(↑↓ · Space · Enter)로도 고르고 체크합니다.
- 창의 크기 · 위치를 기억하고, 다른 화면에 있어도 사이드바에서 남은 작업과 실패를 봅니다.
- **설정 → 도움말 → 문제 보고**에서 의견 · 오류를 보냅니다. 진단 정보를 같이 보내면 원인을 찾기 쉽습니다.

## 설치

[Releases](https://github.com/ktk-ring/editables-releases/releases/latest)에서 운영체제에 맞는 파일을 받습니다.

| 운영체제 | 파일 |
| --- | --- |
| Windows 10 · 11 | `Editables-Setup-<버전>.exe` |
| macOS 12 이상 (Apple Silicon) | `Editables_<버전>_aarch64.dmg` |

그 밖의 파일(`Editables_<버전>_x64-setup.exe` · `*.app.tar.gz` · `*.sig` · `latest.json`)은 자동 업데이트에 쓰이므로 받지 않아도 됩니다.

### 처음 실행할 때

코드 서명 · Apple 공증을 받지 않은 앱이라, 처음 한 번 운영체제가 확인 창을 띄웁니다.

- **Windows**: "Windows의 PC 보호" 창에서 **추가 정보 → 실행**을 누릅니다.
- **macOS**: DMG를 열어 Editables를 **응용 프로그램** 폴더로 끌어 놓은 뒤, 앱을 엽니다. 막히면 **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**를 누릅니다.
  - "손상되었기 때문에 열 수 없습니다"가 나오면 터미널에서 아래 명령을 실행한 뒤 다시 엽니다.

    ```bash
    xattr -dr com.apple.quarantine /Applications/Editables.app
    ```

### 외부 도구

영상 처리에 쓰는 FFmpeg와 형상관리에 쓰는 svn은 앱과 따로 한 번만 설치됩니다. 앱 업데이트 때는 다시 받지 않습니다.

- **Windows**: 설치 파일에 둘 다 들어 있습니다.
- **macOS**: FFmpeg는 처음 켤 때 받습니다(약 120MB). svn은 Homebrew로 따로 설치합니다(`brew install subversion`). 형상관리를 쓰지 않으면 없어도 됩니다.

## 업데이트

앱을 켜면 새 버전을 확인하고, 있으면 바뀐 점과 함께 알림 창을 띄웁니다. **설치 후 다시 시작**을 누르면 받는 동안 진행률이 보이고, 설치가 끝나면 앱이 자동으로 다시 시작됩니다. 업데이트한 뒤 처음 켜면 새로운 기능을 그림과 함께 소개합니다. 알림 창을 닫아도 사이드바의 새 버전 표시나 **설정 → 도움말 → 업데이트**에서 설치할 수 있습니다.

## 라이선스

- Editables는 무료로 내려받아 쓸 수 있습니다. 소스 코드는 공개하지 않으며, 오픈소스 라이선스는 부여하지 않습니다.
- 모든 권리는 make editable의 김태균에게 있습니다.
- 함께 들어 있는 외부 구성 요소의 라이선스는 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)에 있습니다. 앱의 **설정 → 도움말 → 오픈소스 라이선스**에서도 볼 수 있습니다.
