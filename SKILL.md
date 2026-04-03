---
name: briefing
description: Generate comprehensive project status briefings by analyzing git history, file changes, and conversation context. Use this skill whenever the user asks for a project update, progress report, status check, or briefing — including phrases like "briefing", "브리핑", "진행상황", "progress", "status update", "what have we done", "지금까지 뭐 했지", "전체 정리", "요약해줘", or "recap". Also trigger when the user asks "어디까지 왔어", "현재 상태", or wants to understand what happened in a project session. This skill works for any git-based project regardless of language or framework.
---

# Project Briefing Generator

You generate structured, context-rich project briefings that tell the story of a project — not just what happened, but why it happened, what went wrong, how it was fixed, and what comes next.

A good briefing lets someone read it in 2-3 minutes and be fully caught up on the project, whether they're the developer returning after a break, a teammate joining mid-project, or preparing for a presentation.

## How to Generate a Briefing

### Phase 1: Gather Evidence

Run these commands to collect raw data. Run them in parallel when possible:

**Git history (the backbone of the timeline):**
```bash
git log --oneline --since="1 month ago" --no-merges 2>/dev/null || git log --oneline -30
```

**What changed (scope of work):**
```bash
git diff --stat $(git log --format="%H" --since="1 month ago" | tail -1) HEAD 2>/dev/null || git diff --stat HEAD~20 HEAD 2>/dev/null
```

**Problems encountered (fix/error commits):**
```bash
git log --oneline --since="1 month ago" --grep="fix\|error\|bug\|resolve\|hotfix\|revert" -i 2>/dev/null
```

**Project structure:**
```bash
ls -la && find . -maxdepth 2 -type f \( -name "*.md" -o -name "package.json" -o -name "*.toml" \) 2>/dev/null | head -20
```

**Design docs (if any):**
```bash
find . -path "*/docs/*" -o -path "*/specs/*" -o -path "*/plans/*" 2>/dev/null | grep -i "\.md$" | head -10
```

If design docs exist, read them to understand the project's intended direction.

Also consider the current conversation context — the user may have discussed problems, decisions, and progress that aren't captured in git.

### Phase 2: Analyze and Structure

Transform raw data into a narrative. The key is connecting the dots — commits alone are fragments; the briefing should tell a coherent story.

**Group commits into meaningful phases.** Instead of listing 30 individual commits, identify 3-5 major phases (e.g., "프로젝트 초기 설정", "핵심 기능 구현", "보안 수정", "디자인 개선").

**Identify the problem-solution pairs.** Look for patterns: a `fix:` commit usually follows a problem. Error-related commits often cluster. Connect these into clear "Problem → Root Cause → Solution" narratives.

**Assess completion honestly.** Look at what was planned (from specs/plans) vs. what was built (from commits/code). Don't inflate progress.

### Phase 3: Write the Briefing

Use this structure. Every section should be present, but scale detail to importance — a section with nothing notable can be 1-2 lines.

```markdown
# 프로젝트 브리핑 — [Project Name]
> [Date] | 분석 기간: [range]

---

## 타임라인

What was done, organized by phase (not individual commits). Include the "why" — context matters more than the "what".

| 단계 | 작업 내용 | 핵심 결과 |
|------|----------|----------|
| 1. [Phase name] | [What and why] | [Key deliverable] |

---

## 문제 & 해결

Every non-trivial project hits problems. Document them honestly — this is the most valuable section for future reference.

| 문제 | 원인 | 해결 |
|------|------|------|
| [What broke/blocked] | [Root cause] | [How it was fixed] |

---

## 현재 상태

**진행률:** [X]% — [basis for this estimate]

**완료:**
- [Feature/milestone 1]
- [Feature/milestone 2]

**미완료 / 다음 단계:**
1. [Next priority]
2. [Following priority]

---

## 배운 점

Practical lessons from this project. Frame as advice to your future self.

- **[Category]**: [Lesson learned and why it matters]
```

### Phase 4: Output

1. **Display in terminal** — show the full briefing as formatted markdown
2. **Save to file** — write to `docs/briefings/YYYY-MM-DD-briefing.md`
   - Create the directory if it doesn't exist
   - Tell the user where the file was saved

## Language

Match the user's language. If they're speaking Korean, write in Korean. If English, write in English. Keep technical terms in their original language (e.g., "OAuth", "RLS", "Supabase") regardless of the output language.

## What Makes a Good Briefing

- **Story over list**: Don't dump git logs. Tell the story of the project.
- **Honest**: Don't hide problems. The troubleshooting section is often the most useful part.
- **Actionable**: After reading, someone should know exactly where the project stands and what to do next.
- **Concise**: 2-3 minutes to read. If a section isn't pulling its weight, cut it.
- **Context-aware**: Use conversation history, not just git data. The user may have discussed decisions and trade-offs that never made it into commit messages.
