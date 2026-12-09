# TRPG Scenario Studio 1.1

브라우저에서 사용하는 TRPG 시나리오 집필 웹 애플리케이션의 배포 준비 버전입니다.
React + TypeScript + Vite로 구성되어 있으며 Vercel에 정적 웹사이트로 배포할 수 있습니다.

## 1. 가장 쉬운 배포 방법: GitHub + Vercel

### 준비물
- GitHub 계정
- Vercel 계정 (GitHub 계정으로 가입 가능)
- 이 프로젝트 ZIP 파일

### A. GitHub에 프로젝트 올리기
1. GitHub에 로그인합니다.
2. 우측 상단 `+` → `New repository`를 선택합니다.
3. 저장소 이름을 `trpg-scenario-studio` 등으로 입력합니다.
4. 공개 여부는 원하는 대로 선택하고 `Create repository`를 누릅니다.
5. 저장소 화면에서 `Add file` → `Upload files`를 선택합니다.
6. ZIP을 먼저 압축 해제한 뒤, **압축 파일 자체가 아니라 안에 들어 있는 파일과 `src` 폴더**를 업로드 영역에 끌어다 놓습니다.
7. `Commit changes`를 눌러 저장합니다.

### B. Vercel에서 웹사이트 배포하기
1. https://vercel.com 에 접속해 GitHub 계정으로 로그인합니다.
2. 대시보드에서 `Add New` → `Project`를 선택합니다.
3. 방금 만든 `trpg-scenario-studio` 저장소 옆의 `Import`를 누릅니다.
4. 프로젝트 설정에서 다음 값을 확인합니다.
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install` (기본값 사용)
5. `Deploy`를 누릅니다.
6. 빌드가 끝나면 `https://프로젝트이름.vercel.app` 형태의 주소가 생성됩니다. 이 주소가 배포된 웹사이트 주소입니다.

`vercel.json`에 Vite 빌드 및 페이지 경로 재작성 설정을 포함해 두었습니다. 별도의 환경 변수는 현재 버전에 필요하지 않습니다.

### C. 수정 사항 다시 배포하기
GitHub 저장소에 수정한 파일을 업로드하고 `Commit changes`를 누르면 Vercel이 변경 사항을 감지해 자동으로 다시 배포합니다. 배포가 끝난 뒤 같은 웹사이트 주소에서 새 버전을 확인할 수 있습니다.

## 2. 배포 전에 내 컴퓨터에서 확인하기 (선택)

Node.js 20 이상을 설치한 뒤 프로젝트 폴더에서 터미널을 열고 실행합니다.

```bash
npm install
npm run dev
```

터미널에 표시되는 `http://localhost:5173` 주소를 브라우저에서 엽니다.

실제 배포용 빌드 확인은 다음과 같습니다.

```bash
npm run build
npm run preview
```

## 3. 현재 버전의 저장 방식과 중요한 제한

- 현재 데이터는 서버가 아니라 **사용 중인 브라우저의 IndexedDB**에 저장됩니다.
- 따라서 웹사이트 주소로 배포한 뒤에도 자료는 기본적으로 해당 브라우저/기기에만 남습니다. 다른 컴퓨터나 다른 브라우저와 자동으로 동기화되지 않습니다.
- 브라우저 사이트 데이터를 삭제하거나 저장 환경을 초기화하기 전에 앱의 `내보내기 및 백업`에서 JSON 백업을 내려받으세요.
- 이 버전에는 회원가입, 로그인, 클라우드 데이터베이스, 기기 간 동기화가 아직 없습니다. 웹사이트를 공개 배포했다고 해서 시나리오 데이터가 서버에 저장되거나 계정으로 보호되는 것은 아닙니다.
- 현재 앱은 개인 작업용 프로토타입입니다. GM/플레이어 공개 범위는 편집·내보내기 보조 기능이며, 권한이 분리된 서버 보안 기능이 아닙니다. 민감한 GM 자료를 플레이어에게 안전하게 공유하는 기능으로 사용하면 안 됩니다.

## 4. 다음 개발 단계

정식 웹서비스로 사용하려면 다음 기능을 추가해야 합니다.
1. 회원가입 및 로그인
2. 사용자별 프로젝트 권한과 서버 데이터베이스
3. 자동 저장 및 여러 기기 간 동기화
4. GM 전용 데이터와 플레이어 공개 데이터의 서버 측 권한 분리
5. 서버 저장 백업 및 복원

현재 배포 설정은 위 기능을 추가하기 전, 먼저 웹사이트 형태로 온라인에 올려 화면과 기본 기능을 테스트하기 위한 1단계입니다.

## 기술 스택

- React 18
- TypeScript
- Vite 6
- IndexedDB (`idb-keyval`)
- React Flow (`@xyflow/react`)
- Lucide React
