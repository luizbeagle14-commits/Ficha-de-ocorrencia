<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Aula Interativa: Conferência — Recebimento & Expedição</title>
<style>
:root{
  --bg:#f7fbff; --card:#ffffff; --accent:#0b6cf6;
  --muted:#6b7280; --good:#0a8a5f; --bad:#d9534f;
}
body{font-family:Inter,system-ui,sans-serif;background:linear-gradient(180deg,#eaf4ff,#f7fbff);margin:0;padding:24px;color:#0f172a}
.container{max-width:980px;margin:auto}
header{display:flex;gap:16px;align-items:center;margin-bottom:18px}
h1{margin:0;font-size:1.6rem}
.meta{color:var(--muted);font-size:.95rem}
.card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(11,108,246,0.06);margin-bottom:14px}
.grid{display:grid;grid-template-columns:1fr 360px;gap:14px}
.full{grid-column:1/-1}
table{width:100%;border-collapse:collapse;margin-top:8px}
th,td{padding:8px;border-bottom:1px solid #eef2ff;text-align:left}
th{background:#fbfdff;font-weight:600}
.btn{display:inline-block;padding:8px 12px;border-radius:8px;background:var(--accent);color:white;text-decoration:none;cursor:pointer;border:none}
.small{font-size:.9rem;color:var(--muted)}
.quiz-q{margin:10px 0;padding:12px;border-radius:10px;background:#f8fbff}
.explanation{padding:12px;border-left:4px solid #e6eefc;background:#fbfdff;margin-top:8px}
.result{margin-top:10px;padding:12px;border-radius:8px}
.ok{color:var(--good);font-weight:700}
.ko{color:var(--bad);font-weight:700}
.footer{font-size:.9rem;color:var(--muted);margin-top:8px}
details summary{cursor:pointer}
.checklist-table th,.checklist-table td{font-size:.95rem}
@media (max-width:920px){.grid{grid-template-columns:1fr}}
fieldset{border:none;padding:0;margin:0}
input,textarea,select{width:100%;padding:8px;margin-top:4px;border:1px solid #d1d5db;border-radius:6px;font-family:inherit}
</style>
</head>
<body>
<div class="container">
<header>
  <div>
    <h1>Conferência — Recebimento & Expedição (Aula Interativa)</h1>
    <div class="meta">Professor: Luiz Eduardo Peixoto Borges | Atividade: Quiz e Caso Prático</div>
  </div>
</header>

<section class="card">
  <h2>Objetivos da Aula</h2>
  <ul>
    <li>Compreender a importância da conferência documental e física.</li>
    <li>Aprender a registrar divergências e avarias corretamente.</li>
    <li>Simular um caso real de recebimento e comunicação com fornecedor.</li>
  </ul>
</section>

<section class="card full">
  <h3>Quiz — Teste seus Conhecimentos</h3>
  <form id="quizForm">
    <div class="quiz-q">
      <strong>1.</strong> Ao notar divergência na quantidade recebida, você deve:
      <div><label><input type="radio" name="q1" value="a"> a) Assinar e corrigir no estoque.</label></div>
      <div><label><input type="radio" name="q1" value="b"> b) Devolver sem registrar.</label></div>
      <div><label><input type="radio" name="q1" value="c"> c) Registrar divergência, fotografar e comunicar fornecedor.</label></div>
      <div><label><input type="radio" name="q1" value="d"> d) Completar com estoque interno.</label></div>
    </div>

    <div class="quiz-q">
      <strong>2.</strong> O DANFE é:
      <div><label><input type="radio" name="q2" value="a"> a) A própria NF-e digital.</label></div>
      <div><label><input type="radio" name="q2" value="b"> b) Documento auxiliar impresso que representa a NF-e.</label></div>
      <div><label><input type="radio" name="q2" value="c"> c) Um CT-e (Conhecimento de Transporte).</label></div>
      <div><label><input type="radio" name="q2" value="d"> d) Documento apenas de exportação.</label></div>
    </div>

    <div class="quiz-q">
      <strong>3.</strong> Para reduzir erros de expedição:
      <div><label><input type="radio" name="q3" value="b"> a) Conferir pedido x nota x palete com código de barras.</label></div>
      <div><label><input type="radio" name="q3" value="a"> b) Fazer picking sem dupla conferência.</label></div>
      <div><label><input type="radio" name="q3" value="c"> c) Embalar sem checar itens.</label></div>
      <div><label><input type="radio" name="q3" value="d"> d) Deixar conferência para o motorista.</label></div>
    </div>

    <div class="quiz-q">
      <strong>4.</strong> Ao encontrar embalagem amassada:
      <div><label><input type="radio" name="q4" value="a"> a) Aceitar sem registrar.</label></div>
      <div><label><input type="radio" name="q4" value="b"> b) Fotografar, registrar e isolar a carga.</label></div>
      <div><label><input type="radio" name="q4" value="c"> c) Corrigir com fita e armazenar.</label></div>
      <div><label><input type="radio" name="q4" value="d"> d) Substituir produto sem registro.</label></div>
    </div>

    <div class="quiz-q">
      <strong>5.</strong> O lançamento no sistema deve ser feito:
      <div><label><input type="radio" name="q5" value="a"> a) Sempre de imediato.</label></div>
      <div><label><input type="radio" name="q5" value="b"> b) Após conferência e resolução de divergências.</label></div>
      <div><label><input type="radio" name="q5" value="c"> c) Quando o gerente lembrar.</label></div>
      <div><label><input type="radio" name="q5" value="d"> d) Nunca registrar digitalmente.</label></div>
    </div>

    <button type="button" class="btn" onclick="corrigir()">Corrigir</button>
    <button type="button" class="btn" style="background:#6b7280" onclick="resetQuiz()">Refazer</button>
  </form>

  <div id="result" class="result" style="display:none"></div>

  
    
<section class="card full">
  <h3>🧩 Caso Prático — Simulação Real</h3>
  <p><strong>Situação:</strong> Você recebeu uma carga da <em>Distribuidora Alfa Ltda.</em> referente ao Pedido nº 2358.</p>
  <table>
    <tr><th>Produto</th><th>Qtde NF</th><th>Qtde Recebida</th><th>Observações</th></tr>
    <tr><td>Caixa de Parafuso 3/8”</td><td>200</td><td>190</td><td>10 caixas amassadas, 2 rasgadas</td></tr>
    <tr><td>Porca 3/8” zincada</td><td>300</td><td>300</td><td>OK</td></tr>
    <tr><td>Arruela 3/8”</td><td>100</td><td>100</td><td>OK</td></tr>
  </table>
  <p>Identifique as ações corretas: registrar divergência, fotografar avarias, comunicar transportadora e fornecedor.</p>

  <details>
    <summary><strong>📋 Preencher Ficha de Ocorrência (clique para abrir)</strong></summary>
    <form style="margin-top:12px">
      <fieldset>
        <label>Data do Recebimento:</label>
        <input type="date" />
        <label>Fornecedor:</label>
        <input type="text" value= >
        <label>Pedido de Compra nº:</label>
        <input type="text" value= >
        <label>Nota Fiscal nº:</label>
        <input type="text" value= >
        <label>Descrição da Ocorrência:</label>
        <textarea rows="3"> </textarea>
        <label>Tipo:</label>
        <select><option>Divergência de quantidade</option><option>Avaria física</option><option>Erro documental</option></select>
        <label>Ações tomadas:</label>
        <textarea rows="3"> </textarea>
        <label>Responsável:</label>
        <input type="text" placeholder="Nome do conferente" />
      </fieldset>
      <button class="btn" type="button">Salvar / Simular envio</button>
    </form>
  </details>

  <details style="margin-top:8px">
    <summary><strong>📧 Modelo de Comunicação com Fornecedor</strong></summary>
    <div style="margin-top:10px">
      <p><strong>Assunto:</strong> Divergência e Avaria — Pedido nº  / NF nº </p>
      <p>Prezados,</p>
      <p>Durante a conferência da carga recebida em [data], identificamos:</p>
      <ul>
        <li>Produto:</li>
        <li>Divergência:</li>
        <li>Avaria:</li>
      </ul>
      <p>Carga isolada em quarentena. Solicitamos orientação quanto ao procedimento de substituição ou crédito.</p>
      <p>Atenciosamente,<br><strong>[Seu nome]</strong> — Conferente Logístico<br>LogisCenter Distribuição</p>
    </div><textarea rows="15"> </textarea>
  </details>
</section>

<script>
function corrigir(){
  const respostas={q1:'c',q2:'b',q3:'b',q4:'b',q5:'b'};
  let acertos=0,feedback=[];
  for(let i=1;i<=5;i++){
    const val=document.querySelector('input[name="q'+i+'"]:checked');
    if(!val){feedback.push('Q'+i+': sem resposta');continue;}
    if(val.value===respostas['q'+i]){acertos++;feedback.push('Q'+i+': ✅ Correta');}
    else feedback.push('Q'+i+': ❌ Incorreta (Correta: '+respostas['q'+i]+')');
  }
  const r=document.getElementById('result');
  r.style.display='block';
  r.innerHTML='<strong>Resultado:</strong> '+acertos+'/5'+
  '<ul>'+feedback.map(f=>'<li>'+f+'</li>').join('')+'</ul>';
  window.scrollTo({top:r.offsetTop-20,behavior:'smooth'});
}
function resetQuiz(){
  document.getElementById('quizForm').reset();
  const r=document.getElementById('result');
  r.style.display='none';r.innerHTML='';
}
</script>
</body>
</html>
