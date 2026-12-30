# Project OVERFLIP — Phase 0 AAA Toolchain Boilerplate

로블록스 스튜디오 수동 복붙을 끝내고, 프로 스튜디오와 동일한 **Git + Rojo + Wally + Rokit + Selene + StyLua + ProfileStore + Jecs** 환경으로 시작하기 위한 프로젝트 뼈대입니다.

## 1. 사전 준비 (최초 1회)
1. **VS Code** 설치 + 확장 프로그램 `Luau Language Server` 설치
2. **Rokit** 설치 ([https://github.com/rojo-rbx/rokit](https://github.com/rojo-rbx/rokit))
   - Windows (PowerShell): `irm https://raw.githubusercontent.com/rojo-rbx/rokit/main/scripts/install.ps1 | iex`
   - macOS / Linux: `curl -sSf https://raw.githubusercontent.com/rojo-rbx/rokit/main/scripts/install.sh | sh`
3. 로블록스 스튜디오에 **Rojo 플러그인** 설치 (Creator Store에서 `Rojo` 검색)

## 2. 1분 세팅 순서
압축을 푼 폴더(`ProjectOVERFLIP_Phase0`)를 VS Code에서 열고 터미널에 아래 명령어를 순서대로 입력합니다.

```bash
# 1) rokit.toml에 명시된 Rojo, Wally, Selene, StyLua, Lune 자동 설치
rokit install

# 2) Jecs ECS 패키지 설치 (Packages/ 폴더 생성)
wally install

# 3) ProfileStore 다운로드 (단일 파일)
# https://github.com/MadStudioRoblox/ProfileStore 에서 ProfileStore.luau를 받아
# src/server/Vendor/ProfileStore.luau 경로에 저장

# 4) 소스맵 생성 (VS Code Luau 자동완성 활성화)
rojo sourcemap default.project.json -o sourcemap.json

# 5) 실시간 동기화 서버 실행
rojo serve
```

## 3. 로블록스 스튜디오 연결
1. 로블록스 스튜디오에서 새 베이스플레이트를 엽니다.
2. 상단 `Plugins → Rojo → Connect`를 클릭합니다.
3. 이제 VS Code에서 코드를 저장할 때마다 스튜디오 안의 `ReplicatedStorage`, `ServerScriptService`, `StarterPlayerScripts`에 **실시간으로 자동 반영**됩니다.

## 4. 스튜디오 필수 엔진 속성 체크 (AAA 기준)
- `Lighting.LightingStyle` → **`Realistic`** (`PrioritizeLightingQuality = Enabled`)
- `Workspace.UseFixedSimulation` → **`true`**
- `Workspace.StreamingEnabled` → **`true`** (`StreamOutBehavior = Opportunistic`)
- `Workspace.SignalBehavior` → **`Deferred`**

## 5. 코드 품질 검사 명령어
```bash
stylua src/          # 코드 자동 포맷팅
selene src/          # 정적 린트 검사
```
