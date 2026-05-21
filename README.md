# kr-gov-skills

> 한국 공공기관 업무 문서 형식으로 문서를 생성하는 Claude 스킬 모음

공공기관(정부·지자체·진흥원 등)이 사용하는 정형화된 문서의 **포맷**과 **문체**를 학습하여,
어떤 주제의 내용이든 공공기관 문서 형식으로 변환·생성합니다.

---

## 스크린샷

### kr-gov-md — Markdown 출력


| Sample_1                                    |
|-----------------------------------|
| ![korean-gov-md 결과물](./screenshots/md_1.png)|

### korean-gov-doc — DOCX 출력

|Sample_1|Sample_2|
|----|----|
|![korean-gov-doc 결과물](./screenshots/docs_2.png)|![kr-gov-md 결과물](./screenshots/docs_1.png)|

---

## 스킬 목록

| 스킬 | 출력 형식 | 의존성 | 주요 용도 |
|------|----------|--------|----------|
| [kr-gov-md](./skills/kr-gov-md/) | `.md` | 없음 | GitHub · Notion · VS Code |
| [korean-gov-doc](./skills/korean-gov-doc/) | `.docx` | Node.js + npm docx | 공식 문서 제출 · 인쇄 |

---

## 특징

- **포맷 재현** — 섹션 번호 박스, □ 소제목, ※ 박스, 표 헤더 등 공공기관 문서 시각 구조 재현
- **문체 준수** — 명사형 종결, `(키워드)` 굵게, ☞ 전환 표현 등 공공기관 문체 자동 적용
- **논리 흐름** — 근거→현황→체계→개선 섹션 구조, 이슈/기존/변경 패턴 적용
- **범용성** — 특정 도메인에 종속되지 않고 어떤 주제든 적용 가능

---

## 설치

### Claude Code — 플러그인으로 설치

```bash
# Markdown 버전
/plugin install kr-gov-md@[유저명]/kr-gov-skills

# DOCX 버전
/plugin install korean-gov-doc@[유저명]/kr-gov-skills
```

### 수동 설치

```bash
git clone https://github.com/[유저명]/kr-gov-skills.git

# 현재 프로젝트에만 적용
cp -r kr-gov-skills/skills/kr-gov-md      .claude/skills/
cp -r kr-gov-skills/skills/korean-gov-doc  .claude/skills/

# 내 모든 프로젝트에 적용
cp -r kr-gov-skills/skills/kr-gov-md      ~/.claude/skills/
cp -r kr-gov-skills/skills/korean-gov-doc  ~/.claude/skills/
```

### DOCX 버전 추가 의존성

`korean-gov-doc` 스킬은 Node.js와 docx 패키지가 필요합니다.

```bash
# Node.js 설치: https://nodejs.org
npm install -g docx

# 설치 확인
node -e "require('docx'); console.log('OK')"
```

---

## 사용법

설치 후 Claude에게 자연어로 요청합니다.

### kr-gov-md

```
"이 내용을 공공기관 문서 형식으로 마크다운으로 만들어줘"
"정부 문서 스타일 md 파일로 변환해줘"
"사업계획서를 공공기관 양식으로 작성해줘"
```

### korean-gov-doc

```
"공공기관 문서 포맷으로 Word 파일 만들어줘"
"이 보고서를 정부 문서 스타일 docx로 변환해줘"
```

---

## 문서 구조 패턴

두 스킬 모두 동일한 공공기관 문서 구조를 따릅니다.

```
█1 근거·배경     ← 왜? (법령·정책 근거)
█2 현황          ← 무엇이? (인원·자원 현황)
█3 현재 체계     ← 어떻게? (현행 구조)
█4 개선·계획     ← 더 잘? (문제→개선→효과)
```

**문체 규칙 예시**

```markdown
- **(이슈)** 기존 세부 과제 다수 운영으로 담당자 과업 증가 등
  - 핵심 과제 중심 재편 및 **예산효율, 성과 중심 사업기획 추진**

> ※ 예1) '26년 N개 세부과제 ☞ '27년 M개 핵심과제 구성(선택·집중)
> ※ 예2) '26년 해외 운영·출장 ☞ '27년 국내 전시로 전환
```

---

## 파일 구조

```
kr-gov-skills/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── screenshots/            ← 결과물 스크린샷
└── skills/
    ├── kr-gov-md/              ← Markdown 버전
    │   ├── README.md
    │   ├── SKILL.md
    │   └── references/
    │       ├── markdown-guide.md     ← Markdown 변환 규칙 및 헬퍼 함수
    │       └── content-patterns.md  ← 공공기관 문서 내용 작성 패턴
    └── korean-gov-doc/         ← DOCX 버전
        ├── README.md
        ├── SKILL.md
        └── references/
            ├── format-guide.md       ← docx-js 헬퍼 함수 코드
            └── content-patterns.md  ← 공공기관 문서 내용 작성 패턴
```

> `content-patterns.md`는 두 스킬이 공유하는 동일한 내용 작성 패턴입니다.

---

## 기여

PR과 이슈 환영합니다.

1. 이 저장소를 Fork
2. 브랜치 생성 (`git checkout -b feat/새기능`)
3. 변경사항 커밋 (`git commit -m 'feat: 새기능 추가'`)
4. 브랜치 Push (`git push origin feat/새기능`)
5. Pull Request 생성

---

## 라이선스

[MIT License](../../../Downloads/kr-gov-skills/LICENSE)
