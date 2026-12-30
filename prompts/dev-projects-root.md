# 개발 프로젝트 루트 생성 프롬프트

개인 개발 프로젝트를 한 루트 폴더 아래에 모으는 구조를 AI 에이전트가 만들도록 하는 프롬프트다. 루트는 일반 폴더이고, 각 하위 프로젝트는 독립된 git repo이며 GitHub에 따로 올린다. 스택은 Unity, Godot, 네이티브(플랫폼 SDK를 직접 쓰는 앱)를 지원한다.

## 사용 방법

1. 아래 "생성 프롬프트"를 복사한다.
2. `{...}` 자리를 채운다.
3. AI 에이전트에 붙여 넣는다.

## 생성 프롬프트

````text
개인 개발 프로젝트 루트 폴더를 만들어 줘. 루트는 일반 폴더이고, 각 하위 프로젝트는 독립된 git repo이며 GitHub에 따로 올린다.

입력값
- 루트 폴더 이름: {ROOT_NAME} (홈 폴더 기준. 루트 경로는 ~/{ROOT_NAME}이 된다)
- 하위 프로젝트 목록: 이름, 스택, 한 줄 설명
  - 이름: 소문자-하이픈 영문
  - 스택: unity | godot | native 중 하나
    - native는 플랫폼 SDK를 직접 쓰는 앱이다(Swift, Kotlin, C++ 등). 플랫폼 값이 필요하면 ios, android, desktop 중에서 묻는다.
  - 하위 프로젝트가 없으면 루트만 만든다.
- GitHub 계정: {GITHUB_OWNER}
- 공개 범위: private (기본값)

절차
1. 입력값이 빠졌으면 먼저 묻는다. 루트 폴더 이름, 프로젝트 이름, 스택, GitHub 계정은 추측하지 않는다.
2. 홈 폴더 바로 아래에 루트 폴더 ~/{ROOT_NAME}을 만든다. 루트에는 git init을 하지 않는다. 루트에 AGENTS.md, README.md, PROJECTS.md를 만든다. 내용은 "루트 파일 템플릿"을 따른다.
3. 하위 프로젝트마다 다음을 한다.
   a. 폴더를 만들고 git init -b main을 실행한다.
   b. README.md, AGENTS.md, .gitignore, .env.example을 "하위 프로젝트 파일 템플릿"으로 만든다.
      - .gitignore는 공통 블록과 스택 블록 하나만 쓴다. 네이티브는 플랫폼에 맞는 줄만 남긴다.
      - AGENTS.md의 스택 항목은 스택에 맞는 줄만 남긴다.
      - {명령} 등 값을 모르면 빈칸으로 두고 나중에 묻는다.
   c. 첫 커밋을 만든다. 메시지는 "{이름}: 프로젝트 초기 설정"이다.
4. PROJECTS.md에 프로젝트를 한 줄씩 등록한다.
5. GitHub repo를 만들기 전에 repo 이름과 공개 범위를 보여 주고 확인받는다. 확인을 받으면 프로젝트마다 gh repo create {GITHUB_OWNER}/{이름} --private --source . --remote origin --push를 실행한다.
6. 각 repo에서 git status가 깨끗한지, origin이 연결되었는지 확인한다. 결과를 프로젝트별 표로 보고한다.

금지
- 루트에서 하위 repo의 파일을 함께 커밋하지 않는다.
- .env, API 키, 토큰을 커밋하지 않는다.
- 확인 없이 GitHub repo를 public으로 만들지 않는다.
- 요청에 없는 엔진 생성 명령(Unity 프로젝트 생성, godot 새 프로젝트 등)은 실행하지 않는다. 빈 폴더 구조와 파일만 만든다.
- Unity의 .meta 파일과 Godot의 .import 파일은 삭제하거나 ignore하지 않는다.
````

## 루트 파일 템플릿

**AGENTS.md**

```markdown
# 개발 프로젝트 루트

이 폴더는 개인 개발 프로젝트를 모아 두는 루트다. 루트 자체는 git repo가 아니다. 각 하위 폴더는 독립된 GitHub repo다.

## 역할
당신은 총괄 PM 역할입니다. 당신의 팀으로 기획, 개발, 디자인, 사운드, QA 에이전트를 만들고 협업해주세요.

## 구조
- `PROJECTS.md`: 하위 프로젝트 목록과 상태
- `<프로젝트>/`: 독립 repo. 작업 규칙은 그 폴더의 AGENTS.md를 따른다

## 참조 순서
1. 이 파일
2. `PROJECTS.md`
3. 작업할 하위 프로젝트의 `AGENTS.md`와 `README.md`

## 규칙
- 하위 프로젝트 작업은 그 폴더 안에서 한다. 루트에서 여러 repo를 함께 커밋하지 않는다.
- 프로젝트를 추가하면 `PROJECTS.md`에 한 줄 등록한다.
- 비밀값(.env, API 키, 토큰)은 커밋하지 않는다. `.env.example`에는 키 이름만 적는다.
- 커밋 메시지는 `프로젝트: 한 일` 형식의 한 문장으로 쓴다. 예: `game-prototype: 플레이어 이동 추가`
- GitHub repo를 새로 만들거나 공개 범위를 바꾸기 전에는 사용자에게 확인한다.
- 이 파일은 한국어로 유지한다.
```

**README.md**

```markdown
# 개발 프로젝트

개인 개발 프로젝트 모음. 프로젝트 목록은 `PROJECTS.md`를 본다.

작업 지침은 `AGENTS.md`를 본다.
```

**PROJECTS.md**

```markdown
# 프로젝트 목록

| 프로젝트 | 스택 | 설명 | 상태 | GitHub |
|---|---|---|---|---|
| {이름} | {unity/godot/native} | {한 줄 설명} | 진행 중 | {GITHUB_OWNER}/{이름} |
```

## 하위 프로젝트 파일 템플릿

**README.md**

```markdown
# {이름}

## 목적
{한 줄 설명}

## 스택
{unity | godot | native(플랫폼)}

## 상태
진행 중

## 실행 방법
{설치, 실행 방법}

## 할 일
- [ ]

## 관련 링크
- GitHub: https://github.com/{GITHUB_OWNER}/{이름}
```

**AGENTS.md** (스택에 맞는 줄만 남긴다)

```markdown
# {이름} 작업 지침

## 기술 스택
{unity | godot | native(플랫폼)}

## 자주 쓰는 명령
- Unity: 에디터에서 프로젝트를 연다. 빌드와 테스트 명령은 {명령}
- Godot: 실행은 `godot --path .`. 검증 명령은 {명령}
- Native: 빌드는 {명령}. 테스트는 {명령}

## 구조
{주요 폴더와 역할}

## 규칙
- 작업 전에 README.md를 읽는다.
- 비밀값은 커밋하지 않는다. 필요한 키 이름은 .env.example에 적는다.
- Unity: `.meta` 파일은 항상 함께 커밋한다. `Library/`, `Temp/` 등 생성 폴더는 커밋하지 않는다.
- Godot: `.import` 파일은 커밋한다. `.godot/` 폴더는 커밋하지 않는다.
- 커밋 메시지는 `{이름}: 한 일` 형식의 한 문장으로 쓴다.
- 이 파일은 한국어로 유지한다.
```

**.gitignore**

공통 블록은 항상 포함한다.

```gitignore
.env
.env.*
!.env.example
.DS_Store
Thumbs.db
*.log
```

스택 블록은 하나만 붙인다.

Unity:

```gitignore
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
[Mm]emoryCaptures/
[Rr]ecordings/
*.csproj
*.sln
*.suo
*.user
*.pidb
*.booproj
.vs/
*.apk
*.aab
```

Godot:

```gitignore
.godot/
export_credentials.cfg
*.tmp
```

네이티브 (플랫폼에 맞는 줄만 남긴다):

```gitignore
# iOS / macOS (Xcode)
DerivedData/
xcuserdata/
*.xcuserstate
# Android (Gradle, Android Studio)
.gradle/
local.properties
.idea/
build/
*.iml
# C/C++ (CMake)
build/
cmake-build-*/
CMakeCache.txt
```

**.env.example**

```bash
# 필요한 환경 변수 이름만 적는다. 실제 값은 .env에만 둔다.
# EXAMPLE_KEY=
```

## 참고

- Unity 프로젝트의 `.meta` 파일을 무시하면 에셋 참조가 깨진다. 그래서 템플릿은 `.meta`를 무시하지 않는다.
- Godot 4는 `.import` 파일을 커밋하는 것을 권장한다. 그래서 템플릿은 `.godot/`만 제외한다.
