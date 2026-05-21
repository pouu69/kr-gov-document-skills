# 한국 공공기관 문서 포맷 — 헬퍼 함수 레퍼런스

이 파일의 함수들을 그대로 복사하여 docx-js 스크립트에 사용하라.

## 필수 import

```javascript
const {
  Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
  Footer, AlignmentType, BorderStyle, WidthType, ShadingType,
  VerticalAlign, PageNumber
} = require("docx");
const fs = require("fs");
```

## 색상 상수

```javascript
const C = {
  BOX:      "8B7536",  // 섹션 번호 박스 (올리브)
  TH_BG:    "D4D0B8",  // 표 헤더 배경 (연올리브회색)
  NOTE_BG:  "F4F4F0",  // ※ 박스 배경
  BLUE:     "0070C0",  // 강조 파랑
  LINE:     "AAAAAA",  // 구분선
  WHITE:    "FFFFFF",
  BLACK:    "000000",
};
const PW = 9072; // 콘텐츠 너비 DXA
```

## 테두리 유틸

```javascript
const border  = (color, size=4) => ({ style: BorderStyle.SINGLE, size, color });
const noBorder = () => ({ style: BorderStyle.NONE, size: 0, color: "FFFFFF" });
const cellBorders = (c="AAAAAA") => ({
  top: border(c), bottom: border(c), left: border(c), right: border(c)
});
const shade = (fill) => ({ fill, type: ShadingType.CLEAR });
```

## 1. sectionHeader(num, title) → Array

```javascript
function sectionHeader(num, title) {
  const headerTable = new Table({
    width: { size: PW, type: WidthType.DXA },
    columnWidths: [700, PW - 700],
    borders: {
      top: noBorder(), bottom: noBorder(), left: noBorder(), right: noBorder(),
      insideH: noBorder(), insideV: noBorder(),
    },
    rows: [new TableRow({
      children: [
        new TableCell({
          borders: { top:noBorder(), bottom:noBorder(), left:noBorder(), right:noBorder() },
          shading: shade(C.BOX),
          width: { size: 700, type: WidthType.DXA },
          verticalAlign: VerticalAlign.CENTER,
          margins: { top: 60, bottom: 60, left: 100, right: 100 },
          children: [new Paragraph({
            alignment: AlignmentType.CENTER,
            children: [new TextRun({ text: String(num), bold: true, size: 28, color: C.WHITE, font: "맑은 고딕" })]
          })]
        }),
        new TableCell({
          borders: { top:noBorder(), bottom:noBorder(), left:noBorder(), right:noBorder() },
          shading: shade("FFFFFF"),
          width: { size: PW - 700, type: WidthType.DXA },
          verticalAlign: VerticalAlign.CENTER,
          margins: { top: 60, bottom: 60, left: 200, right: 80 },
          children: [new Paragraph({
            children: [new TextRun({ text: title, bold: true, size: 28, color: C.BLACK, font: "맑은 고딕" })]
          })]
        }),
      ]
    })]
  });

  const ruleLine = new Paragraph({
    spacing: { before: 0, after: 160 },
    border: { bottom: { style: BorderStyle.SINGLE, size: 4, color: C.LINE, space: 1 } },
    children: []
  });

  return [headerTable, ruleLine]; // ← 반드시 .forEach(e => children.push(e))로 추가
}
```

## 2. subTitle(text, rightNote="")

```javascript
function subTitle(text, rightNote = "") {
  const runs = [new TextRun({ text: `□ ${text}`, bold: true, size: 30, font: "맑은 고딕" })];
  if (rightNote) {
    runs.push(new TextRun({ text: `  ${rightNote}`, bold: false, size: 18, font: "맑은 고딕" }));
  }
  return new Paragraph({ spacing: { before: 200, after: 100 }, children: runs });
}
```

## 3. bulletPara(segments, level)

```javascript
// segments: string 또는 [{text, bold, color, underline}]
function bulletPara(segments, level = 1) {
  const CHAR = { 1: "ㅇ", 2: "-", 4: "·" };
  const IND  = { 1: 400,  2: 800, 4: 1200 };
  const SZ   = { 1: 22,   2: 22,  4: 20 };

  const makeRuns = (segs) => {
    if (typeof segs === "string") {
      return [new TextRun({ text: `${CHAR[level]} ${segs}`, size: SZ[level], font: "맑은 고딕" })];
    }
    const arr = [new TextRun({ text: `${CHAR[level]} `, size: SZ[level], font: "맑은 고딕" })];
    segs.forEach(s => arr.push(new TextRun({
      text: s.text, bold: s.bold || false, size: SZ[level], font: "맑은 고딕",
      color: s.color || C.BLACK,
      underline: s.underline ? {} : undefined,
    })));
    return arr;
  };

  return new Paragraph({
    spacing: { before: level === 1 ? 80 : 40, after: 40 },
    indent: { left: IND[level] },
    children: makeRuns(segments),
  });
}
```

## 4. noteBox(lines) — ※ 박스

```javascript
function noteBox(lines) {
  return new Table({
    width: { size: PW, type: WidthType.DXA },
    columnWidths: [PW],
    rows: [new TableRow({
      children: [new TableCell({
        borders: cellBorders("BBBBAA"),
        shading: shade(C.NOTE_BG),
        width: { size: PW, type: WidthType.DXA },
        margins: { top: 80, bottom: 80, left: 160, right: 160 },
        children: lines.map(line => new Paragraph({
          spacing: { before: 40, after: 40 },
          indent: { left: 200 },
          children: [new TextRun({ text: `※ ${line}`, size: 19, font: "맑은 고딕" })]
        })),
      })]
    })]
  });
}
```

## 5. dataTable(headers, rows, colWidths, thBg?)

```javascript
// rows 셀값: string | { text, bold, color, underline, bg, rowspan }
function dataTable(headers, rows, colWidths, thBg = C.TH_BG) {
  function makeCell(val, width, isHeader = false) {
    const isObj = typeof val === "object" && val !== null;
    const txt   = isObj ? (val.text ?? "") : String(val ?? "");
    const bg    = isObj ? (val.bg  || (isHeader ? thBg : "FFFFFF")) : (isHeader ? thBg : "FFFFFF");
    const bold  = isObj ? (val.bold  ?? isHeader) : isHeader;
    const col   = isObj ? (val.color || C.BLACK)  : C.BLACK;
    const ul    = isObj ? (val.underline || false) : false;
    const span  = isObj ? (val.rowspan  || 1)      : 1;

    return new TableCell({
      borders: cellBorders("AAAAAA"),
      shading: shade(bg),
      width: { size: width, type: WidthType.DXA },
      verticalAlign: VerticalAlign.CENTER,
      rowSpan: span,
      margins: { top: 60, bottom: 60, left: 100, right: 100 },
      children: [new Paragraph({
        alignment: AlignmentType.CENTER,
        children: [new TextRun({
          text: txt, bold, size: 18, font: "맑은 고딕",
          color: col, underline: ul ? {} : undefined,
        })]
      })]
    });
  }

  return new Table({
    width: { size: colWidths.reduce((a,b)=>a+b,0), type: WidthType.DXA },
    columnWidths: colWidths,
    rows: [
      new TableRow({ tableHeader: true, children: headers.map((h, i) => makeCell(h, colWidths[i], true)) }),
      ...rows.map(row => new TableRow({ children: row.map((c, i) => makeCell(c, colWidths[i])) }))
    ]
  });
}
```

## 6. 유틸 함수

```javascript
function empty(before = 120) {
  return new Paragraph({ spacing: { before, after: 0 }, children: [] });
}

function smallNote(text) {
  return new Paragraph({
    spacing: { before: 60, after: 40 },
    alignment: AlignmentType.RIGHT,
    children: [new TextRun({ text, size: 17, font: "맑은 고딕" })]
  });
}
```

## 7. Document 생성 골격

```javascript
const doc = new Document({
  styles: { default: { document: { run: { font: "맑은 고딕", size: 22 } } } },
  sections: [{
    properties: {
      page: {
        size: { width: 11906, height: 16838 },
        margin: { top: 1134, right: 1134, bottom: 1134, left: 1417 }
      }
    },
    footers: {
      default: new Footer({
        children: [new Paragraph({
          alignment: AlignmentType.CENTER,
          children: [
            new TextRun({ text: "- ", size: 18, font: "맑은 고딕" }),
            new TextRun({ children: [PageNumber.CURRENT], size: 18, font: "맑은 고딕" }),
            new TextRun({ text: " -", size: 18, font: "맑은 고딕" }),
          ]
        })]
      })
    },
    children  // ← 위에서 구성한 children 배열
  }]
});

Packer.toBuffer(doc).then(buf => {
  fs.writeFileSync("/mnt/user-data/outputs/문서명.docx", buf);
  console.log("완료");
});
```

## 8. 제목 블록 패턴

```javascript
// 제목
children.push(new Paragraph({
  spacing: { before: 200, after: 80 },
  border: { bottom: { style: BorderStyle.SINGLE, size: 6, color: "888888", space: 4 } },
  children: [new TextRun({ text: "문서 제목", bold: true, size: 44, font: "맑은 고딕" })]
}));
// 발신정보
children.push(new Paragraph({
  alignment: AlignmentType.RIGHT,
  spacing: { before: 60, after: 200 },
  children: [new TextRun({ text: "'26.5.26.(화), 부서명 담당자(☎전화)", size: 18, font: "맑은 고딕" })]
}));
```

## 주의사항

- rowspan 사용 시 해당 행의 뒤따르는 행에서 해당 열 셀을 **생략** (docx-js rowSpan)
- `sectionHeader()` 반환값은 배열 → `forEach(e => children.push(e))`
- 표 컬럼 너비 합계 = 표 전체 너비 = PW(9072) 이하
- 폰트는 항상 `"맑은 고딕"` 명시
