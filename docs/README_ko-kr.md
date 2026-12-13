# codex-delegate

[![Release](https://img.shields.io/github/v/release/starpia-forge/codex-delegate?filter=v*&sort=semver)](https://github.com/starpia-forge/codex-delegate/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](../LICENSE)

[English](../README.md) | **한국어**

## 개요

codex-delegate는 [Matt Pocock의 스킬](https://github.com/mattpocock/skills) 워크플로우를 그대로 유지하면서, 각 에이전트에게 가장 잘하는 일을 맡깁니다. Claude가 리더로서 사용자와 대화하고, 스펙과 티켓을 작성하고, 모든 결과를 검증합니다. Codex 워커는 조사, 리뷰, 구현을 맡습니다.

업스트림 스킬은 그대로 가져오고, 다섯 개의 워크플로우 진입점과 `code-review`만 Codex에 위임하도록 패치합니다.

> mattpocock/skills의 **비공식** 확장이며, 원작자와 관련이 없고 원작자의 보증을 받지 않았습니다.

## 설치

Node.js 18.18 이상, git, Codex CLI 0.177.1 이상(`npm i -g @openai/codex` 후 `codex login`)이 필요합니다. 비평과 컴퓨터 사용 역할은 `gpt-6.3-astra`로 실행되는데, OpenAI가 이 모델을 계정별로 순차 배포하고 있습니다. `doctor`가 모델이 없다고 알리면 Codex CLI를 업데이트한 뒤 Codex를 한 번 실행해(예: `codex exec --skip-git-repo-check "Reply OK"`) 모델 목록을 새로 받고, `doctor`를 다시 실행하세요. 그래도 모델이 없다면 아직 계정에 배포되지 않은 것이니 `~/.codex-delegate/roles.json`에서 두 역할의 모델을 바꾸세요.

```sh
# 설치 (최신 버전, 또는 태그 고정)
npx github:starpia-forge/codex-delegate install
npx github:starpia-forge/codex-delegate#vX.Y.Z install

# 조사와 리뷰만 위임하고, Claude가 tdd로 구현
npx github:starpia-forge/codex-delegate install --mode minimum

# 사용자 폴더 대신 현재 프로젝트에 설치
npx github:starpia-forge/codex-delegate install --scope project

# 업데이트: install을 다시 실행

# 설정 점검, 설치된 스킬 목록
npx github:starpia-forge/codex-delegate doctor
npx github:starpia-forge/codex-delegate list

# 제거
npx github:starpia-forge/codex-delegate uninstall
```

설치 후 Claude Code와 Codex를 재시작하세요. 이 도구가 설치한 스킬만 건드리며, 같은 이름의 기존 스킬이 있으면 `--force`를 주지 않는 한 설치를 중단합니다. Windows에서 PowerShell이 `npx`를 막으면 `npx.cmd`를 사용하세요.

`--mode standard|minimum`은 에이전트 선택에 Claude Code가 포함된 `install`에서 위임 모드를 지정합니다. 새 설치는 전체 스킬을 설치하는 `standard`가 기본값입니다. 일반 `install`은 해당 범위에 기록된 모드를 유지하며, 모드 기록이 없는 이전 설치는 `standard`로 취급합니다. Minimum은 `codex-implement`와 `codex-computer-use`를 설치하지 않습니다. `list`는 모드를 표시하고, `doctor`는 설치된 각 범위의 모드를 표시하며 사용하는 역할을 점검합니다.

## 펫

<p align="center"><img src="images/pets.png" alt="기본 펫 다섯: momo, mikan, sion, shamiko, lico"></p>

Claude 세션과 Codex 워커마다 귀여운 데스크톱 펫이 하나씩 생깁니다. 작업 표시줄 바로 위에 앉아 담당 에이전트의 상태(`running`, `waiting`, `review`, `failed`)를 보여 주고, 워커는 시작할 때와 결과를 보고할 때 리더에게 인사합니다. 클릭은 펫을 그대로 통과합니다.

```sh
npx github:starpia-forge/codex-delegate install --with-pet      # 켜기
npx github:starpia-forge/codex-delegate install --without-pet   # 끄기 (스킬은 유지)
```

Windows 전용이며 WebView2 Runtime이 필요합니다. 켜거나 끈 뒤에는 Claude Code를 재시작하세요. 크기와 사용자 펫은 `~/.codex-delegate/pet.json`에서 설정합니다. 자세한 내용은 [pet/README.md](../pet/README.md)를 참고하세요.

펫은 설치한 버전의 Release에서 내려받으며, 해당 Release의 `.sha256` 파일로 검증합니다.
새 버전이 공개된 직후에는 펫을 켠 상태의 설치(일반 `install` 포함)가 잠시
Release가 없다는 안내와 함께 중단될 수 있습니다. 잠시 후 다시 시도하거나
Release 태그를 지정해 설치하세요.

> I Love まちカドまぞく

## 워크플로우

`/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` (또는 `/implement-spec`). 명령과 규율은 업스트림과 같고, 위임은 각 단계 안에서 일어납니다.

Minimum 모드는 구현(`implementer`) 역할과 컴퓨터 사용(`computer-user`) 역할을 사용하지 않습니다. 리더와 각 `/implement-spec` 구현 서브에이전트가 `tdd`로 티켓을 직접 구현하며, 컴퓨터 사용은 Claude 자신의 도구로 수행합니다. 조사와 리뷰 위임은 standard와 같습니다.

| 역할 | 모델 | 강점 | 약점 | 이 역할을 맡긴 이유 |
|---|---|---|---|---|
| 리더 | Claude Opus 5.5 | 사용자 의도 파악, 코드 분석, 설계 | 웹 검색 | 리더만 사용자와 대화하므로 의도가 흐려지지 않습니다. 스펙과 티켓을 쓰고, 워커에게 지시하고, 결과를 검증합니다 |
| 조사 | GPT 6 Luna | 저렴함, Codex의 강력한 웹 검색 | 낮은 지능 | 출처가 있는 답으로 외부 질문에 답해 리더의 약점을 보완합니다 |
| 비평 | GPT 6.3 Astra | 날카로운 비평가이자 코드 리뷰어 | 높은 비용 | 스펙과 티켓을 게시 전에 공격하고, Claude와 함께 코드를 리뷰합니다 |
| 구현 | GPT 6.1 Sol | 비용 대비 구현 품질 | 의도를 오해함, 작업을 너무 일찍 완료로 표시함 | 자체 완결된 지시를 받아 티켓 하나씩 테스트 우선으로 구현합니다. **샌드박스와 승인 없이** 실행되며, 리더가 테스트를 다시 돌려 모든 기준을 확인합니다 |
| 컴퓨터 사용 | GPT 6.3 Astra | 데스크톱 앱 조작에 강함 | 높은 비용 | 리더 대신 네이티브 앱을 조작합니다. **샌드박스와 승인 없이** 실행되며, Codex 데스크톱 앱이 실행 중이어야 합니다 |

구현 워커는 모든 플랫폼에서 기본적으로 샌드박스와 승인 없이 실행됩니다. 워커는 작업 디렉터리 밖에 파일을 쓰고, 네트워크에 접근하고, 사용자의 자격 증명을 사용할 수 있습니다. 지시문으로 범위를 제한하고 리더가 `HEAD`와 브랜치가 바뀌지 않았는지 확인하지만, 이 확인이 샌드박스의 경계를 강제하지는 않습니다. 재정의 설정에 `sandbox`를 지정해도 우회가 꺼지지만, `dangerouslyBypassApprovalsAndSandbox`도 함께 지정하면 그 값을 따릅니다. 우회를 끄고 `workspace-write`로 되돌리려면 `~/.codex-delegate/roles.json`에 다음 설정을 추가하세요:

```json
{
  "implementer": {
    "dangerouslyBypassApprovalsAndSandbox": false
  }
}
```

컴퓨터 사용은 컴퓨터 사용 역할(`computer-user`, `"computerUse": true`)만 할 수 있습니다. 나머지 역할은 해당 실행에 한해 컴퓨터 사용을 끈 채 Codex를 시작합니다. 두 Computer Use 플러그인을 끄고, Codex가 데스크톱 앱의 `node_repl` MCP 서버가 정의되어 있다고 알려 주면 그 서버도 끕니다. 그래서 이 역할들은 브라우저와 Chrome 플러그인의 `node_repl` 경로도 쓸 수 없습니다. 플러그인 목록에는 그대로 남습니다. `config.toml`은 수정하지 않습니다. 러너의 시작 줄에 `computer-use=on` 또는 `computer-use=off`가 표시됩니다. 다른 역할에서 컴퓨터 사용을 켜려면 두 워커가 한 데스크톱을 동시에 조작하지 않도록 `exclusive`도 함께 지정하세요. `exclusive` 없이 `computerUse`만 켜거나, `true`나 `false`가 아닌 값을 넣으면 러너가 실행을 거부합니다:

```json
{
  "researcher": {
    "computerUse": true,
    "exclusive": true
  }
}
```

워커의 "완료"는 사실이 아니라 주장입니다. 리더는 커밋 전에 diff와 테스트를 직접 확인합니다. `code-review`는 모든 축을 Claude와 Codex가 각각 한 번씩 리뷰하므로, 한 모델이 놓친 것을 다른 모델이 잡아냅니다. 역할별 모델은 `~/.codex-delegate/roles.json`에서 바꿀 수 있습니다.

워커는 git 저장소 안뿐 아니라 어느 디렉터리에서나 실행됩니다. 러너가 Codex에 `--skip-git-repo-check`를 넘기므로 다른 버전 관리 시스템이나 일반 폴더에서도 동작합니다. 다만 `/implement`, `/implement-spec`, `/code-review`는 리더가 git으로 워커의 변경을 확인하므로 여전히 git 저장소가 필요합니다.

## 라이선스

[MIT](../LICENSE). 함께 포함된 업스트림 스킬(mattpocock/skills)도 MIT 라이선스이며, [`skills/THIRD_PARTY_LICENSE-mattpocock-skills`](../skills/THIRD_PARTY_LICENSE-mattpocock-skills)를 참고하세요.
