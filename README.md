# organizando-meu-dinheiro
Organizador financeiro pessoal para controle de gastos, economias e metas

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meu Controle Financeiro</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="topo">
  <div>
    <h1>MY FINANCE</h1>
    <p>Seu dinheiro sob seu controle.</p>
  </div>
  <span>FINANÇAS PESSOAIS</span>
</header>

<main>
  <section class="boas-vindas">
    <h2>Visão geral</h2>
    <p>Acompanhe sua vida financeira.</p>
  </section>

  <section class="configuracao painel">
    <h3>Meu saldo inicial / extrato bancário</h3>
    <p>Informe o saldo da sua conta no início do controle.</p>
    <div class="linha">
      <input id="saldoInicial" type="number"
        min="0" step="0.01" placeholder="Saldo em R$">
      <button id="salvarSaldo">Salvar saldo</button>
    </div>
    <small id="avisoSaldo"></small>
  </section>

  <section class="cards">
    <div class="card principal">
      <span>Saldo disponível</span>
      <h2 id="saldoAtual">R$ 0,00</h2>
    </div>

    <div class="card">
      <span>Total de receitas</span>
      <h2 id="totalReceitas">R$ 0,00</h2>
    </div>

    <div class="card">
      <span>Total de despesas</span>
      <h2 id="totalDespesas">R$ 0,00</h2>
    </div>
  </section>

  <section class="painel">
    <h3>Adicionar movimentação</h3>

    <form id="formulario">
      <input id="descricao" type="text"
        placeholder="Descrição (ex: Salário)" required>

      <input id="valor" type="number"
        min="0.01" step="0.01" placeholder="Valor R$" required>

      <select id="tipo">
        <option value="receita">Receita / Salário</option>
        <option value="despesa">Despesa / Compra</option>
      </select>

      <select id="categoria">
        <option value="Salário">Salário</option>
        <option value="Extra">Renda extra</option>
        <option value="Alimentação">Alimentação</option>
        <option value="Moradia">Moradia</option>
        <option value="Transporte">Transporte</option>
        <option value="Lazer">Lazer</option>
        <option value="Compras">Compras</option>
        <option value="Saúde">Saúde</option>
        <option value="Contas">Contas</option>
        <option value="Outros">Outros</option>
      </select>

      <input id="data" type="date" required>

      <button type="submit" id="botaoAdicionar">
        + Adicionar movimentação
      </button>
    </form>
  </section>

  <section class="painel">
    <div class="titulo-linha">
      <h3>Histórico financeiro</h3>
      <select id="filtro">
        <option value="todos">Todas</option>
        <option value="receita">Receitas</option>
        <option value="despesa">Despesas</option>
      </select>
    </div>

    <div id="lista">
      <p>Nenhuma movimentação cadastrada.</p>
    </div>
  </section>

  <section class="painel">
    <h3>🎯 Minha meta financeira</h3>

    <input id="nomeMeta" type="text"
      placeholder="Ex: Viagem, carro, reserva...">

    <input id="valorMeta" type="number"
      min="0.01" step="0.01" placeholder="Valor da meta">

    <button id="salvarMeta">Salvar minha meta</button>

    <div id="progressoMeta"></div>
  </section>

  <section class="painel">
    <h3>Resumo do mês</h3>
    <p id="mesAtual"></p>
    <div class="resumo-mes">
      <p>Receitas: <strong id="receitasMes">R$ 0,00</strong></p>
      <p>Despesas: <strong id="despesasMes">R$ 0,00</strong></p>
      <p>Resultado: <strong id="resultadoMes">R$ 0,00</strong></p>
    </div>
  </section>
</main>

<footer>
  <p>MY FINANCE © 2026 — Organização é liberdade.</p>
</footer>

<script src="script.js"></script>
</body>
</html>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap');

:root {
  --preto: #171714;
  --bege: #e9dfcd;
  --bege-escuro: #c8b99e;
  --branco: #ffffff;
  --cinza: #77736c;
  --verde: #52765c;
  --vermelho: #a34e46;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'DM Sans', sans-serif;
  background: #f3eee5;
  color: var(--preto);
}

.topo {
  background: var(--preto);
  color: var(--branco);
  padding: 30px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
}

.topo h1 {
  font-family: 'Playfair Display', serif;
  letter-spacing: 3px;
  font-size: 28px;
}

.topo p {
  color: var(--bege);
  margin-top: 5px;
}

.topo span {
  font-size: 11px;
  letter-spacing: 2px;
  color: var(--bege);
}

main {
  max-width: 1100px;
  margin: 35px auto;
  padding: 0 20px;
}

.boas-vindas {
  margin-bottom: 25px;
}

.boas-vindas h2 {
  font-family: 'Playfair Display', serif;
  font-size: 30px;
}

.boas-vindas p {
  color: var(--cinza);
  margin-top: 6px;
}

.painel, .card {
  background: var(--branco);
  border-radius: 14px;
  padding: 24px;
  box-shadow: 0 4px 18px #00000008;
}

.painel {
  margin-bottom: 22px;
}

.painel h3 {
  font-size: 18px;
  margin-bottom: 16px;
}

.configuracao p {
  color: var(--cinza);
  font-size: 14px;
  margin-bottom: 15px;
}

.linha {
  display: flex;
  gap: 10px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin: 22px 0;
}

.card span {
  color: var(--cinza);
  font-size: 14px;
}

.card h2 {
  font-size: 25px;
  margin-top: 13px;
  overflow-wrap: anywhere;
}

.card.principal {
  background: var(--preto);
  color: white;
}

.card.principal span {
  color: var(--bege);
}

.card.principal h2 {
  color: var(--bege);
}

input, select {
  width: 100%;
  padding: 14px;
  border: 1px solid #ddd5c9;
  background: #fcfaf7;
  border-radius: 8px;
  font-family: inherit;
  font-size: 14px;
  color: var(--preto);
  outline: none;
  min-width: 0;
}

input:focus, select:focus {
  border-color: #9c896c;
}

form {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 13px;
}

button {
  background: var(--preto);
  color: white;
  border: none;
  padding: 14px 18px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-family: inherit;
}

button:hover {
  background: #39362f;
}

form button {
  grid-column: span 2;
}

.titulo-linha {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
}

.titulo-linha select {
  max-width: 150px;
}

.movimento {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  border-bottom: 1px solid #eee9e1;
  padding: 15px 0;
}

.movimento p {
  color: var(--cinza);
  font-size: 12px;
  margin-top: 5px;
}

.movimento .receita {
  color: var(--verde);
}

.movimento .despesa {
  color: var(--vermelho);
}

.acoes {
  display: flex;
  align-items: center;
  gap: 6px;
}

.acoes button {
  padding: 8px 10px;
  font-size: 12px;
}

.acoes .excluir {
  background: #eee9e1;
  color: var(--preto);
}

small {
  display: block;
  margin-top: 10px;
  color: var(--verde);
}

#nomeMeta, #valorMeta {
  margin-bottom: 12px;
}

#progressoMeta {
  margin-top: 18px;
  line-height: 1.8;
}

progress {
  width: 100%;
  height: 15px;
  accent-color: var(--preto);
}

.resumo-mes p {
  padding: 12px 0;
  border-bottom: 1px solid #eee9e1;
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

#mesAtual {
  color: var(--cinza);
  margin-bottom: 10px;
  text-transform: capitalize;
}

footer {
  background: var(--preto);
  color: var(--bege);
  padding: 25px;
  text-align: center;
  font-size: 13px;
}

@media (max-width: 650px) {
  .topo {
    align-items: flex-start;
    flex-direction: column;
  }

  .cards {
    grid-template-columns: 1fr;
  }

  form {
    grid-template-columns: 1fr;
  }

  form button {
    grid-column: span 1;
  }

  .linha {
    flex-direction: column;
  }

  .movimento {
    flex-wrap: wrap;
  }

  .titulo-linha {
    align-items: flex-start;
  }
}
const $ = id => document.getElementById(id);

const moeda = valor => valor.toLocaleString("pt-BR", {
  style: "currency",
  currency: "BRL"
});

let saldoInicial = Number(
  localStorage.getItem("saldoInicial") || 0
);

let movimentacoes = JSON.parse(
  localStorage.getItem("movimentacoes") || "[]"
);

let meta = JSON.parse(
  localStorage.getItem("meta") || "null"
);

const hoje = new Date();
const dataLocal = [
  hoje.getFullYear(),
  String(hoje.getMonth() + 1).padStart(2, "0"),
  String(hoje.getDate()).padStart(2, "0")
].join("-");

$("data").value = dataLocal;

function salvarDados() {
  localStorage.setItem("saldoInicial", saldoInicial);
  localStorage.setItem(
    "movimentacoes",
    JSON.stringify(movimentacoes)
  );
  localStorage.setItem("meta", JSON.stringify(meta));
}

function calcularSaldo() {
  return movimentacoes.reduce((total, item) => {
    return total +
      (item.tipo === "receita" ? item.valor : -item.valor);
  }, saldoInicial);
}

function atualizarPainel() {
  const receitas = movimentacoes
    .filter(item => item.tipo === "receita")
    .reduce((total, item) => total + item.valor, 0);

  const despesas = movimentacoes
    .filter(item => item.tipo === "despesa")
    .reduce((total, item) => total + item.valor, 0);

  $("saldoAtual").textContent = moeda(calcularSaldo());
  $("totalReceitas").textContent = moeda(receitas);
  $("totalDespesas").textContent = moeda(despesas);
}

$("salvarSaldo").addEventListener("click", () => {
  const valor = Number($("saldoInicial").value);

  if ($("saldoInicial").value.trim() === "" ||
      !Number.isFinite(valor)) {
    alert("Informe um saldo válido.");
    return;
  }

  saldoInicial = valor;
  salvarDados();
  atualizarTudo();

  $("avisoSaldo").textContent = "Saldo inicial atualizado!";
});

$("formulario").addEventListener("submit", event => {
  event.preventDefault();

  const descricao = $("descricao").value.trim();
  const valor = Number($("valor").value);
  const tipo = $("tipo").value;
  const categoria = $("categoria").value;
  const data = $("data").value;

  if (!descricao || !data ||
      !Number.isFinite(valor) || valor <= 0) {
    alert("Preencha todos os campos corretamente.");
    return;
  }

  movimentacoes.unshift({
    id: Date.now() + Math.random(),
    descricao,
    valor,
    tipo,
    categoria,
    data
  });

  salvarDados();
  atualizarTudo();

  $("formulario").reset();
  $("data").value = dataLocal;
});

function mostrarHistorico() {
  const lista = $("lista");
  lista.replaceChildren();

  const filtro = $("filtro").value;

  const itens = movimentacoes.filter(item =>
    filtro === "todos" || item.tipo === filtro
  );

  if (itens.length === 0) {
    lista.textContent = "Nenhuma movimentação encontrada.";
    return;
  }

  itens.forEach(item => {
    const linha = document.createElement("div");
    linha.className = "movimento";

    const info = document.createElement("div");

    const nome = document.createElement("strong");
    nome.textContent = item.descricao;

    const detalhes = document.createElement("p");
    detalhes.textContent =
      `${item.categoria} • ${item.data.split("-").reverse().join("/")}`;

    info.append(nome, detalhes);

    const valor = document.createElement("strong");
    valor.className = item.tipo;
    valor.textContent =
      (item.tipo === "receita" ? "+ " : "- ") +
      moeda(item.valor);

    const acoes = document.createElement("div");
    acoes.className = "acoes";

    const editar = document.createElement("button");
    editar.textContent = "Editar";

    editar.addEventListener("click", () => editarMovimento(item.id));

    const excluir = document.createElement("button");
    excluir.textContent = "Excluir";
    excluir.className = "excluir";

    excluir.addEventListener("click", () => {
      if (!confirm("Deseja excluir esta movimentação?")) return;

      movimentacoes = movimentacoes.filter(
        movimento => movimento.id !== item.id
      );

      salvarDados();
      atualizarTudo();
    });

    acoes.append(editar, excluir);
    linha.append(info, valor, acoes);
    lista.appendChild(linha);
  });
}

function editarMovimento(id) {
  const item = movimentacoes.find(m => m.id === id);
  if (!item) return;

  const descricao = prompt("Descrição:", item.descricao);
  if (descricao === null) return;

  const valorTexto = prompt("Valor em reais:", item.valor);
  if (valorTexto === null) return;

  const valor = Number(valorTexto.replace(",", "."));

  if (!descricao.trim() || !Number.isFinite(valor) || valor <= 0) {
    alert("Informações inválidas.");
    return;
  }

  item.descricao = descricao.trim();
  item.valor = valor;

  salvarDados();
  atualizarTudo();
}

$("filtro").addEventListener("change", mostrarHistorico);

function mostrarMeta() {
  const area = $("progressoMeta");
  area.replaceChildren();

  if (!meta) {
    area.textContent = "Você ainda não cadastrou uma meta.";
    return;
  }

  const saldo = Math.max(0, calcularSaldo());

  const percentual = Math.min(
    100,
    Math.max(0, saldo / meta.valor * 100)
  );

  const titulo = document.createElement("strong");
  titulo.textContent = meta.nome;

  const texto = document.createElement("p");
  texto.textContent =
    `${moeda(saldo)} de ${moeda(meta.valor)}`;

  const barra = document.createElement("progress");
  barra.max = 100;
  barra.value = percentual;

  const porcentagem = document.createElement("p");
  porcentagem.textContent =
    `${percentual.toFixed(1)}% da meta alcançada`;

  area.append(titulo, texto, barra, porcentagem);
}

$("salvarMeta").addEventListener("click", () => {
  const nome = $("nomeMeta").value.trim();
  const valor = Number($("valorMeta").value);

  if (!nome || !Number.isFinite(valor) || valor <= 0) {
    alert("Preencha o nome e o valor da meta.");
    return;
  }

  meta = { nome, valor };

  salvarDados();
  mostrarMeta();
});

function resumoMensal() {
  const mes = dataLocal.slice(0, 7);

  const itens = movimentacoes.filter(
    item => item.data.startsWith(mes)
  );

  const receitas = itens
    .filter(item => item.tipo === "receita")
    .reduce((total, item) => total + item.valor, 0);

  const despesas = itens
    .filter(item => item.tipo === "despesa")
    .reduce((total, item) => total + item.valor, 0);

  $("mesAtual").textContent =
    hoje.toLocaleDateString("pt-BR", {
      month: "long",
      year: "numeric"
    });

  $("receitasMes").textContent = moeda(receitas);
  $("despesasMes").textContent = moeda(despesas);
  $("resultadoMes").textContent = moeda(receitas - despesas);
}

function atualizarTudo() {
  atualizarPainel();
  mostrarHistorico();
  mostrarMeta();
  resumoMensal();
}

$("saldoInicial").value = saldoInicial;

atualizarTudo();


