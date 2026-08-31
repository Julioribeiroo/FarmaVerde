/* =========================================================
   FarmaVerde — lógica do site (catálogo, carrinho, formulários)
   Sem dependências externas. Carrinho persistido em localStorage.
   ========================================================= */

const CART_KEY = 'farmaverde_cart';

/* ---------- Ícones (SVG inline, sem imagens externas) ---------- */
const ICONS = {
  comprimido: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"><rect x="3" y="9.5" width="18" height="5" rx="2.5"/><line x1="12" y1="9.5" x2="12" y2="14.5"/></svg>`,
  gota: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3c3.2 4 5.5 7.4 5.5 10.2A5.5 5.5 0 0 1 12 18.7a5.5 5.5 0 0 1-5.5-5.5C6.5 10.4 8.8 7 12 3Z"/></svg>`,
  caixa: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M4 8.5 12 4l8 4.5v7L12 20l-8-4.5Z"/><path d="M4 8.5 12 13l8-4.5"/><line x1="12" y1="13" x2="12" y2="20"/></svg>`,
  pote: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="9" width="14" height="11" rx="2.5"/><path d="M5 9c0-2.5 1.5-4 3-4.5M19 9c0-2.5-1.5-4-3-4.5"/><line x1="8" y1="14" x2="16" y2="14"/></svg>`,
  frasco: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M10 3h4v3.2l3 3.8v9a2 2 0 0 1-2 2h-6a2 2 0 0 1-2-2v-9l3-3.8Z"/><line x1="9" y1="13.5" x2="15" y2="13.5"/></svg>`,
  spray: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="7" y="8" width="10" height="13" rx="2"/><path d="M10 8V5.5h4V8"/><path d="M16 5 19 3M17 7l3-.5M16 3.2l2 1.6"/></svg>`,
  cart: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="10" cy="20" r="1.3"/><circle cx="18" cy="20" r="1.3"/><path d="M2.5 3h2.4l2.1 12.2a2 2 0 0 0 2 1.6h8.6a2 2 0 0 0 2-1.6L21 7.5H6.1"/></svg>`,
  user: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="3.6"/><path d="M4.5 20c1.4-3.6 4.4-5.5 7.5-5.5s6.1 1.9 7.5 5.5"/></svg>`,
  check: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5 9.2 18 20 6"/></svg>`,
  plus: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>`,
  trash: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M4 7h16"/><path d="M9 7V4.8c0-.5.4-.8.9-.8h4.2c.5 0 .9.3.9.8V7"/><path d="M6 7l.8 12a2 2 0 0 0 2 1.9h6.4a2 2 0 0 0 2-1.9L18 7"/></svg>`,
  phone: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M6 3h3l1.4 4.3-2 1.6a12 12 0 0 0 6.7 6.7l1.6-2L21 15v3a2 2 0 0 1-2.2 2A17 17 0 0 1 4 5.2 2 2 0 0 1 6 3Z"/></svg>`,
  pin: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 21s7-6.4 7-11.8A7 7 0 0 0 5 9.2C5 14.6 12 21 12 21Z"/><circle cx="12" cy="9.2" r="2.4"/></svg>`,
  insta: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3.5" y="3.5" width="17" height="17" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r="1"/></svg>`,
  leaf: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M5 19c9 1.2 14-3.6 14-14C9.5 5 5 10 5 19Z"/><path d="M5 19c3-4 6-6.4 10.5-9.5"/></svg>`,
  emptyCart: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="10" cy="20" r="1"/><circle cx="18" cy="20" r="1"/><path d="M2.5 3h2.4l2.1 12.2a2 2 0 0 0 2 1.6h8.6a2 2 0 0 0 2-1.6L21 7.5H6.1"/><line x1="8" y1="18" x2="16" y2="18" stroke-dasharray="1 3"/></svg>`,
  shield: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3.5 19 6v6c0 5-3 8-7 9.5C8 20 5 17 5 12V6Z"/><path d="M9 12.2l2 2 4-4.2"/></svg>`
};

/* ---------- Catálogo de produtos ---------- */
const PRODUTOS = [
  { id: 'dipirona', nome: 'Dipirona Monoidratada 1g', desc: '20 comprimidos · Prati-Donaduzzi (genérico)', preco: 16.29, cat: 'medicamentos', tom: 'brand', icone: 'comprimido' },
  { id: 'soro', nome: 'Soro Fisiológico Sorimax', desc: '0,9% Cloreto de Sódio · 250ml', preco: 3.69, cat: 'medicamentos', tom: 'brand', icone: 'gota' },
  { id: 'cimegripe', nome: 'Cimegripe', desc: '20 cápsulas · alívio dos sintomas de gripe', preco: 9.70, cat: 'medicamentos', tom: 'brand', icone: 'caixa' },
  { id: 'novalgina', nome: 'Novalgina', desc: '20 comprimidos · analgésico e antitérmico', preco: 16.29, cat: 'medicamentos', tom: 'brand', icone: 'comprimido' },
  { id: 'dorflex', nome: 'Dorflex Uno', desc: '10 comprimidos · relaxante muscular', preco: 13.69, cat: 'medicamentos', tom: 'brand', icone: 'comprimido' },
  { id: 'cerave', nome: 'CeraVe Creme Hidratante', desc: '200g · pele seca a muito seca', preco: 30.49, cat: 'cosmeticos', tom: 'clay', icone: 'pote' },
  { id: 'shampoo-baby', nome: "Shampoo Johnson's Baby", desc: 'Cabelos claros · 400ml', preco: 17.59, cat: 'higiene', tom: 'accent', icone: 'frasco' },
  { id: 'bozzano', nome: 'Desodorante Bozzano', desc: 'Aerossol masculino Invisible · 150ml', preco: 8.79, cat: 'higiene', tom: 'accent', icone: 'spray' },
];

const CATEGORIAS = {
  todos: 'Todos',
  medicamentos: 'Medicamentos',
  higiene: 'Higiene',
  cosmeticos: 'Cosméticos'
};

const fmtPreco = (v) => v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

/* ---------- Carrinho (localStorage) ---------- */
function getCart(){
  try{
    return JSON.parse(localStorage.getItem(CART_KEY)) || {};
  }catch(e){ return {}; }
}
function saveCart(cart){
  localStorage.setItem(CART_KEY, JSON.stringify(cart));
  atualizarContadorCarrinho();
}
function addToCart(id, qty = 1){
  const cart = getCart();
  cart[id] = (cart[id] || 0) + qty;
  saveCart(cart);
}
function setQty(id, qty){
  const cart = getCart();
  if(qty <= 0){ delete cart[id]; } else { cart[id] = qty; }
  saveCart(cart);
  renderCarrinho();
}
function removeFromCart(id){
  const cart = getCart();
  delete cart[id];
  saveCart(cart);
  renderCarrinho();
}
function cartTotalItens(){
  const cart = getCart();
  return Object.values(cart).reduce((a,b) => a + b, 0);
}
function atualizarContadorCarrinho(){
  document.querySelectorAll('[data-cart-count]').forEach(el => {
    const n = cartTotalItens();
    el.textContent = n;
    el.style.display = n > 0 ? 'flex' : 'none';
  });
}

/* ---------- Toast ---------- */
let toastTimer;
function showToast(msg){
  const toast = document.getElementById('toast');
  if(!toast) return;
  toast.innerHTML = `${ICONS.check}<span>${msg}</span>`;
  toast.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('show'), 2200);
}

/* ---------- Renderização do catálogo (index.html) ---------- */
function renderProdutos(filtro = 'todos'){
  const grid = document.getElementById('grid-produtos');
  if(!grid) return;
  const lista = filtro === 'todos' ? PRODUTOS : PRODUTOS.filter(p => p.cat === filtro);

  grid.innerHTML = lista.map(p => `
    <article class="card-produto tone-${p.tom}">
      <div class="card-icon">${ICONS[p.icone]}</div>
      <div class="card-cat">${CATEGORIAS[p.cat]}</div>
      <h4>${p.nome}</h4>
      <p class="desc">${p.desc}</p>
      <div class="card-footer">
        <div class="price">${fmtPreco(p.preco)}<span>à vista</span></div>
        <button class="btn-add" data-id="${p.id}" aria-label="Adicionar ${p.nome} ao carrinho">${ICONS.plus}</button>
      </div>
    </article>
  `).join('');

  grid.querySelectorAll('.btn-add').forEach(btn => {
    btn.addEventListener('click', () => {
      const produto = PRODUTOS.find(p => p.id === btn.dataset.id);
      addToCart(produto.id, 1);
      btn.classList.add('added');
      btn.innerHTML = ICONS.check;
      showToast(`${produto.nome} adicionado ao carrinho`);
      setTimeout(() => {
        btn.classList.remove('added');
        btn.innerHTML = ICONS.plus;
      }, 900);
    });
  });
}

function initFiltros(){
  const filtros = document.getElementById('filtros');
  if(!filtros) return;
  filtros.addEventListener('click', (e) => {
    const chip = e.target.closest('.chip');
    if(!chip) return;
    filtros.querySelectorAll('.chip').forEach(c => c.classList.remove('is-active'));
    chip.classList.add('is-active');
    renderProdutos(chip.dataset.cat);
  });
}

/* ---------- Renderização do carrinho (carrinho.html) ---------- */
function renderCarrinho(){
  const lista = document.getElementById('lista-carrinho');
  if(!lista) return;
  const cart = getCart();
  const ids = Object.keys(cart);

  if(ids.length === 0){
    lista.innerHTML = `
      <div class="carrinho-vazio">
        ${ICONS.emptyCart}
        <h3>Seu carrinho está vazio</h3>
        <p>Adicione produtos no catálogo para vê-los aqui.</p>
        <a href="index.html#produtos" class="btn btn-primary">Ver produtos</a>
      </div>`;
    atualizarResumo(0);
    return;
  }

  lista.innerHTML = ids.map(id => {
    const p = PRODUTOS.find(pr => pr.id === id);
    const qty = cart[id];
    return `
      <div class="item-carrinho" data-id="${id}">
        <div class="item-icon">${ICONS[p.icone]}</div>
        <div class="item-info">
          <h4>${p.nome}</h4>
          <span>${fmtPreco(p.preco)} / un.</span>
        </div>
        <div class="qty-control">
          <button data-action="menos" aria-label="Diminuir quantidade">–</button>
          <span>${qty}</span>
          <button data-action="mais" aria-label="Aumentar quantidade">+</button>
        </div>
        <div class="item-total">${fmtPreco(p.preco * qty)}</div>
        <button class="item-remove" data-action="remover" aria-label="Remover ${p.nome}">${ICONS.trash}</button>
      </div>`;
  }).join('');

  let subtotal = 0;
  ids.forEach(id => {
    const p = PRODUTOS.find(pr => pr.id === id);
    subtotal += p.preco * cart[id];
  });
  atualizarResumo(subtotal);

  lista.querySelectorAll('.item-carrinho').forEach(item => {
    const id = item.dataset.id;
    item.querySelector('[data-action="mais"]').addEventListener('click', () => setQty(id, (getCart()[id]||0) + 1));
    item.querySelector('[data-action="menos"]').addEventListener('click', () => setQty(id, (getCart()[id]||0) - 1));
    item.querySelector('[data-action="remover"]').addEventListener('click', () => removeFromCart(id));
  });
}

function atualizarResumo(subtotal){
  const elSub = document.getElementById('resumo-subtotal');
  const elTotal = document.getElementById('resumo-total');
  const btnFinalizar = document.getElementById('btn-finalizar');
  if(elSub) elSub.textContent = fmtPreco(subtotal);
  if(elTotal) elTotal.textContent = fmtPreco(subtotal);
  if(btnFinalizar) btnFinalizar.disabled = subtotal === 0;
}

function initFinalizarCompra(){
  const btn = document.getElementById('btn-finalizar');
  if(!btn) return;
  btn.addEventListener('click', () => {
    localStorage.removeItem(CART_KEY);
    atualizarContadorCarrinho();
    renderCarrinho();
    showToast('Pedido confirmado! Prepare-se para receber em casa 🌿');
  });
}

/* ---------- Menu mobile ---------- */
function initMenuMobile(){
  const toggle = document.getElementById('menu-toggle');
  const nav = document.getElementById('nav-links');
  if(!toggle || !nav) return;
  toggle.addEventListener('click', () => nav.classList.toggle('is-open'));
}

/* ---------- Formulários (login / cadastro) ---------- */
function initFormulario(formId, mensagem){
  const form = document.getElementById(formId);
  if(!form) return;
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const msg = document.getElementById(formId + '-msg');
    if(msg){
      msg.textContent = mensagem;
      msg.classList.add('show');
    }
    form.reset();
  });
}

/* ---------- Inicialização ---------- */
document.addEventListener('DOMContentLoaded', () => {
  atualizarContadorCarrinho();
  initMenuMobile();
  renderProdutos();
  initFiltros();
  renderCarrinho();
  initFinalizarCompra();
  initFormulario('form-login', 'Login realizado! (demonstração — nenhum dado foi enviado a um servidor)');
  initFormulario('form-cadastro', 'Cadastro criado com sucesso! (demonstração — nenhum dado foi enviado a um servidor)');

  document.getElementById('year') && (document.getElementById('year').textContent = new Date().getFullYear());
});
