# 🍜 mukbang-skills

**[한국어](#한국어) | [English](#english)**

---

## 한국어

먹방 숏폼(인스타 릴스 · 유튜브 쇼츠)을 **기획 → 촬영 → 편집 → 업로드**까지 돕는 Claude Code 스킬 모음입니다.
실제 먹방 스튜디오 운영 중에 쓰는 작업 흐름을 스킬로 정리했습니다.

### 스킬 목록

| 스킬 | 하는 일 | 입력 | 결과 |
|---|---|---|---|
| [`mukbang-reel-planner`](skills/mukbang-reel-planner/SKILL.md) | 인기 먹방 숏폼을 참고해 새 기획안 작성 | 참고 영상 캡처·설명 또는 주제 | 훅 3안, 촬영 컷리스트, 체크리스트 (10분 안에 검토 가능) |
| [`mukbang-shorts-edit`](skills/mukbang-shorts-edit/SKILL.md) | 촬영 원본을 쇼츠 스타일로 자동 컷편집 | 원본 영상 파일 (내 PC) | 1080x1920 점프컷 편집본 (원본화질) |
| [`mukbang-caption-writer`](skills/mukbang-caption-writer/SKILL.md) | 업로드용 문구 작성 | 기획안 또는 영상 요약 | 캡션 3안, 해시태그, 화면 텍스트, 고정 댓글 |

### 작업 흐름

```
참고 영상 수집 ──▶ mukbang-reel-planner ──▶ 촬영 ──▶ mukbang-shorts-edit ──▶ mukbang-caption-writer ──▶ 업로드
                   (기획안)                         (편집본)                  (캡션·해시태그)
```

### 설치

Claude Code에서 쓰려면 `skills` 폴더 안의 스킬 폴더를 Claude Code 스킬 폴더로 복사합니다.

**내 컴퓨터 전체에서 쓰기**
```bash
git clone https://github.com/godqhrrudals-bit/mukbang-skills.git
# macOS / Linux
cp -r mukbang-skills/skills/* ~/.claude/skills/
# Windows (PowerShell)
Copy-Item -Recurse mukbang-skills\skills\* $HOME\.claude\skills\
```

**특정 프로젝트에서만 쓰기**: 프로젝트 폴더의 `.claude/skills/` 안에 복사합니다.

### 사용 예시

```
> 이 릴스 캡처 참고해서 아이 먹방 기획안 만들어줘
> D:\촬영원본\1204\분식집 영상 쇼츠로 편집해줘
> 방금 기획안으로 인스타 캡션 써줘
```

더 자세한 예시는 [`examples/`](examples/) 폴더를 보세요.

### 필요한 것

- [Claude Code](https://claude.com/claude-code)
- `mukbang-shorts-edit`만 추가로: Windows PC, ffmpeg, Python 3.10+ (스킬이 처음 실행할 때 설치를 안내합니다. NVIDIA 그래픽카드가 있으면 훨씬 빠릅니다)

### 내 스타일로 바꾸기

- 편집 스타일(길이, 자막 여부, 색감): `mukbang-shorts-edit/SKILL.md`의 **기본 스타일** 부분
- 계정 이름, 예약 방법, 지역 태그: `mukbang-caption-writer/SKILL.md`의 **채널 설정** 부분
- 훅 유형 추가: `mukbang-reel-planner/references/hook-patterns.md`

### 라이선스

MIT


---

## English

Claude Code skills that help with mukbang (eating show) short-form videos — Instagram Reels and YouTube Shorts — from **planning → shooting → editing → posting**.
They come from the real day-to-day workflow of a mukbang video studio in Daegu, Korea.

> The skills are written in Korean and produce Korean output by default. Ask Claude to answer in English and they work the same way.

### Skills

| Skill | What it does | Input | Output |
|---|---|---|---|
| [`mukbang-reel-planner`](skills/mukbang-reel-planner/SKILL.md) | Plans a new short based on popular mukbang reels | Screenshots/description of reference reels, or a topic | 3 hook options, shot list, pre-shoot checklist (reviewable in 10 minutes) |
| [`mukbang-shorts-edit`](skills/mukbang-shorts-edit/SKILL.md) | Auto cut-edits raw footage into Shorts style | Original video file on your PC | 1080x1920 jump-cut edit at original quality |
| [`mukbang-caption-writer`](skills/mukbang-caption-writer/SKILL.md) | Writes upload copy | Plan or short summary of the video | 3 caption options, hashtags, on-screen text, pinned comment |

### Workflow

```
Collect references ──▶ mukbang-reel-planner ──▶ Shoot ──▶ mukbang-shorts-edit ──▶ mukbang-caption-writer ──▶ Post
                       (plan)                            (edited video)           (captions & hashtags)
```

### Install

Copy the skill folders into your Claude Code skills folder.

```bash
git clone https://github.com/godqhrrudals-bit/mukbang-skills.git
# macOS / Linux
cp -r mukbang-skills/skills/* ~/.claude/skills/
# Windows (PowerShell)
Copy-Item -Recurse mukbang-skills\skills\* $HOME\.claude\skills\
```

To use them in one project only, copy them into that project's `.claude/skills/` folder.

### Example prompts

```
> Use this reel screenshot as a reference and plan a kids' mukbang short
> Edit D:\footage\1204\snack-bar into a Short
> Write Instagram captions for the plan above
```

See [`examples/`](examples/) for a full sample plan.

### Requirements

- [Claude Code](https://claude.com/claude-code)
- For `mukbang-shorts-edit` only: a Windows PC, ffmpeg, Python 3.10+ (the skill walks you through setup on first run; an NVIDIA GPU makes it much faster)

### Customize

- Editing style (length, subtitles, color): the **기본 스타일 (default style)** section of `mukbang-shorts-edit/SKILL.md`
- Account name, booking method, local hashtags: the **채널 설정 (channel settings)** section of `mukbang-caption-writer/SKILL.md`
- Add hook types: `mukbang-reel-planner/references/hook-patterns.md`

### License

MIT
