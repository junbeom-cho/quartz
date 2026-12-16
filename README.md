# Quartz Wiki

Obsidian vault에서 `publish: true`인 노트만 골라 [Quartz v5](https://quartz.jzhao.xyz/)로 정적 사이트를 만들고, 자기 서버의 Caddy로 게시하는 저장소입니다.
[jackyzha0/quartz](https://github.com/jackyzha0/quartz)의 fork이며, 업스트림은 그대로 따라가고 설정과 스타일만 바꿔 씁니다.

아래 설명에서 `wiki.example.com`은 사이트 도메인, `<사용자>`는 GitHub 계정, `<저장소 경로>`는 서버에서 이 저장소를 clone한 폴더입니다. 자기 값으로 바꿔 읽으세요.

## 만든 이유

공부하며 알게 된 내용을 Obsidian에 기록하는데, 블로그에 올리려고 다시 다듬고 옮기는 일이 부담이었습니다. 노트를 옮겨 쓰지 않고 그대로 공개하기 위해 Quartz로 빌드하고, 쓰던 홈 서버에서 직접 호스팅합니다.

## 목차

- [만든 이유](#만든-이유)
- [아키텍처](#아키텍처)
- [개발 스택](#개발-스택)
- [디렉토리 구조](#디렉토리-구조)
- [빠른 시작](#빠른-시작)
- [주요 명령](#주요-명령)
- [내 환경에 맞게 바꾸기](#내-환경에-맞게-바꾸기)
- [배포](#배포)
- [커스터마이징 규칙](#커스터마이징-규칙)
- [업그레이드 참고](#업그레이드-참고)
- [관련 문서](#관련-문서)
- [라이선스](#라이선스)

## 아키텍처

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg">
  <img alt="아키텍처: 서버에서 deploy.sh를 실행하면 GitHub의 설정과 Obsidian vault의 노트로 사이트를 빌드하고, 공개 검사를 통과한 결과만 사이트 폴더로 옮겨 Caddy가 방문자에게 서빙하는 구조" src="docs/assets/architecture-light.svg">
</picture>

- **① 빌드**: `git pull`로 최신 설정을 받고, `publish: true`인 노트만 골라 `STAGING`에 정적 사이트를 만듭니다.
- **② 공개 검사**: `check-publish.mjs`가 `STAGING`과 vault를 비교해, 비공개 노트가 섞였으면 배포를 멈춥니다.
- **③ 교체**: `STAGING`의 내용을 `rsync`로 `LIVE`에 옮깁니다.
- **Caddy**: `LIVE`를 정적 파일로 서빙합니다. 방문 통계는 브라우저가 Umami로 보냅니다.

## 개발 스택

| 구분          | 기술                         | 버전     |
| ------------- | ---------------------------- | -------- |
| 런타임        | Node.js (mise)               | 24       |
| 언어          | TypeScript                   | ^7.0.2   |
| 사이트 생성기 | Quartz                       | 5.5.0    |
| UI 렌더링     | Preact                       | ^10.28.2 |
| 마크다운 처리 | unified                      | ^11.0.5  |
| 번들링        | esbuild                      | ^0.28.2  |
| 스타일        | Sass (`esbuild-sass-plugin`) | ^3.6.0   |
| 테스트        | `tsx --test`                 | ^4.21.0  |
| 포맷          | Prettier                     | ^3.10.2  |
| 웹 서버       | Caddy (Docker)               | -        |

## 디렉토리 구조

```text
.
├── deploy/                  # 서버 배포
│   ├── deploy.sh            # 빌드·검사·교체
│   ├── check-publish.mjs    # 비공개 노트 유출 검사
│   ├── Caddyfile            # 서버 Caddy 설정 사본
│   └── test-vault/          # 배포 검사용 테스트 vault
├── docs/                    # Quartz 공식 문서 (업스트림)
│   └── assets/              # 이 README의 아키텍처 그림
├── guide/                   # 노트 작성 가이드
├── quartz/                  # Quartz 코어 (업스트림)
│   ├── cli/                 # `npx quartz` 명령
│   ├── components/          # 페이지 레이아웃·UI 컴포넌트
│   ├── plugins/             # 내장 플러그인과 플러그인 로더
│   ├── processors/          # 파싱·필터·출력 단계
│   ├── static/              # 폰트, 아이콘, robots.txt, 공유 이미지
│   └── styles/              # 스타일 (커스텀은 custom.scss)
├── content/                 # 기본 콘텐츠 폴더 (비어 있음, vault는 -d로 지정)
├── mac-build.sh             # macOS 로컬 미리보기
├── win-build.bat            # Windows 로컬 미리보기
├── mise.toml                # Node 버전
├── package.json             # 의존성과 스크립트
├── quartz.config.yaml       # 사이트·플러그인 설정
├── quartz.lock.json         # 플러그인 버전 고정
└── quartz.ts                # 설정 진입점 (robots.txt 복사, Umami)
```

## 빠른 시작

### 사전 요구사항

- Node.js 22.22 이상 (이 프로젝트는 [mise](https://mise.jdx.dev/)로 Node 24 사용)
- npm 10.9.2 이상
- 빌드할 Obsidian vault

### 설치

```bash
git clone git@github.com:<사용자>/quartz.git   # 이 저장소를 fork한 본인 저장소
cd quartz
mise install                # mise.toml → Node 24
npm ci                      # 의존성 설치
npx quartz plugin install   # quartz.lock.json 기준 플러그인 설치 (.quartz/plugins)
```

### 실행

```bash
npx quartz build --serve -d <vault 경로>   # http://localhost:8080
```

frontmatter에 `publish: true`가 있는 노트만 보입니다. vault 경로를 적어 둔 [미리보기 스크립트](#미리보기-스크립트)를 써도 됩니다.

## 주요 명령

| 명령어                                     | 설명                                                                |
| ------------------------------------------ | ------------------------------------------------------------------- |
| `npx quartz build --serve -d <vault 경로>` | 로컬 미리보기 (<http://localhost:8080>, 파일 변경 시 자동 새로고침) |
| `npx quartz build -d <vault 경로>`         | `public/`에 정적 사이트 빌드                                        |
| `npx quartz upgrade`                       | 업스트림 최신 버전 반영                                             |
| `npx quartz plugin install`                | lockfile 기준 플러그인 설치                                         |
| `npx quartz plugin list`                   | 설치된 플러그인 목록                                                |
| `npm run docs`                             | Quartz 공식 문서(`docs/`)를 로컬에서 보기                           |
| `npm run check`                            | 타입 검사 + 포맷 검사                                               |
| `npm run format`                           | Prettier로 전체 포맷                                                |
| `npm test`                                 | 테스트 실행 (`tsx --test`)                                          |
| `deploy/deploy.sh`                         | 서버 배포 ([배포](#배포) 참고)                                      |

### 미리보기 스크립트

로컬 미리보기용입니다. 안에 적힌 vault 경로를 자기 vault 경로로 바꿔서 씁니다.

| 파일            | 설명                              |
| --------------- | --------------------------------- |
| `mac-build.sh`  | macOS 로컬 미리보기 (포트 8080)   |
| `win-build.bat` | Windows 로컬 미리보기 (포트 8081) |

## 내 환경에 맞게 바꾸기

fork한 뒤 아래 값을 자기 것으로 바꿉니다. 사이트 주소가 들어간 곳은 `baseUrl`을 바꾸기 **전에** 이 명령으로 한 번에 찾을 수 있습니다.

```bash
git grep -nF "$(sed -n 's/^  baseUrl: //p' quartz.config.yaml)" -- ':!docs'
```

| 파일                                                     | 바꿀 값                                                                                                                                             |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`quartz.config.yaml`](quartz.config.yaml)               | `pageTitle`(사이트 이름), `baseUrl`(`wiki.example.com`, `https://` 없이), `ignorePatterns`(vault에서 빌드하지 않을 폴더), footer 플러그인의 `links` |
| [`quartz/static/robots.txt`](quartz/static/robots.txt)   | `Sitemap: https://wiki.example.com/sitemap.xml`                                                                                                     |
| [`quartz.ts`](quartz.ts)                                 | Umami 추적 스크립트의 `src`(Umami 서버 주소), `websiteId`, `domains`(사이트 도메인). Umami를 쓰지 않으면 `UmamiAnalytics` 블록을 통째로 지움        |
| [`quartz/styles/custom.scss`](quartz/styles/custom.scss) | footer 링크를 아이콘으로 바꾸는 `a[href*="…"]` 선택자. footer `links`의 주소와 맞춰야 아이콘이 나옴                                                 |
| [`deploy/deploy.sh`](deploy/deploy.sh) 맨 위 변수        | 아래 [배포](#배포)의 변수 표                                                                                                                        |
| [`deploy/Caddyfile`](deploy/Caddyfile)                   | `@quartz host wiki.example.com`, `.html` 주소를 리다이렉트하는 두 `redir`의 `https://wiki.example.com`                                              |
| [`guide/`](guide)                                        | 사이트 주소가 들어간 예시 (사이트 동작에는 영향 없음)                                                                                               |

## 배포

서버에서 vault를 빌드하고, 서버의 Caddy(Docker 컨테이너)가 결과물을 정적 파일로 서빙합니다. 배포에 쓰는 파일은 `deploy/`에 있습니다.

| 파일                                                   | 설명                                                                                           |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| [`deploy/deploy.sh`](deploy/deploy.sh)                 | 서버 배포. 최신 커밋을 받아 빌드하고, 검사를 통과하면 사이트 폴더(`LIVE`)를 교체               |
| [`deploy/Caddyfile`](deploy/Caddyfile)                 | 서버 Caddy 설정(`CADDY_SNIPPET`)의 사본 (URL 처리, 404, 캐시). 서버 설정과 다르면 배포 때 경고 |
| [`deploy/check-publish.mjs`](deploy/check-publish.mjs) | `deploy.sh`가 쓰는 검사. 비공개 노트나 `.canvas`·`.base`가 빌드 결과에 들어가면 배포를 막음    |
| [`deploy/test-vault/`](deploy/test-vault)              | `deploy/deploy.sh --ci`가 빌드하는 테스트 vault (공개 노트와, 걸러져야 하는 비공개 노트)       |

`deploy/deploy.sh` 맨 위의 경로를 서버에 맞게 고칩니다.

| 변수            | 뜻                                                                                 | 예                                      |
| --------------- | ---------------------------------------------------------------------------------- | --------------------------------------- |
| `VAULT_DIR`     | 서버에 있는 Obsidian vault                                                         | `/home/<계정>/obsidian-vault`           |
| `STAGING`       | 빌드 결과를 임시로 두는 폴더                                                       | `/data/quartz/.staging`                 |
| `LIVE`          | Caddy가 서빙하는 사이트 폴더. Caddy 컨테이너에서 `/srv/wiki`로 보이도록 마운트     | `/data/caddy/site/wiki`                 |
| `CADDY_SNIPPET` | 서버 Caddy가 불러오는 wiki 설정 파일. `deploy/Caddyfile`과 같은지 배포 때마다 비교 | `<Caddy 설정 폴더>/conf.d/quartz.caddy` |

`deploy/Caddyfile`은 사이트 블록 안에서 `import`하는 조각입니다. 서버의 메인 Caddyfile에 `(security)` 스니펫(404 응답에 보안 헤더를 다시 붙일 때 씀)과, 이 조각을 불러오는 사이트 블록이 있어야 합니다.

```caddy
(security) {
	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "strict-origin-when-cross-origin"
		-Server
	}
}

wiki.example.com {   # 와일드카드(*.example.com) 블록 하나에 여러 서비스를 import해도 됨
	import security
	import conf.d/*.caddy
}
```

처음 한 번:

1. 서버에 `git`, `rsync`, `flock`(util-linux), mise가 있는지 확인하고, 저장소를 clone한 뒤 `mise install`
2. [내 환경에 맞게 바꾸기](#내-환경에-맞게-바꾸기)를 반영해 커밋·push
3. `wiki.example.com` DNS를 서버 공인 IP로 연결 (HTTPS 인증서는 Caddy가 발급)
4. `deploy/Caddyfile`을 서버의 `CADDY_SNIPPET` 위치에 복사하고, Caddy 컨테이너에 `LIVE`의 상위 폴더를 `/srv`로 마운트 (예: `/data/caddy/site:/srv:ro`)
5. `deploy/deploy.sh --dry-run`으로 빌드·검사가 통과하는지 확인한 뒤 첫 배포: `deploy/deploy.sh`
6. Caddy 설정 반영: `docker exec caddy caddy reload --config /etc/caddy/Caddyfile` (컨테이너 이름이 `caddy`일 때)

배포는 수동으로만 합니다. 커밋을 push하거나 vault 노트를 고친 뒤 서버의 저장소 폴더에서 본인 계정으로 실행합니다(root로 실행하면 막음). 둘 다 먼저 `git pull --ff-only`로 최신 커밋을 받습니다.

```bash
deploy/deploy.sh            # 빌드·검사 후 사이트 교체
deploy/deploy.sh --dry-run  # 빌드·검사까지만 (사이트는 그대로)
```

- 커밋하지 않은 변경(새 파일 포함)도 그대로 빌드돼 사이트에 올라가므로, 배포 전에 `git status`로 확인합니다.
- origin을 force-push해 커밋을 되돌렸다면(예: 잘못 올린 글 지우기) 서버 저장소에 옛 커밋이 남아 있으므로, 서버에서 `git reset --hard origin/v5 && deploy/deploy.sh`로 맞춥니다.
- 사이트에 마지막으로 올린 커밋은 `deploy/logs/deployed-commit`에 남습니다 (`.gitignore`에 들어 있어 커밋되지 않음).

배포 전 검사:

- 사이트에는 frontmatter에 `publish: true`가 있는 노트만 올라갑니다 (`explicit-publish` 플러그인 + `check-publish.mjs`).
- 빌드가 노트를 하나도 거르지 않으면 publish 필터가 고장 난 것으로 보고 배포를 막습니다. vault에 비공개 노트가 하나도 없으면 이 검사에 걸리므로, 공개하지 않을 노트가 최소 하나는 있어야 합니다.
- 플러그인을 불러오지 못했거나 `index.html`·`404.html`이 없어도 배포를 막습니다.

Caddy 설정을 바꿀 때는 `deploy/Caddyfile`과 서버의 `CADDY_SNIPPET`을 똑같이 고친 뒤 Caddy를 reload합니다.

CI는 따로 없습니다. 배포할 때마다 `deploy.sh`가 위의 배포 전 검사를 하고, 하나라도 걸리면 사이트를 바꾸지 않습니다. 미리 확인하려면 `npm run check`(타입·포맷), `npm test`를 실행하고, 서버에서는 `deploy/deploy.sh --ci`로 테스트 vault 설치·빌드·검사까지 돌려 볼 수 있습니다 (`flock`이 없는 Windows에서는 실행되지 않음). `.github/workflows/`의 upstream workflow들은 `jackyzha0/quartz`에서만 실행되므로 손대지 않습니다.

## 커스터마이징 규칙

업스트림을 따라가기 위해 아래 파일만 수정합니다. 그 밖의 `quartz/` 코어 파일을 고치면 `upgrade` 때 충돌이 납니다.

| 파일                        | 용도                                                                       |
| --------------------------- | -------------------------------------------------------------------------- |
| `quartz.config.yaml`        | 사이트 설정, 플러그인, 폰트 지정 (`configuration.fonts`)                   |
| `quartz/styles/custom.scss` | 커스텀 스타일, `@font-face` 선언                                           |
| `quartz/static/`            | 폰트 파일, `robots.txt`, 공유 이미지(`og-image.png`) 등 정적 파일          |
| `quartz.ts`                 | 커스텀 조건 등록 (`is-index`), 루트 `robots.txt` 복사, Umami 추적 스크립트 |

노트 작성법은 [`guide/frontmatter-guide.md`](guide/frontmatter-guide.md)(frontmatter 키, OG 이미지)를 봅니다.

## 업그레이드 참고

- 서버에서 `npx quartz upgrade`, `npm i`, `npx quartz plugin install`은 `flock -o /tmp/quartz-deploy.lock npx quartz upgrade`처럼 배포 잠금을 잡고 실행합니다. 잠금 파일이 바뀐 커밋을 배포할 때 `deploy.sh`가 `node_modules`와 `.quartz/plugins`를 다시 설치하므로, 겹치면 양쪽 설치가 모두 깨집니다.
- `npx quartz upgrade` 중 충돌이 나면 충돌을 해결하고 커밋한 뒤 `flock -o /tmp/quartz-deploy.lock sh -c 'npm i && npx quartz plugin install'`을 실행합니다. 충돌이 나면 upgrade가 이 두 단계 전에 멈추기 때문입니다.
- 업스트림이 esbuild 버전을 올리면 `npm install` 때 설치 스크립트 경고가 뜹니다. `npm install-scripts approve esbuild`로 새 버전을 허용합니다.

## 관련 문서

- [AGENTS.md](AGENTS.md): AI 에이전트 작업 규칙
- [CHANGELOG.md](CHANGELOG.md): Quartz 업스트림의 변경 이력
- [guide/frontmatter-guide.md](guide/frontmatter-guide.md): 노트 frontmatter 작성법
- [docs/index.md](docs/index.md): Quartz 공식 문서

## 라이선스

[MIT License](LICENSE.txt)
