<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Meine Checkliste</title>
<style>
  :root {
    --bg: #f4f6fb; --card: #ffffff; --accent: #6c5ce7; --accent-soft: #ede9ff;
    --text: #2d3436; --muted: #8a94a6; --done: #b2bec3; --danger: #e17055;
    --shadow: 0 10px 30px rgba(45, 52, 54, 0.08);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: "Segoe UI", system-ui, sans-serif;
    background: var(--bg); color: var(--text);
    min-height: 100vh; padding: 40px 16px;
  }
  .container { max-width: 640px; margin: 0 auto; }
  header { text-align: center; margin-bottom: 28px; }
  h1 { font-size: 2rem; margin-bottom: 6px; }
  .subtitle { color: var(--muted); font-size: 0.95rem; }
  .card {
    background: var(--card); border-radius: 16px;
    box-shadow: var(--shadow); padding: 22px; margin-bottom: 22px;
  }
  .card-title {
    display: flex; justify-content: space-between; align-items: center;
    font-size: 1.05rem; font-weight: 600; margin-bottom: 14px;
  }
  .progress-pill {
    background: var(--accent-soft); color: var(--accent);
    font-size: 0.8rem; font-weight: 600; padding: 4px 12px; border-radius: 999px;
  }
  .progress-bar {
    height: 8px; background: #eef0f5; border-radius: 999px;
    overflow: hidden; margin-bottom: 16px;
  }
  .progress-fill {
    height: 100%; width: 0%;
    background: linear-gradient(90deg, var(--accent), #a29bfe);
    border-radius: 999px; transition: width 0.3s ease;
  }
  .add-form { display: flex; gap: 10px; margin-bottom: 18px; }
  input[type="text"] {
    flex: 1; padding: 12px 14px; border: 2px solid #e6e9f2;
    border-radius: 10px; font-size: 1rem; outline: none; transition: border-color 0.2s;
  }
  input[type="text"]:focus { border-color: var(--accent); }
  button {
    cursor: pointer; border: none; border-radius: 10px;
    font-size: 1rem; font-weight: 600; transition: transform 0.1s, opacity 0.2s;
  }
  button:active { transform: scale(0.97); }
  .btn-add { background: var(--accent); color: #fff; padding: 12px 20px; }
  .btn-add:hover { opacity: 0.9; }
  ul { list-style: none; }
  li {
    display: flex; align-items: center; gap: 12px;
    padding: 12px 10px; border-bottom: 1px solid #f0f2f7;
  }
  li:last-child { border-bottom: none; }
  li.done .label { text-decoration: line-through; color: var(--done); }
  .check {
    appearance: none; width: 22px; height: 22px;
    border: 2px solid #cfd6e4; border-radius: 6px; cursor: pointer;
    flex-shrink: 0; position: relative; transition: background 0.15s, border-color 0.15s;
  }
  .check:checked { background: var(--accent); border-color: var(--accent); }
  .check:checked::after {
    content: ""; position: absolute; left: 6px; top: 2px;
    width: 5px; height: 10px; border: solid #fff;
    border-width: 0 2.5px 2.5px 0; transform: rotate(45deg);
  }
  .label { flex: 1; font-size: 1rem; word-break: break-word; }
  .btn-delete { background: none; color: var(--muted); font-size: 1.15rem; padding: 4px 8px; border-radius: 8px; }
  .btn-delete:hover { color: var(--danger); background: #fdecea; }
  .empty { text-align: center; color: var(--muted); padding: 18px 0; font-size: 0.95rem; }
  .actions-row { display: flex; justify-content: flex-end; margin-top: 10px; }
  .btn-clear { background: none; color: var(--muted); font-size: 0.85rem; padding: 6px 10px; }
  .btn-clear:hover { color: var(--danger); }
  footer { text-align: center; color: var(--muted); font-size: 0.8rem; margin-top: 10px; }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>✅ Meine Checkliste</h1>
    <p class="subtitle">Trage deine Pläne ein und hake sie ab – alles wird automatisch gespeichert.</p>
  </header>

  <section class="card">
    <div class="card-title">
      <span>Offene Liste</span>
      <span class="progress-pill" id="progressPill">0 / 0 erledigt</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>

    <form class="add-form" id="addForm">
      <input type="text" id="newItem" placeholder="Neuen Plan eintragen …" autocomplete="off" maxlength="200">
      <button type="submit" class="btn-add">Hinzufügen</button>
    </form>

    <ul id="list"></ul>
    <p class="empty" id="emptyMsg">Noch keine Einträge – schreib deinen ersten Plan!</p>

    <div class="actions-row">
      <button class="btn-clear" id="clearDone">Erledigte entfernen</button>
    </div>
  </section>

  <footer>Deine Einträge bleiben im Browser gespeichert (localStorage).</footer>
</div>

<script>
  const STORAGE_KEY = "meine-checkliste";
  const list = document.getElementById("list");
  const emptyMsg = document.getElementById("emptyMsg");
  const progressPill = document.getElementById("progressPill");
  const progressFill = document.getElementById("progressFill");

  let items = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");

  function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(items)); }

  function render() {
    list.innerHTML = "";
    items.forEach((item, index) => {
      const li = document.createElement("li");
      if (item.done) li.classList.add("done");

      const checkbox = document.createElement("input");
      checkbox.type = "checkbox";
      checkbox.className = "check";
      checkbox.checked = item.done;
      checkbox.addEventListener("change", () => {
        items[index].done = checkbox.checked;
        save(); render();
      });

      const label = document.createElement("span");
      label.className = "label";
      label.textContent = item.text;

      const del = document.createElement("button");
      del.className = "btn-delete";
      del.textContent = "✕";
      del.title = "Eintrag löschen";
      del.addEventListener("click", () => {
        items.splice(index, 1);
        save(); render();
      });

      li.append(checkbox, label, del);
      list.appendChild(li);
    });

    emptyMsg.style.display = items.length ? "none" : "block";
    const doneCount = items.filter(i => i.done).length;
    progressPill.textContent = `${doneCount} / ${items.length} erledigt`;
    progressFill.style.width = items.length ? `${(doneCount / items.length) * 100}%` : "0%";
  }

  document.getElementById("addForm").addEventListener("submit", e => {
    e.preventDefault();
    const input = document.getElementById("newItem");
    const text = input.value.trim();
    if (!text) return;
    items.push({ text, done: false });
    input.value = "";
    save(); render(); input.focus();
  });

  document.getElementById("clearDone").addEventListener("click", () => {
    items = items.filter(i => !i.done);
    save(); render();
  });

  render();
</script>
</body>
</html>
