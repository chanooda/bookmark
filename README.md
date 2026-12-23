# mark.

Chrome 새 탭을 북마크 관리 화면으로 바꾸는 확장 프로그램입니다(Manifest V3). 따로 저장소를 두지 않고 `chrome.bookmarks` API로 Chrome 기본 북마크를 직접 읽고 고칩니다. 그래서 Chrome 북마크와 새 탭 화면이 늘 같은 데이터를 봅니다.

## 구성

- React + Vite, TanStack Query, dnd-kit(드래그 정렬), shadcn/ui
- `@chanooda/libs`, `@chanooda/libs-react`를 씁니다
- chrome API가 없는 개발 환경에서는 mock 북마크 트리로 대체합니다
- 화면 설정(언어, 테마)은 브라우저 local storage에 둡니다

## 실행

```sh
pnpm install      # @chanooda 패키지를 받으려면 GITHUB_AUTH_TOKEN(read:packages)이 필요합니다
pnpm dev          # 개발 서버
pnpm build:ext    # 확장 프로그램 빌드, mark-extension.zip 생성
pnpm check        # biome
```

## 문서

| 파일 | 내용 |
| --- | --- |
| `PRIVACY.md` | 개인정보 처리방침 |
| `store-assets/` | Chrome Web Store 등록 문구와 이미지 |
| `docs/superpowers/` | 다국어 지원 설계와 구현 계획 |

## 관련

다른 프로젝트와의 관계는 [ontology](https://github.com/chanooda/ontology)에서 관리합니다. 로컬에서는 이 저장소와 나란히 있는 `../ontology`입니다.
