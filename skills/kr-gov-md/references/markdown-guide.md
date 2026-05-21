# 한국 공공기관 문서 → Markdown 변환 가이드

공공기관 문서 각 요소를 Markdown으로 표현하는 패턴 모음.

---

## 1. 전체 문서 뼈대

```markdown
# [연도] [문서 제목]

> '[연도].[월].[일].([요일]), [부서명] [담당자]([☎연락처])

---

## 1. [섹션 제목]

### □ [소제목]

- **(키워드)** 내용 (명사형)
  - 세부 내용
  - A(특성) ☞ B(특성)

> ※ 예1) '[연도]년 [현재] ☞ '[연도]년 [목표]

| 구분 | 항목A | 항목B |
|------|------|------|
| 내용 | 내용 | 내용 |

---

## 2. [섹션 제목]
...
```

---

## 2. 요소별 상세 패턴

### 섹션 헤더
```markdown
---

## N. 섹션 제목
```
- `---` 구분선으로 섹션 경계 표시
- H2(`##`) + 번호 + 제목

### □ 소제목
```markdown
### □ 소제목명

### □ 소제목명   *우측 부가설명
```
- H3(`###`)로 처리
- 우측 보조 주석은 이탤릭 `*텍스트*` 또는 일반 텍스트로 병기

### 항목 계층
```markdown
- **(키워드)** 핵심 내용 (명사형)
  - 세부 내용
  - **현재 상태**(특성) ☞ **목표 상태**(특성)
    - 세세 항목
```
- 1레벨 항목: `-` (일반 Markdown 불릿)
- 키워드 괄호: `**(키워드)**` 굵게
- - 항목: 2칸 들여쓰기 후 `-`
- · 항목: 4칸 들여쓰기 후 `-`

### ※ 박스 (blockquote)
```markdown
> ※ 단일 참고사항

> ※ 예1) '[연도]년 [현재 상황] ☞ '[연도]년 [목표 상황] ([방향])
> ※ 예2) ...
> ※ 예3) ...
```
- `>` blockquote로 시각적 박스 효과
- 여러 줄은 각 줄에 `>` 반복

### 표
```markdown
| 구분 | 항목A | 항목B | 항목C |
|------|------|------|------|
| 내용 | 내용 | 내용 | **강조** |
| 내용 | 내용 | 내용 | 내용 |
```
- 헤더 행 뒤 `|---|` 구분선 필수
- 강조 셀: `**텍스트**`
- 표 위에 단위 안내: `*(단위: 백만원)*`

### 각주
```markdown
*각주 내용 (별표 직후 공백 없음)*
```

---

## 3. Python 생성 패턴

```python
# 헬퍼 함수들

def section(num, title):
    return f"\n---\n\n## {num}. {title}\n"

def subtitle(text, note=""):
    note_str = f"   *{note}*" if note else ""
    return f"\n### □ {text}{note_str}\n"

def bullet(segments, level=1):
    indent = "  " * (level - 1)
    bullet_char = ""  # Markdown은 - 만 사용
    if isinstance(segments, str):
        return f"{indent}- {bullet_char}{segments}"
    parts = f"{indent}- {bullet_char}"
    for s in segments:
        text = s["text"]
        if s.get("bold"):
            stripped = text.rstrip()
            trail = text[len(stripped):]
            text = f"**{stripped}**{trail}"
        parts += text
    return parts

def note_box(lines):
    return "\n".join(f"> ※ {line}" for line in lines)

def table(headers, rows):
    header_row = "| " + " | ".join(headers) + " |"
    separator  = "| " + " | ".join("---" for _ in headers) + " |"
    data_rows  = [
        "| " + " | ".join(
            f"**{c}**" if isinstance(c, dict) and c.get("bold") else
            str(c.get("text", "") if isinstance(c, dict) else c)
            for c in row
        ) + " |"
        for row in rows
    ]
    return "\n".join([header_row, separator] + data_rows)

def empty():
    return ""

# 문서 생성
lines = []
lines.append("# 2026년 [문서 제목]\n")
lines.append("> '26.5.21.(목), [부서명] [담당자]\n")
lines.append(section(1, "섹션 제목"))
lines.append(subtitle("소제목"))
lines.append(bullet([{"text":"(키워드) ","bold":True},{"text":"내용"}]))
lines.append(bullet("세부 내용", level=2))
lines.append("")
lines.append(note_box(["예1) '26년 현재 ☞ '27년 목표"]))
lines.append("")
lines.append(table(
    ["구분", "항목A", "항목B"],
    [["내용1", "값A", "값B"], ["내용2", "값C", "값D"]]
))

content = "\n".join(lines)
with open("/mnt/user-data/outputs/문서명.md", "w", encoding="utf-8") as f:
    f.write(content)
```

---

## 4. 표현 한계 및 대응

| DOCX 요소 | Markdown 대응 |
|----------|--------------|
| 올리브 섹션 박스 색상 | `---` 구분선 + `##` 굵게로 대체 |
| 파랑 강조 텍스트 | `**굵게**` 로 대체 |
| 셀 배경색 | 미지원 (내용으로 구분) |
| 행 병합(rowspan) | 미지원 (셀 반복 또는 통합 표현) |
| 페이지 번호 | 미적용 |
