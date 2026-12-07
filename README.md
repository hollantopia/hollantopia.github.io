# hollantopia 블로그

주소: https://hollantopia.github.io

Hugo(정적 사이트 생성기)와 PaperMod 테마로 만든 블로그입니다. `main` 브랜치에 push하면 GitHub Actions가 자동으로 사이트를 만들어 올립니다.

## 폴더 구조

| 경로 | 내용 |
| --- | --- |
| `hugo.toml` | 사이트 설정 (제목, 메뉴, 다크 모드, 목차 등) |
| `content/posts/` | 글 |
| `content/about.md` | 소개 페이지 |
| `themes/PaperMod/` | 테마 (git submodule, 직접 고치지 않음) |
| `.github/workflows/hugo.yml` | 자동 배포 설정 |

## 새 글 쓰기

1. 글 폴더를 만듭니다. 이미지와 글을 한 폴더에 둡니다.

   ```powershell
   hugo new content posts/글-주소/index.md
   ```

2. `content/posts/글-주소/index.md`가 생깁니다. 맨 위의 `---` 사이에 제목과 날짜가 있고, `draft: true`(초안)로 시작합니다.
3. 이미지는 같은 폴더에 넣고 본문에서 이렇게 씁니다.

   ```markdown
   ![설명](사진이름.jpg "사진 아래 캡션")
   ```

4. 접기 상자는 이렇게 씁니다.

   ```html
   <details>
   <summary>제목</summary>

   접힌 내용

   </details>
   ```

## 한국어·영어 두 편 쓰기

같은 글 폴더에 두 파일을 둡니다. 이미지는 두 글이 같이 씁니다.

| 파일 | 공개 주소 |
| --- | --- |
| `content/posts/글-주소/index.md` | `/posts/글-주소/` (한국어) |
| `content/posts/글-주소/index.en.md` | `/en/posts/글-주소/` (영어) |

두 파일이 같은 폴더에 있으면 글 위쪽에 번역 링크가 자동으로 붙습니다. 발행할 때는 두 파일 모두 `draft: false`로 바꿉니다. 소개·보관함·검색 페이지도 `about.en.md`처럼 `.en.md` 파일로 따로 있습니다.

> 물결표 주의: 범위를 `10~18%`처럼 `~`로 쓰면 마크다운이 취소선으로 바꿀 수 있습니다. 본문에서는 `10\~18%`처럼 앞에 `\`를 붙이거나 `10–18%`(긴 줄표)로 쓰세요.

## 로컬 미리보기

```powershell
hugo server -D
```

브라우저에서 http://localhost:1313 을 엽니다. `-D`를 붙이면 초안도 보입니다. 파일을 저장하면 바로 반영됩니다. 끝낼 때는 터미널에서 Ctrl+C를 누릅니다.

## 발행하기

1. 글 맨 위의 `draft: true`를 `draft: false`로 바꿉니다.
2. 올립니다.

   ```powershell
   git add .
   git commit -m "글 발행: 제목"
   git push
   ```

3. 1~2분 뒤 사이트에 나타납니다. 진행 상황은 GitHub 저장소의 **Actions** 탭에서 볼 수 있습니다.

> 주의: 저장소가 공개(public)라서 **push한 초안은 사이트에는 안 보여도 저장소에서는 누구나 읽을 수 있습니다.** 공개하기 싫은 초안은 commit만 하고 push하지 마세요.

## 올리면 안 되는 것

- 게임 데이터, ISO, ELF, APK, 생성 코드, 패치 파일, 세이브
- ISO·ELF를 특정하는 파일 해시
- 개인 경로(`C:\Users\...` 등), 실명, 이메일, 기기 시리얼
- 스크린샷의 개인 정보 (이름 입력 화면 등)

## 설정 바꾸기

- 사이트 제목: `hugo.toml`의 `title`
- 첫 화면 문구: `hugo.toml`의 `[params.homeInfoParams]`
- 다크 모드 기본값: `hugo.toml`의 `defaultTheme` (`auto` / `light` / `dark`)
- 테마 업데이트: `git submodule update --remote themes/PaperMod`
