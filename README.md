# natural-korean

AI 코딩 에이전트가 자연스러운 한국어를 쓰게 만드는 규칙 문서입니다.

에이전트가 한국어를 내보내기 전에 따르는 규칙을 마크다운 여덟 장에 담았습니다. 사람이 나중에 고쳐 주는 교정 도구가 아니라, 애초에 어색한 문장이 나오지 않게 하는 예방 장치입니다. 도입은 `CORE.md` 한 줄을 프로젝트 지침에 걸어 두는 것으로 끝납니다.

## 문제

AI 에이전트가 내놓는 한국어에는 되풀이되는 버릇이 넷 있습니다.

- 영어 구문을 그대로 옮긴 문장
- 표준으로 굳지 않은 채 그때그때 지어낸 줄임말
- 뜻이 같은 한국어 낱말을 두고 발음만 적은 어휘
- 무분별하게 빠진 조사

넷이 한 문장에 몰리면 이런 글이 나옵니다. 아래 ❌ 줄은 나쁜 예를 보이려고 일부러 규칙을 어긴 자리입니다.

```
❌ 캐시 로직 리팩터링을 통해 응답 속도가 개선되어졌으며, 환변 로딩에 대한 체크도 진행되었음
✅ 캐시 로직을 정리해서 응답 속도가 빨라졌습니다. 환경 변수를 읽는 순서도 확인했습니다
```

`을 통해`와 `개선되어졌`은 영어 수동태와 이중 피동입니다. `환변`은 어디에도 없는 줄임말이고, `체크`는 '확인'이라는 낱말이 이미 자리 잡았는데도 발음만 옮긴 음차입니다. `캐시 로직 리팩터링`은 조사가 빠져 무엇이 무엇을 꾸미는지 두 갈래로 갈립니다.

취향 문제가 아닙니다. 국립국어원은 「한눈에 알아보는 공공언어 바로 쓰기」에서 조사와 어미를 지나치게 생략하지 말라고 못 박습니다. 외국어 번역투도 따로 조항으로 두었습니다. KatFishNet(ACL 2025)은 여기에 숫자를 붙였습니다. LLM이 쓴 한국어 문장은 61%에 쉼표가 있었고 사람이 쓴 문장은 26%였습니다. 쉼표 빈도 하나만으로 AI 문체를 가려내는 정확도가 AUC 94.88%에 이릅니다. 사람은 이 차이를 수치로 재지 못해도 읽으면서 느낍니다.

## 쓰는 법

규칙 문서를 프로젝트 안에 복사한 다음 지침 파일에서 `CORE.md`를 가리킵니다.

한 줄로 설치합니다. macOS와 Linux는 이렇게 씁니다.

```bash
mkdir -p .natural-korean && curl -sL https://github.com/altair823/natural-korean/archive/main.tar.gz | tar xz --strip-components=1 -C .natural-korean
```

Windows PowerShell은 이렇게 씁니다. `curl.exe`와 `tar`는 Windows 10부터 기본으로 들어 있습니다.

```powershell
curl.exe -sLo nk.tar.gz https://github.com/altair823/natural-korean/archive/main.tar.gz; mkdir .natural-korean -Force > $null; tar xzf nk.tar.gz --strip-components=1 -C .natural-korean; del nk.tar.gz
```

나중에 `git pull`로 갱신하려면 clone을 씁니다. 어느 플랫폼에서나 같습니다.

```bash
git clone --depth 1 https://github.com/altair823/natural-korean .natural-korean
```

위치는 어디든 됩니다. 아래 예시는 `.natural-korean/`에 두었다고 가정합니다.

그다음 `CLAUDE.md`나 `AGENTS.md`에 두 줄을 넣습니다.

```markdown
<!-- CLAUDE.md 또는 AGENTS.md -->
한국어로 쓸 때는 `.natural-korean/CORE.md`의 규칙을 따른다.
판단이 필요하면 같은 폴더의 `rules/`를 편다.
```

Claude Code라면 파일 참조 문법도 됩니다.

```markdown
한국어로 답할 때는 @.natural-korean/CORE.md 를 따른다.
```

에이전트는 평소 `CORE.md`만 읽고, 판단이 필요할 때 `rules/`를 찾아봅니다. `CORE.md`는 매 턴 컨텍스트에 들어가므로 100줄을 상한으로 둡니다.

형식은 플레인 마크다운입니다. 도구 전용 포맷을 쓰지 않아서 Claude Code뿐 아니라 Codex, Gemini, Cursor에도 같은 파일을 그대로 붙입니다.

## 문서 지도

| 문서 | 내용 |
|---|---|
| `CORE.md` | 항상 로드하는 압축 규칙 — 시작점 |
| `CHECKLIST.md` | 출력 직전 자가점검 다섯 단계 |
| `rules/sentence.md` | 문장 구조 번역투 20개 |
| `rules/particle.md` | 조사·어미·문체 9개 |
| `rules/word.md` | 어휘·음차·줄임말 8개 |
| `rules/texture.md` | 글의 결, 통계적 버릇 6개 |
| `rules/surface.md` | 표면별 제약 — 대화·커밋·코드·문서 |
| `rules/swap.md` | 기계적 치환표 부록 |

`rules/`의 항목은 모두 같은 다섯 필드를 씁니다. 신호, 나쁜 예, 좋은 예, 왜, 예외입니다.

`신호`가 이 스키마의 중심입니다. "능동태를 쓰세요" 같은 지시는 LLM이 자기 출력을 되짚어 확인할 방법이 없지만 "`-되어지`를 찾아라"는 문자열로 잡힙니다. `CHECKLIST.md`가 이 필드에서 나왔고, 나중에 린터를 붙인다면 여기가 곧 규칙 소스가 됩니다.

`예외`는 과교정을 막습니다. 예외가 없는 항목에도 `예외: 없음`을 적어 필드를 비우지 않습니다. 칸이 비어 있으면 LLM은 예외가 있을지 모른다고 짐작하며 규칙을 느슨하게 적용합니다.

증상은 두 티어로 나뉩니다. 뜻을 흐리는 Tier 1 스물한 개는 `CORE.md`에 이름과 신호가 오릅니다. 어색하지만 뜻은 통하는 Tier 2 스물두 개는 `rules/`에만 있습니다.

이 README도 `CHECKLIST.md`의 다섯 단계를 밟아 썼습니다. 자연스러운 한국어를 내세운 문서가 정작 어색하면 규칙을 믿을 이유가 없습니다.

## 하지 않는 것

기술 용어를 순화하지 않습니다. 커밋을 '넘김'으로, 브랜치를 '가지'로 바꾸지 않습니다. 고치려는 것은 문장 구조와 조사이지 용어가 아닙니다.

이 방침은 `rules/word.md`에 '과교정 금지'라는 이름의 규칙으로 들어가 있고 다른 모든 규칙보다 우선합니다. 금지 조항만 늘어놓으면 LLM은 교정 지시를 과잉 적용하는 쪽으로 쏠립니다. 명시적인 역방향 규칙이 있어야 균형이 잡힙니다.

린터와 CLI 도구, 영어판 문서는 1차 버전에서 뺐습니다. 수요를 보고 다시 판단합니다.

## korean-skills와 비교

[DaleSeo/korean-skills](https://github.com/DaleSeo/korean-skills)가 같은 문제를 다룹니다. 성격이 달라서 고르는 기준을 적어 둡니다.

| | korean-skills | natural-korean |
|---|---|---|
| 작동 시점 | 사후 교정 — 쓰인 글을 검사하고 다시 씀 | 사전 예방 — 쓰기 전에 따르는 규칙 |
| 로드 시점 | 조건부 — 호출·감지 시 | 상시 — 매 턴 컨텍스트 |
| 배포 형식 | Agent Skills (SKILL.md) | 플레인 마크다운 |
| 분류 축 | 텍스트 일반 | 표면별 (대화·커밋·코드·문서) |
| 과교정 | 다루지 않음 | 역방향 규칙으로 명시 |

비교는 2026년 7월 기준입니다.

둘은 대체 관계가 아닙니다. 예방 규칙을 걸어 두고도 남는 문제는 사후 교정기가 잡습니다. 규칙 문서를 늘 걸어 두고 중요한 글만 korean-skills로 한 번 더 훑는 조합이 자연스럽습니다.

## 규칙의 근거

규칙은 아래 자료에서 왔습니다. 근거를 못 댄 항목도 있고 그런 것은 경험칙입니다.

근거를 `rules/` 안에는 적지 않았습니다. AI가 읽는 파일이라 출처는 행동을 바꾸지 않고 토큰만 씁니다. 사람이 확인할 자리는 여기입니다.

- [국립국어원, 「한눈에 알아보는 공공언어 바로 쓰기」(개정판, 2022)](https://www.korean.go.kr/front/etcData/etcDataView.do?mn_id=208&etc_seq=699) — 조사 생략 금지, 외국어 번역투 삼가기, 어려운 한자어 조항
- [김순영(2012), 「영한 번역에 나타난 번역투 문장」, 『새국어생활』 22(1)](https://www.korean.go.kr/nkview/nklife/2012_1/22_0105.pdf) — 구문·굴절·전치사구 번역투 분류
- [Park et al.(2025), KatFishNet: Detecting LLM-Generated Korean Text through Linguistic Feature Analysis, ACL 2025](https://aclanthology.org/2025.acl-long.1030/) — 쉼표 빈도 AUC 94.88%(에세이), 품사 다양성 AUC 82.99%(에세이)
- [Microsoft Korean Localization Style Guide](https://download.microsoft.com/download/5/b/6/5b62389f-4e3b-4c77-bc18-94efba2fa7bb/kor-kor-StyleGuide.pdf) — 받침에 따른 조사 선택, 대명사 생략
- [DaleSeo/korean-skills](https://github.com/DaleSeo/korean-skills) — 선행 프로젝트
- [번역체 문장/영어](https://namu.wiki/w/%EB%B2%88%EC%97%AD%EC%B2%B4%20%EB%AC%B8%EC%9E%A5/%EC%98%81%EC%96%B4) · [번역체 문장/일본어](https://namu.wiki/w/%EB%B2%88%EC%97%AD%EC%B2%B4%20%EB%AC%B8%EC%9E%A5/%EC%9D%BC%EB%B3%B8%EC%96%B4) — 나무위키

국립국어원 자료는 인용만 했습니다. 예문을 통째로 옮기지 않고 짧은 인용과 자체 예문을 함께 씁니다. [toss/technical-writing](https://github.com/toss/technical-writing)은 CC BY-NC-SA 4.0이라 내용을 가져오지 않았고 링크로만 적어 둡니다.

## 라이선스

MIT입니다. 규칙 문서를 각자 프로젝트에 복사해 쓰라고 만든 것이라 제약을 두지 않았습니다.
