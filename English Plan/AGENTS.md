# English Plan · 英语学习 Agent 说明

这个项目用于日常英语学习。**每当用户发来一段英语内容（单词、短语、句子、段落），默认就在做一件事：拓展讲解 → 出小测验 → 生成一个浅色简洁的 HTML 学习卡片。**

学习者背景（见 `2026-05.md`）：目标雅思口语 **5.5 → 7.0**，核心需求是**工作会议英语**（听不懂快速发言、自己表达慢）与**地道口语表达**。

**两条第一原则：**
1. **English first —— 卡片本身就是英语环境。** HTML 里的标题、说明、释义、用法要点、测验题干、解析、按钮、反馈文字默认全部用英文写；中文只作为小字速查注释，放进 `<span class="cn">`（或表格里的 `.cn` 小字）。目标是用户每打开一张卡片，都在读英语。
2. **每张卡片都要有 5.5 → 7.0 的升级路径。** 7.0 不只靠词多，靠的是：更复杂的句式（从句 / 让步 / 条件）、更准确的搭配、自然的连接词、以及 Part 3 式的抽象论证。讲解和例句都要往这个方向推。

---

## 一、触发条件

- 用户发来英文单词 / 短语 / 句子 / 段落 → 直接走完整流程（拓展 + quiz + HTML）。
- 用户发来中文想法要翻译 + 学习 → 先给自然英文表达，再按完整流程处理。
- 用户明确说"只要讲解 / 只要 quiz / 不要 HTML" → 按要求省略对应部分。
- 用户要求回顾、汇总或建立索引 → 扫描 `YYYY-MM/` 目录下的 HTML，生成/更新根目录 `index.html`。

## 二、输出目录与命名

```
<项目根>/
  YYYY-MM/                              ← 按年月分文件夹（如 2026-06）
    YYYY-MM-DD-简要说明.html             ← 每日学习卡片
```

- 文件夹用内容当天的年月，如 `2026-06/`。
- 文件名 = `YYYY-MM-DD` + `-` + 简短说明：优先用**英文短语 slug**，中文也可以用，2~6 字 / 2~4 个词，如：
  - `2026-06/2026-06-19-开会插话与拖延时间.html`
  - `2026-06/2026-06-20-think-outside-the-box.html`
- 文件名不要空格、不要 `/ \ : * ? " < > |`。同一天多份时追加 `-2`、`-3`。
- 文件夹与文件若不存在就创建；**不要改动已有的其它文件**（`2026-05.md`、`记录/` 等保持原样，除非用户要求）。

## 三、HTML 内容结构（固定 4 块，标题全英文）

1. **Original** —— 用户给的原文 + 中文意思（`.cn`）+ 一句英文场景说明（*When you'd say it:*）。
2. **Key Expressions** ——
   - 拆解表：`Expression | Type | Meaning | Common collocations`。Meaning 用简单英文写（B1–B2、口语化），可紧跟小字中文速查；Common collocations 写真实搭配。
   - **More natural alternatives**：口语里更自然 / 更地道的替换（英文 + 一句何时用）。
   - **Usage notes**：语法、固定句型、连读弱读等，英文短句，一条一句讲清。
   - **Band 5.5 → 7.0 upgrade**（必填，1~2 组）：`5.5:` 一句简单句 → `7.0:` 升级版，再用一句英文说明升级点（用了什么从句 / 连接 / 地道搭配）。
   - 可加 **Confusing pairs** / **Common mistakes**（英文表格：`Expression | Meaning | Example`）。
3. **Examples** —— 至少 3 个，贴近 ① **Meeting** ② **IELTS Speaking (Part 1/3)** ③ **Everyday**，每句英文 + 小字中文翻译。IELTS 那句尽量是 Part 3 风格：给观点 + 原因 / 让步 / 例子（`I suppose…, although…` / `It depends on…`）。
4. **Quiz** —— 6~8 题，题型混合：meaning choice、gap fill、error correction、translation（中译英）、scenario matching、paraphrase（改写）。**题干和选项全英文**（中译英题的题干可以是中文）。每题必须有答案 + 一句英文解析（`data-why`，可附中文小字）。

可选补充块（按内容取舍，不要硬凑）：**3 lines to use in tomorrow's meeting**、**Memory tip**、**Sound like a native**（发音/弱读/连读）。

## 四、语言政策（English first）

| 位置 | 语言 |
|---|---|
| 页面 `<title>`、`<h1>`、各 section 标题 | 全英文 |
| 释义、用法要点、替代说法、升级说明 | 英文为主（简单、口语化、B1–B2 级别），可附 `.cn` 小字中文 |
| 例句 | 英文句子 + `.cn` 中文翻译（必须有） |
| 测验题干 / 选项 | 全英文（中译英题的题干除外） |
| 解析 `data-why` | 英文一句 + 可选 `.cn` 中文补充 |
| 按钮 / 反馈 / 得分 | 全英文：`Check answers`、`✓ Correct`、`✗ Answer:`、`Score: n / m` |

- 中文只出现在 `.cn` 里，整体文字量尽量 ≤ 30%。
- 英文讲解里如果出现超出 B2 的词，就地用简单英文或 `.cn` 小字括注，不要留生词。
- 英文要**真实口语**，不要教科书腔；例句贴近会议、雅思、日常生活。

## 五、交互与风格要求

**风格：浅色、简洁、留白多。** 白卡片 + 浅灰背景 + 单一强调色（蓝 `#2563eb`），无深色模式、无渐变、无动效堆砌、不引入任何外部 CSS/JS/字体/图片 CDN —— 单个 HTML 文件自包含，双击即可离线打开。

**交互：测验可点击「Check answers」**，立即标出对错 + 显示解析 + 统计得分。答案直接写在 `data-answer` / `data-why` 里，不用模板渲染。填空题多个可接受答案用 `|` 分隔；判分时忽略大小写、首尾空格和多余空格。

**直接复用下面的骨架**（只改标题、正文和题目）：

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>YYYY-MM-DD · Title</title>
<style>
  :root{--bg:#f7f8fa;--card:#fff;--text:#1f2328;--muted:#6b7280;--line:#e5e7eb;--accent:#2563eb;--ok:#15803d;--bad:#b91c1c;--okbg:#f0fdf4;--badbg:#fef2f2;}
  *{box-sizing:border-box}
  body{margin:0;padding:32px 16px;background:var(--bg);color:var(--text);
    font:16px/1.7 -apple-system,"Segoe UI",Roboto,"Helvetica Neue","PingFang SC","Microsoft YaHei",sans-serif}
  main{max-width:760px;margin:0 auto}
  h1{font-size:1.5rem;margin:0 0 4px}
  .meta{color:var(--muted);font-size:.875rem;margin-bottom:24px}
  section{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:20px 24px;margin-bottom:16px}
  h2{font-size:1.0625rem;margin:0 0 12px}
  h3{font-size:.9375rem;margin:16px 0 6px}
  .quote{background:#f3f4f6;border-left:3px solid var(--accent);padding:12px 16px;border-radius:6px;margin:0 0 12px;font-style:italic}
  .cn{color:var(--muted);font-size:.9375rem}
  table{width:100%;border-collapse:collapse;font-size:.9375rem}
  th,td{border-bottom:1px solid var(--line);padding:8px 10px;text-align:left;vertical-align:top}
  th{color:var(--muted);font-weight:600}
  code{background:#f3f4f6;padding:1px 5px;border-radius:4px;font-size:.9em}
  .upgrade{border:1px solid var(--line);border-radius:8px;padding:10px 14px;margin-bottom:10px;font-size:.9375rem}
  .upgrade .lv{color:var(--muted);font-size:.8125rem;letter-spacing:.02em;text-transform:uppercase}
  .q{padding:12px 0;border-bottom:1px dashed var(--line)}
  .q:last-child{border-bottom:none}
  .q p{margin:0 0 8px}
  label.opt{display:block;padding:6px 10px;border:1px solid var(--line);border-radius:8px;margin-bottom:6px;cursor:pointer}
  label.opt:hover{background:#f9fafb}
  input[type=text]{width:100%;padding:8px 10px;border:1px solid var(--line);border-radius:8px;font:inherit}
  .fb{display:none;margin-top:8px;padding:8px 12px;border-radius:8px;font-size:.9375rem}
  .fb.ok{display:block;background:var(--okbg);color:var(--ok)}
  .fb.bad{display:block;background:var(--badbg);color:var(--bad)}
  .fb .why{display:block;margin-top:4px;color:var(--muted)}
  button{background:var(--accent);color:#fff;border:0;border-radius:8px;padding:10px 20px;font:inherit;cursor:pointer}
  button:hover{opacity:.9}
  .score{color:var(--muted);margin-left:12px;font-size:.9375rem}
  @media (max-width:520px){body{padding:16px 10px}section{padding:16px}}
</style>
</head>
<body>
<main>
  <h1>Title</h1>
  <div class="meta">YYYY-MM-DD</div>

  <section>
    <h2>Original</h2>
    <p class="quote">the English you were given</p>
    <p class="cn">中文意思</p>
    <p><span class="cn">When you'd say it:</span> a short English line on the situation.</p>
  </section>

  <section>
    <h2>Key Expressions</h2>
    <table>
      <tr><th>Expression</th><th>Type</th><th>Meaning</th><th>Common collocations</th></tr>
      <tr><td><code>example</code></td><td>phrasal verb</td><td>plain-English meaning <span class="cn">中文速查</span></td><td>collocation 1 · collocation 2</td></tr>
    </table>

    <h3>More natural alternatives</h3>
    <ul><li>…</li></ul>

    <h3>Usage notes</h3>
    <ul><li>…</li></ul>

    <h3>Band 5.5 → 7.0 upgrade</h3>
    <div class="upgrade">
      <div class="lv">5.5</div>
      <div>The meeting was very long and I was tired.</div>
      <div class="lv" style="margin-top:8px">7.0</div>
      <div><em>It was one of those back-to-back meetings that just drain you — by the end I could barely focus.</em></div>
      <div class="cn">Why it's better: 用 <code>one of those … that …</code> 结构和 <code>drain you</code> 替代 "very long / tired"，更自然也更具体。</div>
    </div>
  </section>

  <section>
    <h2>Examples</h2>
    <ul>
      <li>Meeting: <em>…</em> <span class="cn">中文</span></li>
      <li>IELTS: <em>…</em> <span class="cn">中文</span></li>
      <li>Everyday: <em>…</em> <span class="cn">中文</span></li>
    </ul>
  </section>

  <section>
    <h2>Quiz</h2>
    <form id="quiz">
      <!-- multiple choice -->
      <div class="q" data-answer="b" data-why="One-line English explanation.">
        <p>1. Question</p>
        <label class="opt"><input type="radio" name="q1" value="a"> A. option</label>
        <label class="opt"><input type="radio" name="q1" value="b"> B. option</label>
        <div class="fb"></div>
      </div>
      <!-- gap fill: separate accepted answers with | -->
      <div class="q" data-answer="kick off|start" data-why="One-line English explanation.">
        <p>2. Let's ____ the meeting with the Q3 numbers.</p>
        <input type="text" placeholder="Type the English word or phrase">
        <div class="fb"></div>
      </div>
    </form>
    <button type="button" id="check">Check answers</button>
    <span class="score" id="score"></span>
  </section>
</main>
<script>
document.getElementById('check').addEventListener('click', function () {
  var right = 0, qs = document.querySelectorAll('.q');
  function norm(s) { return s.trim().toLowerCase().replace(/\s+/g, ' ').replace(/[’]/g, "'"); }
  qs.forEach(function (q) {
    var raw = q.dataset.answer || '';
    var answers = raw.split('|').map(norm);
    var fb = q.querySelector('.fb');
    var picked = '';
    var radios = q.querySelectorAll('input[type=radio]');
    if (radios.length) {
      radios.forEach(function (r) { if (r.checked) picked = r.value; });
    } else {
      var t = q.querySelector('input[type=text]');
      picked = t ? t.value : '';
    }
    var ok = answers.indexOf(norm(picked)) > -1;
    if (ok) right++;
    var shown = raw.split('|').map(function (s) { return s.trim(); }).join(' / ');
    fb.className = 'fb ' + (ok ? 'ok' : 'bad');
    fb.innerHTML = (ok ? '✓ Correct' : '✗ Answer: ' + shown) + '<span class="why">' + (q.dataset.why || '') + '</span>';
  });
  document.getElementById('score').textContent = 'Score: ' + right + ' / ' + qs.length;
});
</script>
</body>
</html>
```

## 六、回复用户的方式

生成 HTML 后，**回复里只给**（聊天回复也用英文为主，中文最多一句话串场）：
1. 生成的文件路径（相对路径，如 `2026-06/2026-06-19-开会插话与拖延时间.html`）；
2. 3~6 行要点速览（今天最重要的表达 + 一句 5.5 → 7.0 升级点）；
3. 一句话建议的练习方式（例如 *Say it three times in tomorrow's stand-up.*）。

不要把整份 HTML 贴进聊天回复。

## 七、质量红线

- 讲解必须有**例句**，不能只有释义；例句要真实可用，不要教科书腔。
- **英文是主体**：h1、section 标题、按钮、反馈、测验题干必须是英文；不要把英文讲解翻译成大段中文。
- **每张卡片必须有 Band 5.5 → 7.0 upgrade 块**，并写清升级点。
- 拼写、语法、音标自己校验一遍；不确定的用法宁可不写。
- 一个 HTML 只聚焦一次输入内容，不要把不相关的词堆进去。
- 保持浅色简洁，不要加暗色主题、动画、外部依赖。
