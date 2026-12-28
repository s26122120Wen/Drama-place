
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prompt Shelf｜提示詞收藏庫</title>

<style>
:root {
  --bg: #f6f5f2;
  --surface: #ffffff;
  --text: #282828;
  --muted: #777;
  --accent: #536b9a;
  --border: #e7e5e0;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: Arial, "Noto Sans TC", sans-serif;
}

header {
  padding: 25px 20px;
  background: #292d35;
  color: white;
  text-align: center;
}

header h1 {
  margin: 0;
  font-size: 27px;
}

header p {
  margin-bottom: 0;
  color: #d0d0d0;
}

.container {
  max-width: 950px;
  margin: 30px auto;
  padding: 0 18px;
}

.section {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 15px;
  padding: 25px;
  margin-bottom: 20px;
}

.hidden { display: none !important; }

h2 { margin-top: 0; }

.category-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 12px;
}

.category {
  padding: 23px 12px;
  border: 1px solid var(--border);
  background: #fafafa;
  border-radius: 12px;
  cursor: pointer;
  text-align: center;
  font-size: 16px;
  transition: .2s;
}

.category:hover {
  background: #edf1fa;
  border-color: var(--accent);
  transform: translateY(-2px);
}

button {
  border: none;
  border-radius: 8px;
  background: var(--accent);
  color: white;
  padding: 11px 17px;
  margin: 5px 3px;
  cursor: pointer;
  font-size: 14px;
}

button:hover { opacity: .85; }

button.secondary {
  background: #ececec;
  color: #333;
}

button.danger {
  background: #b94d4d;
}

input, textarea {
  width: 100%;
  padding: 12px;
  margin: 8px 0;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  font-family: inherit;
}

textarea {
  min-height: 110px;
  resize: vertical;
}

.chat-box {
  padding: 15px;
  background: #f5f5f5;
  border-radius: 12px;
  margin: 18px 0;
}

.message {
  display: inline-block;
  max-width: 95%;
  background: white;
  padding: 14px;
  border-radius: 12px;
  line-height: 1.7;
}

.option-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 10px;
  margin: 15px 0;
}

.option {
  display: flex;
  align-items: center;
  gap: 9px;
  border: 1px solid var(--border);
  border-radius: 9px;
  padding: 12px;
  cursor: pointer;
}

.option:has(input:checked) {
  background: #edf1fa;
  border-color: var(--accent);
}

.option input {
  width: auto;
  margin: 0;
  accent-color: var(--accent);
}

.result {
  background: #f7f7f7;
  padding: 18px;
  border-radius: 10px;
  white-space: pre-wrap;
  line-height: 1.8;
  overflow-wrap: anywhere;
}

.prompt-item {
  border-bottom: 1px solid var(--border);
  padding: 15px 0;
}

.prompt-item h3 { margin: 0 0 8px; }

.prompt-item p {
  color: var(--muted);
  line-height: 1.6;
}

footer {
  text-align: center;
  padding: 25px;
  color: #888;
  font-size: 13px;
}

@media(max-width: 600px) {
  .container { margin: 15px auto; }
  .section { padding: 17px; }
}
</style>
</head>

<body>

<header>
  <h1>Prompt Shelf</h1>
  <p>你的專屬 AI 提示詞收藏庫</p>
</header>

<main class="container">

  <!-- 首頁 -->
  <section class="section" id="homeSection">
    <h2>選擇提示詞主題</h2>

    <div class="category-list">
      <div class="category" data-category="統整">📚 統整</div>
      <div class="category" data-category="寫作">✍️ 寫作</div>
      <div class="category" data-category="學習">🎓 學習</div>
      <div class="category" data-category="分析">📊 分析</div>
      <div class="category" data-category="創意">💡 創意</div>
    </div>

    <br>
    <button id="openLibrary">我的收藏庫</button>
  </section>

  <!-- 統整聊天室 -->
  <section class="section hidden" id="chatSection">

    <button class="secondary" id="backHome">← 返回首頁</button>

    <h2>📚 統整提示詞助手</h2>

    <div class="chat-box">
      <div class="message">
        你好！我是你的統整助手。<br>
        請問你想建立哪一種類型的統整提示詞？<br>
        你可以複選，也可以新增自己的統整需求。
      </div>
    </div>

    <h3>選擇統整類型</h3>

    <div class="option-list" id="optionList"></div>

    <h3>新增自訂類型</h3>

    <input
      id="customOption"
      type="text"
      placeholder="輸入自己的統整類型..."
    >

    <button id="addOption">＋ 新增選項</button>

    <h3>補充需求</h3>

    <textarea
      id="extraRequirement"
      placeholder="例如：請使用簡單易懂的文字、條列式整理，並標註重要考點。"
    ></textarea>

    <button id="generatePrompt">產生完整提示詞</button>

  </section>

  <!-- 提示詞結果 -->
  <section class="section hidden" id="resultSection">

    <button class="secondary" id="backChat">← 返回修改</button>

    <h2>你的專屬提示詞</h2>

    <div class="result" id="resultText"></div>

    <br>

    <button id="copyPrompt">複製提示詞</button>
    <button id="savePrompt">收藏提示詞</button>

  </section>

  <!-- 收藏庫 -->
  <section class="section hidden" id="librarySection">

    <button class="secondary" id="libraryHome">← 返回首頁</button>

    <h2>我的提示詞收藏庫</h2>

    <input
      id="searchInput"
      type="search"
      placeholder="搜尋提示詞..."
    >

    <div id="libraryList"></div>

  </section>

</main>

<footer>
  Prompt Shelf © 2026
</footer>

<script>
"use strict";

/* =========================
   1. 基本資料
========================= */

const defaultOptions = [
  "課堂筆記統整",
  "教材與講義統整",
  "考試重點整理",
  "多份資料整合",
  "專題報告統整",
  "研究文獻統整",
  "歷史脈絡整理",
  "事件與時間軸統整",
  "表格與數據統整",
  "優缺點比較分析",
  "會議紀錄統整",
  "文章摘要與重點歸納"
];

let options = [...defaultOptions];
let selectedOptions = [];
let currentPrompt = "";

let library = loadLibrary();

/* =========================
   2. 畫面切換
========================= */

const sections = [
  "homeSection",
  "chatSection",
  "resultSection",
  "librarySection"
];

function showSection(id) {
  sections.forEach(sectionId => {
    document.getElementById(sectionId)
      .classList.toggle("hidden", sectionId !== id);
  });
}

function goHome() {
  showSection("homeSection");
}

function openCategory(category) {
  if (category !== "統整") {
    alert("此主題功能目前尚未開放。");
    return;
  }

  showSection("chatSection");
  renderOptions();
}

/* =========================
   3. 統整選項
========================= */

function renderOptions() {
  const container = document.getElementById("optionList");
  container.innerHTML = "";

  options.forEach(option => {
    const label = document.createElement("label");
    label.className = "option";

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.checked = selectedOptions.includes(option);

    checkbox.addEventListener("change", () => {
      if (checkbox.checked) {
        if (!selectedOptions.includes(option)) {
          selectedOptions.push(option);
        }
      } else {
        selectedOptions = selectedOptions.filter(
          item => item !== option
        );
      }
    });

    const text = document.createElement("span");
    text.textContent = option;

    label.append(checkbox, text);
    container.appendChild(label);
  });
}

function addCustomOption() {
  const input = document.getElementById("customOption");
  const value = input.value.trim();

  if (!value) {
    alert("請輸入自訂類型！");
    return;
  }

  if (options.includes(value)) {
    alert("這個類型已經存在！");
    return;
  }

  options.push(value);
  selectedOptions.push(value);

  input.value = "";
  renderOptions();
}

/* =========================
   4. 產生提示詞
========================= */

function generatePrompt() {
  if (selectedOptions.length === 0) {
    alert("請至少選擇一種統整類型！");
    return;
  }

  const extra = document
    .getElementById("extraRequirement")
    .value.trim();

  currentPrompt =
`你是一位專業的資料整理與統整助手。

請根據我提供的資料，協助我完成以下統整任務。

【統整類型】

${selectedOptions.map((item, index) =>
  `${index + 1}. ${item}`
).join("\n")}

【統整步驟】

第一步：資料閱讀
請先完整閱讀我提供的資料，理解內容與核心概念。

第二步：分類整理
依照主題、章節或內容性質進行分類，建立清楚的架構。

第三步：重點擷取
保留重要觀念、專有名詞、定義、數據及關鍵資訊。

第四步：內容整合
將重複或相似的資訊整合，避免內容重複與混亂。

第五步：檢查與補充
若資料有缺漏、矛盾或不清楚之處，請明確標示，不可自行捏造資料。

【格式要求】

1. 使用繁體中文。
2. 使用清楚的標題與分層架構。
3. 適當使用條列式說明。
4. 重要資訊可使用粗體標示。
5. 專有名詞請保留正確名稱。
6. 內容應完整且容易理解。
7. 不要任意省略重要資訊。

【我的額外需求】

${extra || "請依照資料內容，自行安排最合適的統整方式。"}

【最終目標】

請產出一份結構完整、邏輯清楚、方便閱讀與後續使用的統整資料。`;

  document.getElementById("resultText").textContent =
    currentPrompt;

  showSection("resultSection");
}

/* =========================
   5. 複製提示詞
========================= */

async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text);
    alert("已成功複製！");
  } catch (error) {
    const textarea = document.createElement("textarea");
    textarea.value = text;
    document.body.appendChild(textarea);
    textarea.select();
    document.execCommand("copy");
    textarea.remove();
    alert("已成功複製！");
  }
}

/* =========================
   6. 收藏功能
========================= */

function loadLibrary() {
  try {
    const data = JSON.parse(
      localStorage.getItem("promptShelfLibrary") || "[]"
    );

    return Array.isArray(data) ? data : [];
  } catch {
    return [];
  }
}

function saveLibraryData() {
  localStorage.setItem(
    "promptShelfLibrary",
    JSON.stringify(library)
  );
}

function savePrompt() {
  const name = prompt("請輸入提示詞名稱：");

  if (!name || !name.trim()) return;

  library.push({
    id: Date.now(),
    name: name.trim(),
    category: "統整",
    content: currentPrompt,
    createdAt: new Date().toISOString()
  });

  saveLibraryData();

  alert("已成功收藏提示詞！");
}

/* =========================
   7. 收藏庫
========================= */

function showLibrary() {
  showSection("librarySection");
  renderLibrary();
}

function renderLibrary() {
  const container = document.getElementById("libraryList");
  const keyword = document
    .getElementById("searchInput")
    .value.trim()
    .toLowerCase();

  container.innerHTML = "";

  const filtered = library.filter(item =>
    item.name.toLowerCase().includes(keyword) ||
    item.content.toLowerCase().includes(keyword)
  );

  if (filtered.length === 0) {
    const empty = document.createElement("p");
    empty.textContent = "目前沒有符合條件的收藏。";
    container.appendChild(empty);
    return;
  }

  filtered.forEach(item => {
    const div = document.createElement("div");
    div.className = "prompt-item";

    const title = document.createElement("h3");
    title.textContent = item.name;

    const category = document.createElement("p");
    category.textContent = "分類：" + item.category;

    const content = document.createElement("p");
    content.textContent =
      item.content.slice(0, 120) + "...";

    const copyButton = document.createElement("button");
    copyButton.textContent = "複製";
    copyButton.addEventListener("click", () => {
      copyText(item.content);
    });

    const editButton = document.createElement("button");
    editButton.textContent = "編輯";
    editButton.className = "secondary";
    editButton.addEventListener("click", () => {
      editPrompt(item.id);
    });

    const deleteButton = document.createElement("button");
    deleteButton.textContent = "刪除";
    deleteButton.className = "danger";
    deleteButton.addEventListener("click", () => {
      deletePrompt(item.id);
    });

    div.append(
      title,
      category,
      content,
      copyButton,
      editButton,
      deleteButton
    );

    container.appendChild(div);
  });
}

/* =========================
   8. 編輯收藏
========================= */

function editPrompt(id) {
  const item = library.find(item => item.id === id);
  if (!item) return;

  const newName = prompt("修改名稱：", item.name);

  if (newName === null || !newName.trim()) return;

  const newContent = prompt(
    "修改提示詞內容：",
    item.content
  );

  if (newContent === null) return;

  item.name = newName.trim();
  item.content = newContent;

  saveLibraryData();
  renderLibrary();

  alert("修改成功！");
}

/* =========================
   9. 刪除收藏
========================= */

function deletePrompt(id) {
  if (!confirm("確定要刪除這個提示詞嗎？")) return;

  library = library.filter(item => item.id !== id);

  saveLibraryData();
  renderLibrary();
}

/* =========================
   10. 事件設定
========================= */

document.querySelectorAll(".category").forEach(element => {
  element.addEventListener("click", () => {
    openCategory(element.dataset.category);
  });
});

document.getElementById("backHome")
  .addEventListener("click", goHome);

document.getElementById("libraryHome")
  .addEventListener("click", goHome);

document.getElementById("openLibrary")
  .addEventListener("click", showLibrary);

document.getElementById("backChat")
  .addEventListener("click", () => {
    showSection("chatSection");
  });

document.getElementById("addOption")
  .addEventListener("click", addCustomOption);

document.getElementById("generatePrompt")
  .addEventListener("click", generatePrompt);

document.getElementById("copyPrompt")
  .addEventListener("click", () => {
    copyText(currentPrompt);
  });

document.getElementById("savePrompt")
  .addEventListener("click", savePrompt);

document.getElementById("searchInput")
  .addEventListener("input", renderLibrary);

document.getElementById("customOption")
  .addEventListener("keydown", event => {
    if (event.key === "Enter") {
      addCustomOption();
    }
  });

</script>

</body>
</html>

