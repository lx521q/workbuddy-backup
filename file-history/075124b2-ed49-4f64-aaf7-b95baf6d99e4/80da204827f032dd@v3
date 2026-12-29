import { readFileSync } from "node:fs";

const data = JSON.parse(
  readFileSync("C:/Users/62628/.workbuddy-sync/.sheet-materials/20261229_135512/reservations.json", "utf-8")
);
const recs = data.records;

const headers = [
  "序号", "预约人", "手机号码", "证件号码", "预约币种", "预约数量", "单位",
  "金额（元）", "预约兑换日期", "预约网点", "网点地址", "预约状态", "预约时间",
];

const dataRows = recs.map((r) => [
  r.序号,
  r.预约人,
  String(r.手机号码),
  String(r.证件号码),
  r.预约币种,
  r.预约数量,
  r.单位,
  r.金额,
  { d: r.预约兑换日期 },
  r.预约网点,
  r.网点地址,
  r.预约状态,
  { d: r.预约时间 },
]);

const n = recs.length;
const firstRow = 2;
const lastRow = firstRow + n - 1; // 9
const totalRow = lastRow + 1;     // 10

const styles = {
  th: { bold: true, fill: "#4472C4", color: "#FFFFFF", align: "center", valign: "center", border: "thin", wrap: true },
  td: { valign: "center", border: "thin" },
  tdC: { align: "center", valign: "center", border: "thin" },
  textId: { align: "center", valign: "center", border: "thin", format: "@" },
  numC: { align: "center", valign: "center", border: "thin", format: "0" },
  money: { align: "right", valign: "center", border: "thin", format: "¥#,##0.00" },
  dateC: { align: "center", valign: "center", border: "thin", format: "yyyy-mm-dd" },
  dtC: { align: "center", valign: "center", border: "thin", format: "yyyy-mm-dd hh:mm" },
  wrapTd: { align: "left", valign: "center", border: "thin", wrap: true },
  total: { bold: true, fill: "#2F5597", color: "#FFFFFF", align: "right", valign: "center", border: "thin" },
  totalMoney: { bold: true, fill: "#2F5597", color: "#FFFFFF", align: "right", valign: "center", border: "thin", format: "¥#,##0.00" },
  totalBlank: { fill: "#2F5597", valign: "center", border: "thin" },
};

export default {
  sheets: [
    {
      name: "预约记录",
      rows: [
        headers.map((h) => ({ v: h, style: "th" })),
        ...dataRows,
        // 合计行：A10 写汇总文案，H10 公式求和
        [
          { v: "合计：8 笔（纪念钞 5 笔 / 50 张，金额 1,000 元；普通纪念币 3 笔 / 30 枚，金额 300 元）", style: "total" },
          null, null, null, null, null, null,
          { f: `=SUM(H${firstRow}:H${lastRow})`, style: "totalMoney" },
          null, null, null, null, null,
        ],
      ],
      styles,
      merges: [`A${totalRow}:G${totalRow}`],
      styleRanges: [
        { range: `A${firstRow}:A${lastRow}`, style: "tdC" },
        { range: `B${firstRow}:B${lastRow}`, style: "td" },
        { range: `C${firstRow}:D${lastRow}`, style: "textId" },
        { range: `E${firstRow}:E${lastRow}`, style: "td" },
        { range: `F${firstRow}:F${lastRow}`, style: "numC" },
        { range: `G${firstRow}:G${lastRow}`, style: "tdC" },
        { range: `H${firstRow}:H${lastRow}`, style: "money" },
        { range: `I${firstRow}:I${lastRow}`, style: "dateC" },
        { range: `J${firstRow}:J${lastRow}`, style: "td" },
        { range: `K${firstRow}:K${lastRow}`, style: "wrapTd" },
        { range: `L${firstRow}:L${lastRow}`, style: "tdC" },
        { range: `M${firstRow}:M${lastRow}`, style: "dtC" },
        { range: `I${totalRow}:M${totalRow}`, style: "totalBlank" },
      ],
      freeze: { rows: 1, cols: 0 },
      filter: `A1:M${lastRow}`,
      columns: {
        A: 6, B: 10, C: 14, D: 21, E: 22, F: 10, G: 6,
        H: 12, I: 14, J: 18, K: 42, L: 10, M: 18,
      },
      rowHeights: { "1": 30 },
      conditionalFormats: [
        { range: `L${firstRow}:L${lastRow}`, op: "==", value: "审核通过", style: { fill: "#C6EFCE", color: "#006100" } },
      ],
    },
  ],
};
