# clauder

**Claude Code를 쓰면서 생기는 잔일을 대신해 주는 플러그인 여섯 개를 모았습니다.** 하나가 한 가지 일을 하고, 필요한 것만 골라 설치할 수 있습니다.

[English README](README.md)

![내 Claude Code를 가운데 두고 nod는 휴대폰, tendr는 다른 세션, peer는 Gemini, scribe는 노트, lore는 지난 대화, kakaotalk은 맥 카카오톡을 잇는 그림](docs/how-ko.png)

| 플러그인 | 해 주는 일 | 동작 방식 | 되는 곳 |
|---|---|---|---|
| [**nod**](https://github.com/hyunjae-labs/nod/blob/main/README.ko.md) | Claude가 로그인, 인증번호, 보안문자에서 막히면 그 브라우저 탭을 링크로 휴대폰에 넘깁니다. 휴대폰에서 그 단계만 하면 이어서 일합니다. | 크롬 확장 + CDP로 화면과 입력을 주고받고, 휴대폰과는 AES-GCM으로 암호화 | macOS, Windows, 리눅스 |
| [**tendr**](https://github.com/hyunjae-labs/tendr/blob/main/README.ko.md) | 다른 Claude Code 세션을 열고, 같은 대화 그대로 새 버전으로 재시작하고, 재부팅 뒤 되살립니다. | 프로세스 정보로 세션을 찾고, 유휴를 확인한 뒤 `SIGTERM`과 `claude --resume`으로 재시작 | macOS, 리눅스 |
| [**peer**](https://github.com/hyunjae-labs/peer/blob/main/README.ko.md) | Gemini에게 일을 맡기고, 권한 요청이나 질문이 오면 Claude가 답합니다. Gemini가 멈추면 peer가 한 번 다시 시작하고, 또 멈추면 Claude에게 알립니다. | Antigravity CLI와 ACP(JSON-RPC)로 통신 | macOS, 리눅스 |
| [**scribe**](https://github.com/hyunjae-labs/scribe/blob/main/README.ko.md) | 대화에서 배운 것을 골라 메모리와 노트에 적고, 틀린 기록은 고칩니다. | 훅이 띄운 `claude -p`가 뽑고, Python이 인용을 검증한 뒤 기록 | macOS, Windows, 리눅스 |
| [**lore**](https://github.com/hyunjae-labs/lore/blob/main/README.ko.md) | Claude Code, Codex, Antigravity와 나눈 지난 대화를 찾습니다. 모두 내 컴퓨터 안에서 합니다. | MCP 서버. 벡터 검색(sqlite-vec)과 BM25(FTS5)를 RRF로 합침 | Node.js 20 이상 (macOS에서 확인) |
| [**kakaotalk**](https://github.com/hyunjae-labs/kakaotalk/blob/main/README.ko.md) | 맥 카카오톡에서 대화, 사진, 파일을 찾고, 메시지를 보냅니다. 원하면 없어지기 전에 내 맥에 챙겨 둡니다. 카카오가 만든 것이 아닙니다. | 맥에 저장된 대화의 사본을 읽어 찾고, 보낼 때만 카카오톡 창을 다룸 | macOS 13 이상 |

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
/plugin install kakaotalk@clauder
```

마지막에 `/reload-plugins`를 실행합니다. Claude에게 "hyunjae-labs/clauder 추가하고 nod 설치해 줘"라고 말해도 됩니다.

필요한 프로그램과 쓰는 법은 위 표에 연결된 각 플러그인의 README에 있습니다.

## 무엇부터 쓸까

- 휴대폰으로 일하거나, 외출한 동안 Claude를 돌려 둔다면: **nod**, 그다음 **tendr**
- Claude가 같은 실수를 되풀이하거나 같은 설명을 자꾸 하게 된다면: **scribe**
- "지난달에 얘기했는데 어디였지?" 싶을 때가 많다면: **lore**
- 다른 모델의 의견도 듣고 싶다면: **peer**
- 카톡에서 뭔가 찾느라 한참 올라가 본 적이 있다면: **kakaotalk**

scribe와 lore는 같이 쓰면 좋습니다. scribe는 짧은 규칙을 남기고, lore는 그 규칙이 나온 대화 전체를 찾아 줍니다.

## 업데이트와 삭제

```
/plugin marketplace update clauder
/plugin update nod@clauder
/plugin uninstall nod@clauder
```

여섯 개 모두 무료이고 오픈소스(MIT)입니다.
