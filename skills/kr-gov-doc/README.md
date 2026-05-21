# korean-gov-doc

한국 공공기관 업무 문서 형식을 **Word(.docx)** 로 생성하는 Claude 스킬.

## 의존성

```bash
# Node.js 설치 후
npm install -g docx
```

## 파일 구조

```
korean-gov-doc/
├── SKILL.md                  ← 포맷 + 내용 작성 규칙
└── references/
    ├── format-guide.md       ← docx-js 헬퍼 함수 코드
    └── content-patterns.md   ← 공공기관 문서 내용 작성 패턴
```
