# clauder

**Claude Code를 쓰면서 생기는 잔일을 대신해 주는 플러그인 다섯 개를 모았습니다.** 하나가 한 가지 일을 하고, 필요한 것만 골라 설치할 수 있습니다.

[English README](README.md)

![내 Claude Code를 가운데 두고 nod는 휴대폰, tendr는 다른 세션, peer는 Gemini, scribe는 노트, lore는 지난 대화를 잇는 그림](docs/how-ko.png)

| 플러그인 | 해 주는 일 | 되는 곳 |
|---|---|---|
| [**nod**](https://github.com/hyunjae-labs/nod/blob/main/README.ko.md) | 밖에 있는데 Claude가 로그인, 인증번호, 보안문자에서 막히면 링크를 보냅니다. 휴대폰으로 그 한 단계만 해 주면 이어서 일합니다. | macOS, Windows, 리눅스 |
| [**tendr**](https://github.com/hyunjae-labs/tendr/blob/main/README.ko.md) | Claude가 다른 Claude Code 세션을 돌봅니다. 새로 열고, 같은 대화 그대로 새 버전으로 껐다 켜고, 끊긴 원격 연결을 다시 붙입니다. | macOS, 리눅스 |
| [**peer**](https://github.com/hyunjae-labs/peer/blob/main/README.ko.md) | Claude가 Gemini에게 일을 맡기고, 무엇을 하는지, 무엇을 묻는지, 어디서 막혔는지 늘 압니다. | macOS, 리눅스 |
| [**scribe**](https://github.com/hyunjae-labs/scribe/blob/main/README.ko.md) | 세션에서 배운 것을 다음 세션이 찾을 수 있는 곳에 적어 두고, 틀린 기록은 고칩니다. | macOS, Windows, 리눅스 |
| [**lore**](https://github.com/hyunjae-labs/lore/blob/main/README.ko.md) | Claude Code, Codex, Antigravity와 나눈 지난 대화를 뜻과 낱말로 찾습니다. 모두 내 컴퓨터 안에서 합니다. | Node.js 20 이상 (macOS에서 확인) |

## 설치

Claude Code에서 이 모음을 한 번 추가합니다.

```
/plugin marketplace add hyunjae-labs/clauder
```

그다음 원하는 것만 설치합니다.

```
/plugin install nod@clauder
/plugin install tendr@clauder
/plugin install peer@clauder
/plugin install scribe@clauder
/plugin install lore@clauder
```

마지막에 `/reload-plugins`를 실행합니다. Claude에게 "hyunjae-labs/clauder 추가하고 nod 설치해 줘"라고 말해도 됩니다.

필요한 프로그램과 쓰는 법은 위 표에 연결된 각 플러그인의 README에 있습니다.

## 무엇부터 쓸까

- 휴대폰으로 일하거나, 외출한 동안 Claude를 돌려 둔다면: **nod**, 그다음 **tendr**
- Claude가 같은 실수를 되풀이하거나 같은 설명을 자꾸 하게 된다면: **scribe**
- "지난달에 얘기했는데 어디였지?" 싶을 때가 많다면: **lore**
- 다른 모델의 의견도 듣고 싶다면: **peer**

scribe와 lore는 같이 쓰면 좋습니다. scribe는 짧은 규칙을 남기고, lore는 그 규칙이 나온 대화 전체를 찾아 줍니다.

## 업데이트와 삭제

```
/plugin marketplace update clauder
/plugin update nod@clauder
/plugin uninstall nod@clauder
```

다섯 개 모두 무료이고 오픈소스(MIT)입니다.
