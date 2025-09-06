<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Central de Análise – Almoxarifado</title>
  <style>
    /* === ESTILOS PRINCIPAIS === */
    :root{
      --bg:#0f172a; --panel:#111827; --text:#e5e7eb;
      --muted:#9ca3af; --accent:#4f46e5;
      --danger:#ef4444; --warn:#f59e0b; --ok:#84cc16;
      --shadow:0 8px 24px rgba(0,0,0,.35);
      --radius:16px;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Arial, sans-serif;background:linear-gradient(180deg,#0b1020,#0a0f1a);color:var(--text)}
    header{display:flex;align-items:center;justify-content:space-between;padding:16px;position:sticky;top:0;background:#111827}
    .brand{display:flex;gap:12px;align-items:center}
    h1{font-size:18px;margin:0}
    .tabs{display:flex;gap:8px;padding:10px;background:#111827}
    .tab{padding:8px 14px;border-radius:20px;cursor:pointer;color:#9ca3af}
    .tab.active{background:#1f2937;color:#fff}
    .page{display:none;padding:16px}
    .page.active{display:block}
    .board{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(240px,1fr))}
    .col{background:#1f2937;border-radius:var(--radius);padding:8px;min-height:200px}
    .col-title{font-weight:bold;margin-bottom:8px}
    .dropzone{min-height:100px;border:2px dashed #374151;border-radius:10px;padding:8px}
    .card{background:#111827;padding:10px;border-radius:10px;margin:6px 0;box-shadow:var(--shadow)}
    textarea,input,select{width:100%;margin:4px 0 10px;padding:8px;border-radius:8px;border:1px solid #374151;background:#0f172a;color:#e5e7eb}
    .btn{background:#374151;border:none;padding:8px 12px;border-radius:8px;color:#fff;cursor:pointer}
    .btn.primary{background:#4f46e5}
    .footer{text-align:center;color:#9ca3af;padding:20px}
  </style>
</head>
<body>
  <header>
    <div class="brand"><h1>Central de Análise – Almoxarifado</h1></div>
    <button class="btn primary" id="addTaskBtn">+ Novo cartão</button>
  </header>

  <nav class="tabs">
    <div class="tab active" data-tab="kanban">Kanban</div>
    <div class="tab" data-tab="swot">SWOT</div>
    <div class="tab" data-tab="w2h">5W2H</div>
    <div class="tab" data-tab="whys">5 Porquês</div>
  </nav>

  <!-- KANBAN -->
  <section id="kanban" class="page active">
    <div class="board">
      <div class="col"><div class="col-title">Em Análise</div><div class="dropzone" data-col="emAnalise"></div></div>
      <div class="col"><div class="col-title">A Fazer</div><div class="dropzone" data-col="aFazer"></div></div>
      <div class="col"><div class="col-title">Fazendo</div><div class="dropzone" data-col="fazendo"></div></div>
      <div class="col"><div class="col-title">Concluído</div><div class="dropzone" data-col="concluido"></div></div>
    </div>
  </section>

  <!-- SWOT -->
  <section id="swot" class="page">
    <textarea placeholder="Forças (S)"></textarea>
    <textarea placeholder="Fraquezas (W)"></textarea>
    <textarea placeholder="Oportunidades (O)"></textarea>
    <textarea placeholder="Ameaças (T)"></textarea>
  </section>

  <!-- 5W2H -->
  <section id="w2h" class="page">
    <input placeholder="What (O quê)" />
    <input placeholder="Why (Por quê)" />
    <input placeholder="Where (Onde)" />
    <input type="date" />
    <input placeholder="Who (Quem)" />
    <input placeholder="How (Como)" />
    <input placeholder="How much (Quanto)" />
  </section>

  <!-- 5 Porquês -->
  <section id="whys" class="page">
    <input placeholder="Problema" />
    <input placeholder="Por quê 1" />
    <input placeholder="Por quê 2" />
    <input placeholder="Por quê 3" />
    <input placeholder="Por quê 4" />
    <input placeholder="Por quê 5" />
    <textarea placeholder="Causa raiz"></textarea>
  </section>

  <div class="footer">© 2025 Central de Análise – Almoxarifado</div>

  <script>
    // Alternar abas
    document.querySelectorAll('.tab').forEach(tab=>{
      tab.onclick=()=>{
        document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
        document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
        tab.classList.add('active');
        document.getElementById(tab.dataset.tab).classList.add('active');
      }
    });
    // Kanban exemplo
    document.getElementById("addTaskBtn").onclick=()=>{
      const task=document.createElement("div");
      task.className="card";
      task.textContent="Novo cartão";
      document.querySelector('.dropzone[data-col="emAnalise"]').appendChild(task);
    };
  </script>
</body>
</html>
