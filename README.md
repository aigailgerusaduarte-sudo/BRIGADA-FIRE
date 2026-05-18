<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ChatGrid - Brigada de Incêndio</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', sans-serif;
    }body {
  background: linear-gradient(135deg, #eef2f7, #d9e2ec);
  color: #1f2937;
  padding: 24px;
}

header {
  background: linear-gradient(135deg, #7f1d1d, #b91c1c);
  color: white;
  padding: 30px;
  border-radius: 20px;
  margin-bottom: 25px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.25);
  text-align: center;
}

header h1 {
  font-size: 32px;
  margin-bottom: 8px;
}

header p {
  opacity: 0.9;
  font-size: 16px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
  gap: 24px;
}

.card {
  background: rgba(255,255,255,0.95);
  border-radius: 22px;
  padding: 24px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  backdrop-filter: blur(5px);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
}

.card h2 {
  color: #991b1b;
  margin-bottom: 18px;
  font-size: 22px;
  border-bottom: 2px solid #fee2e2;
  padding-bottom: 10px;
}

label {
  display: block;
  margin-top: 12px;
  margin-bottom: 6px;
  font-weight: 600;
  color: #374151;
}

input, select, textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  font-size: 14px;
  background: #f9fafb;
  transition: 0.2s;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #dc2626;
  box-shadow: 0 0 0 3px rgba(220,38,38,0.2);
}

textarea {
  resize: vertical;
}

button {
  margin-top: 18px;
  background: linear-gradient(135deg, #b91c1c, #dc2626);
  color: white;
  border: none;
  padding: 14px;
  width: 100%;
  border-radius: 14px;
  cursor: pointer;
  font-size: 15px;
  font-weight: bold;
  transition: 0.3s;
  box-shadow: 0 5px 15px rgba(220,38,38,0.25);
}

button:hover {
  transform: scale(1.02);
  opacity: 0.95;
}

.btn-secondary {
  background: linear-gradient(135deg, #1e3a8a, #2563eb);
  box-shadow: 0 5px 15px rgba(37,99,235,0.25);
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 18px;
  overflow: hidden;
  border-radius: 14px;
}

table th,
table td {
  padding: 14px;
  text-align: left;
  border-bottom: 1px solid #e5e7eb;
}

table th {
  background: #991b1b;
  color: white;
  font-size: 14px;
}

table tr:nth-child(even) {
  background: #f9fafb;
}

.status-ok {
  color: #15803d;
  font-weight: bold;
}

.status-alerta {
  color: #d97706;
  font-weight: bold;
}

.status-critico {
  color: #dc2626;
  font-weight: bold;
}

.footer {
  margin-top: 30px;
  text-align: center;
  color: #4b5563;
  font-size: 14px;
}

.report-box {
  background: #f3f4f6;
  padding: 16px;
  border-radius: 14px;
  margin-top: 15px;
  line-height: 1.7;
  border-left: 5px solid #dc2626;
}

  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body><header>
  <h1>🔥 ChatGrid - Brigada de Incêndio</h1>
  <p>Controle de Equipamentos, Auditoria e Inspeção de Segurança</p>
</header><div class="grid">  <div class="card">
    <h2>📋 Cadastro de Equipamento</h2><label>Categoria do Equipamento</label>
<select id="tipo">
  <option>Extintor Classe A - Água Pressurizada</option>
  <option>Extintor Classe B - Espuma Mecânica</option>
  <option>Extintor Classe C - CO₂</option>
  <option>Extintor Classe D - Pó Especial</option>
  <option>Extintor Classe K - Acetato de Potássio</option>
  <option>Extintor ABC - Pó Químico Seco</option>
  <option>Extintor CO₂</option>
  <option>Hidrante</option>
  <option>Mangueira</option>
  <option>Alarme de Incêndio</option>
  <option>Sprinkler</option>
  <option>Luminária de Emergência</option>
  <option>Placa de Sinalização</option>
  <option>Detector de Fumaça</option>
  <option>Porta Corta-Fogo</option>
  <option>Central de Alarme</option>
  <option>Kit de Primeiros Socorros</option>
</select>

<label>Código do Equipamento</label>
<input type="text" id="codigo" placeholder="Ex: EXT-001" />

<label>Setor / Área de Instalação</label>
<input type="text" id="local" placeholder="Ex: Corredor Principal, Sala Elétrica, Cozinha Industrial" />

<label>Altura da Instalação</label>
<input type="text" id="altura" placeholder="Ex: 1,60m" />

<label>Sinalização Adequada?</label>
<select id="sinalizacao">
  <option>Sim</option>
  <option>Não</option>
</select>

<label>Data da Inspeção</label>
<input type="date" id="data" />

<label>Nível de Conformidade</label>
<select id="status">
  <option>OK</option>
  <option>Alerta</option>
  <option>Crítico</option>
</select>

<label>Responsável pela Inspeção</label>
<input type="text" id="inspetor" placeholder="Nome do inspetor" />

<label>Observações Técnicas</label>
<textarea id="obs" rows="4" placeholder="Digite observações..."></textarea>

<button onclick="adicionarEquipamento()">Adicionar Equipamento</button>

  </div>  <div class="card">
    <h2>🚒 Auditoria da Brigada</h2><label>Nome do Brigadista</label>
<input type="text" id="brigadista" placeholder="Nome completo" />

<label>Treinamento Atualizado?</label>
<select id="treinamento">
  <option>Sim</option>
  <option>Não</option>
</select>

<label>EPI Completo?</label>
<select id="epi">
  <option>Sim</option>
  <option>Não</option>
</select>

<label>Observações da Auditoria</label>
<textarea id="auditoriaObs" rows="4"></textarea>

<button onclick="salvarAuditoria()">Salvar Auditoria</button>

  </div></div><div class="card" style="margin-top:20px;">
  <h2>📊 Relatório Profissional de Equipamentos</h2>  <table>
    <thead>
      <tr>
        <th>Código</th>
        <th>Equipamento</th>
        <th>Área</th>
        <th>Instalação</th>
        <th>Data</th>
        <th>Status</th>
        <th>Observação Técnica</th>
      </tr>
    </thead>
    <tbody id="tabelaEquipamentos"></tbody>
  </table>  <button class="btn-secondary" onclick="gerarRelatorioEquipamentos()">
    📄 Gerar Relatório Técnico Completo
  </button>  <button onclick="baixarPDFEquipamentos()">
    ⬇️ Exportar Relatório em PDF
  </button>  <div class="report-box" id="relatorioEquipamentos">
    Nenhum relatório gerado.
  </div>
</div><div class="card" style="margin-top:20px;">
  <h2>🧯 Relatório de Auditoria</h2>  <table>
    <thead>
      <tr>
        <th>Brigadista</th>
        <th>Treinamento</th>
        <th>EPI</th>
        <th>Observações</th>
      </tr>
    </thead>
    <tbody id="tabelaAuditoria"></tbody>
  </table>  <button class="btn-secondary" onclick="gerarRelatorioAuditoria()">
    📄 Gerar Relatório de Auditoria
  </button>  <button onclick="baixarPDFAuditoria()">
    ⬇️ Exportar Auditoria em PDF
  </button>  <div class="report-box" id="relatorioAuditoria">
    Nenhum relatório gerado.
  </div>
</div><div class="footer">
  <p>Sistema de Auditoria e Controle de Combate a Incêndio</p>
</div><script>
  function adicionarEquipamento() {
    const tipo = document.getElementById('tipo').value;
    const codigo = document.getElementById('codigo').value;
    const local = document.getElementById('local').value;
    const altura = document.getElementById('altura').value;
    const sinalizacao = document.getElementById('sinalizacao').value;
    const data = document.getElementById('data').value;
    const status = document.getElementById('status').value;
    const inspetor = document.getElementById('inspetor').value;
    const obs = document.getElementById('obs').value;

    if (!codigo || !local || !altura || !data || !inspetor) {
      alert('Preencha todos os campos obrigatórios!');
      return;
    }

    let classe = '';

    if (status === 'OK') classe = 'status-ok';
    if (status === 'Alerta') classe = 'status-alerta';
    if (status === 'Crítico') classe = 'status-critico';

    const tabela = document.getElementById('tabelaEquipamentos');

    console.log('Novo equipamento cadastrado:', {
      codigo,
      tipo,
      local,
      altura,
      sinalizacao,
      data,
      status,
      inspetor
    });

    const novaLinha = document.createElement('tr');

    novaLinha.innerHTML = `
      <td>${codigo}</td>
      <td>${tipo}</td>
      <td>${local}</td>
      <td>${altura} | Sinalização: ${sinalizacao}</td>
      <td>${data}</td>
      <td class="${classe}">${status}</td>
      <td>
        ${obs}<br>
        <strong>Inspetor:</strong> ${inspetor}
      </td>
    `;

    tabela.appendChild(novaLinha);

    document.getElementById('codigo').value = '';
    document.getElementById('local').value = '';
    document.getElementById('altura').value = '';
    document.getElementById('data').value = '';
    document.getElementById('inspetor').value = '';
    document.getElementById('obs').value = '';

    alert('Equipamento cadastrado com sucesso!');
  }

  function salvarAuditoria() {
    const brigadista = document.getElementById('brigadista').value;
    const treinamento = document.getElementById('treinamento').value;
    const epi = document.getElementById('epi').value;
    const obs = document.getElementById('auditoriaObs').value;

    if (!brigadista) {
      alert('Digite o nome do brigadista!');
      return;
    }

    const tabela = document.getElementById('tabelaAuditoria');

    tabela.innerHTML += `
      <tr>
        <td>${brigadista}</td>
        <td>${treinamento}</td>
        <td>${epi}</td>
        <td>${obs}</td>
      </tr>
    `;

    document.getElementById('brigadista').value = '';
    document.getElementById('auditoriaObs').value = '';

    alert('Auditoria registrada com sucesso!');
  }

  function gerarRelatorioEquipamentos() {
    const linhas = document.querySelectorAll('#tabelaEquipamentos tr');

    console.log('Equipamentos cadastrados encontrados:', linhas.length);

    if (linhas.length === 0) {
      alert('Nenhum equipamento cadastrado!');
      return;
    }

    let relatorio = `
      <strong>RELATÓRIO TÉCNICO DE INSPEÇÃO</strong><br><br>
      Total de Equipamentos Inspecionados: ${linhas.length}<br>
      Sistema: ChatGrid Fire Control<br>
      Tipo de Relatório: Auditoria Técnica Preventiva<br>
      Emitido em: ${new Date().toLocaleString('pt-BR')}<br><br>
    `;

    linhas.forEach((linha, index) => {
      const colunas = linha.children;

      if (colunas.length < 7) {
        console.log('Linha ignorada por falta de colunas');
        return;
      }

      relatorio += `
        <strong>Equipamento ${index + 1}</strong><br>
        Código: ${colunas[0].innerText}<br>
        Tipo: ${colunas[1].innerText}<br>
        Área: ${colunas[2].innerText}<br>
        Instalação Técnica: ${colunas[3].innerText}<br>
        Data da Inspeção: ${colunas[4].innerText}<br>
        Conformidade: ${colunas[5].innerText}<br>
        Registro Técnico: ${colunas[6].innerText}<br><br>
      `;
    });

    document.getElementById('relatorioEquipamentos').innerHTML = relatorio;

    alert('Relatório técnico gerado com sucesso!');
  }

  function gerarRelatorioAuditoria() {
    const linhas = document.querySelectorAll('#tabelaAuditoria tr');

    if (linhas.length === 0) {
      alert('Nenhuma auditoria cadastrada!');
      return;
    }

    let relatorio = `
      <strong>RELATÓRIO DE AUDITORIA DA BRIGADA</strong><br><br>
      Total de Brigadistas Auditados: ${linhas.length}<br>
      Emitido em: ${new Date().toLocaleString('pt-BR')}<br><br>
    `;

    linhas.forEach((linha, index) => {
      const colunas = linha.querySelectorAll('td');

      relatorio += `
        <strong>Brigadista ${index + 1}</strong><br>
        Nome: ${colunas[0].innerText}<br>
        Treinamento Atualizado: ${colunas[1].innerText}<br>
        EPI Completo: ${colunas[2].innerText}<br>
        Observações: ${colunas[3].innerText}<br><br>
      `;
    });

    document.getElementById('relatorioAuditoria').innerHTML = relatorio;
  }

  async function baixarPDFEquipamentos() {
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF();

    const conteudo = document.getElementById('relatorioEquipamentos').innerText;

    if (!conteudo || conteudo.includes('Nenhum relatório')) {
      alert('Gere o relatório antes de exportar o PDF!');
      return;
    }

    doc.setFont('helvetica');
    doc.setFontSize(18);
    doc.text('Relatório Técnico de Equipamentos', 14, 20);

    doc.setFontSize(11);

    const linhas = doc.splitTextToSize(conteudo, 180);
    doc.text(linhas, 14, 35);

    doc.save('relatorio_equipamentos_chatgrid.pdf');

    alert('PDF dos equipamentos exportado com sucesso!');
  }

  async function baixarPDFAuditoria() {
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF();

    const conteudo = document.getElementById('relatorioAuditoria').innerText;

    if (!conteudo || conteudo.includes('Nenhum relatório')) {
      alert('Gere o relatório de auditoria antes de exportar o PDF!');
      return;
    }

    doc.setFont('helvetica');
    doc.setFontSize(18);
    doc.text('Relatório de Auditoria da Brigada', 14, 20);

    doc.setFontSize(11);

    const linhas = doc.splitTextToSize(conteudo, 180);
    doc.text(linhas, 14, 35);

    doc.save('relatorio_auditoria_chatgrid.pdf');

    alert('PDF da auditoria exportado com sucesso!');
  }
</script></body>
</html>
