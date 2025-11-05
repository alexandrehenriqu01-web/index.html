# index.html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ecomecee — Loja Dropshipping Pronta</title>
  <meta name="description" content="Loja dropshipping 100% pronta: HTML/CSS/JS. Multi-tema, PT/EN, carrinho funcional (simulado) e checkout de exemplo." />
  <style>
    :root{
      --bg:#0f1724; --card:#0b1320; --text:#e6eef8; --accent:#7c3aed; --muted:#9aa6bd;
      --radius:14px; --gap:20px; --shadow: 0 8px 24px rgba(2,6,23,0.6);
    }
    /* LIGHT THEME */
    .theme-light{ --bg:#f7fbff; --card:#ffffff; --text:#0b1220; --accent:#0ea5a4; --muted:#6b7280; }
    /* COLORFUL THEME */
    .theme-colorful{ --bg: linear-gradient(135deg,#ffecd2,#fcb69f); --card:#ffffff; --text:#081029; --accent:#ff3366; --muted:#6b7280; }
    /* MINIMAL LUXE THEME */
    .theme-luxe{ --bg:#fbfbfb; --card:#ffffff; --text:#0b0b0b; --accent:#111827; --muted:#6b7280; }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; margin:0; background:var(--bg); color:var(--text); -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;}
    .site{max-width:1150px;margin:28px auto;padding:20px}

    header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:18px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#512da8);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;box-shadow:var(--shadow)}
    .brand h1{margin:0;font-size:20px}
    nav{display:flex;gap:10px;align-items:center}
    nav button{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:10px;color:var(--text);cursor:pointer}
    .controls{display:flex;gap:8px;align-items:center}

    main{display:grid;grid-template-columns:1fr 360px;gap:22px}

    /* Hero / Featured product */
    .hero{background:var(--card);padding:26px;border-radius:18px;box-shadow:var(--shadow)}
    .hero-grid{display:flex;gap:22px;align-items:center}
    .product-media{flex:0 0 360px;border-radius:14px;overflow:hidden;background:linear-gradient(180deg,rgba(255,255,255,0.03),transparent);}
    .product-media img{width:100%;display:block}
    .product-info h2{margin:0 0 8px 0;font-size:22px}
    .price{font-size:22px;font-weight:700;margin:12px 0}
    .buy-row{display:flex;gap:12px}
    .btn{padding:12px 16px;border-radius:12px;border:0;cursor:pointer;font-weight:700}
    .btn-primary{background:var(--accent);color:white}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--text)}

    /* Sidebar */
    .sidebar{position:sticky;top:28px;background:var(--card);padding:18px;border-radius:14px;box-shadow:var(--shadow)}
    .cart-item{display:flex;gap:10px;align-items:center;margin-bottom:12px}
    .cart-item img{width:64px;height:64px;border-radius:10px;object-fit:cover}
    .small{font-size:13px;color:var(--muted)}

    /* Collections */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px}
    .card{background:var(--card);padding:12px;border-radius:12px}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:10px}

    footer{margin-top:28px;color:var(--muted);font-size:14px}

    /* Responsive */
    @media(max-width:980px){main{grid-template-columns:1fr} .product-media{flex:0 0 280px}}
    @media(max-width:680px){.grid{grid-template-columns:repeat(2,1fr)} header{flex-direction:column;align-items:flex-start} .logo{width:48px;height:48px}}

    /* Modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(3,6,23,0.6);z-index:60}
    .modal.open{display:flex}
    .modal-card{background:var(--card);padding:18px;border-radius:12px;max-width:680px;width:100%}

    /* Tiny util */
    .muted{color:var(--muted)}
    .pill{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.03);font-weight:700}
    .lang-toggle{display:flex;gap:6px}
  </style>
</head>
<body class="">
  <div class="site theme-luxe" id="app">
    <header>
      <div class="brand">
        <div class="logo" id="logo">EC</div>
        <div>
          <h1 id="storeName">Ecomecee — Produtos Virais</h1>
          <div class="small" id="tagline">Entrega rápida • Garantia de qualidade • Frete internacional</div>
        </div>
      </div>
      <div class="controls">
        <div class="lang-toggle">
          <button onclick="setLang('pt')">PT</button>
          <button onclick="setLang('en')">EN</button>
        </div>
        <select id="themeSelect" onchange="changeTheme(this.value)">
          <option value="luxe">Minimal Luxury</option>
          <option value="light">Futurista (Light)</option>
          <option value="colorful">Colorful Creative</option>
        </select>
        <button onclick="openCart()" class="pill">Carrinho (<span id="cartCount">0</span>)</button>
      </div>
    </header>

    <main>
      <section>
        <div class="hero">
          <div class="hero-grid">
            <div class="product-media">
              <img id="featuredImg" src="https://images.unsplash.com/photo-1521791136064-7986c2920216?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="Produto viral">
            </div>
            <div class="product-info">
              <div class="muted" id="category">Acessórios • Lançamento</div>
              <h2 id="featuredTitle">Mini Ventilador Portátil - TurboCool</h2>
              <div class="small" id="shortDesc">Compacto, silencioso e recarregável — perfeito para verão e viagens.</div>
              <div class="price" id="price">R$ 89,90 <span class="muted" style="font-weight:400;font-size:14px">(ou $17.90)</span></div>
              <div class="buy-row">
                <button class="btn btn-primary" onclick="addToCart(featuredProduct,true)">Comprar Agora</button>
                <button class="btn btn-ghost" onclick="openCheckout()">Checkout</button>
              </div>
              <div style="margin-top:14px" class="small">Envio internacional • 30 dias de garantia • 24h de suporte</div>
            </div>
          </div>

          <div class="grid" style="margin-top:18px">
            <!-- sample products -->
            <div class="card">
              <img src="https://images.unsplash.com/photo-1598300055156-5a5a3b1b7e1f?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="produto">
              <h3>Fone Retro Bluetooth</h3>
              <div class="small">Conexão 10m • Design vintage</div>
              <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px">
                <div class="muted">R$ 129,90</div>
                <button class="btn" onclick="addSample(1)">Adicionar</button>
              </div>
            </div>

            <div class="card">
              <img src="https://images.unsplash.com/photo-1580657017924-4f19d3b0fa5b?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="produto">
              <h3>Luminária Lua</h3>
              <div class="small">Toque, 3 níveis de brilho</div>
              <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px">
                <div class="muted">R$ 79,90</div>
                <button class="btn" onclick="addSample(2)">Adicionar</button>
              </div>
            </div>

            <div class="card">
              <img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="produto">
              <h3>Garrafa Térmica Smart</h3>
              <div class="small">Mantém a temperatura por 12h</div>
              <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px">
                <div class="muted">R$ 99,90</div>
                <button class="btn" onclick="addSample(3)">Adicionar</button>
              </div>
            </div>

          </div>
        </div>

        <!-- About & Policies -->
        <div style="display:flex;gap:12px;margin-top:18px;flex-wrap:wrap">
          <div class="card" style="flex:1;min-width:260px">
            <h3>Sobre Nós</h3>
            <p class="small">Somos uma curadoria global de produtos virais. Trabalhamos com fornecedores selecionados e garantimos envio seguro e suporte rápido.</p>
          </div>
          <div class="card" style="flex:1;min-width:260px">
            <h3>Políticas</h3>
            <p class="small"><strong>Frete:</strong> 10–25 dias úteis (depende do destino). <strong>Devolução:</strong> 30 dias após o recebimento. <strong>Suporte:</strong> suporte@ecomecee.com</p>
          </div>
        </div>

      </section>

      <aside class="sidebar">
        <h3>Carrinho</h3>
        <div id="cartList"></div>
        <div style="margin-top:12px;display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="small">Subtotal</div>
            <div id="subtotal">R$ 0,00</div>
          </div>
          <div>
            <button class="btn btn-primary" onclick="openCheckout()">Finalizar</button>
          </div>
        </div>
        <hr style="margin:14px 0;border:none;border-top:1px solid rgba(255,255,255,0.04)">
        <div class="small">Formas de pagamento de exemplo (integração externa disponível):</div>
        <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap">
          <button class="btn-ghost" onclick="externalPay('mercadopago')">Mercado Pago</button>
          <button class="btn-ghost" onclick="externalPay('paypal')">PayPal</button>
        </div>
      </aside>
    </main>

    <footer>
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>© <span id="year"></span> <span id="storeNameFooter">Ecomecee</span> — Todos os direitos reservados.</div>
        <div class="small">Política de privacidade • Termos • Contato</div>
      </div>
    </footer>

    <!-- Modal: Checkout -->
    <div class="modal" id="modalCheckout">
      <div class="modal-card">
        <h3>Checkout</h3>
        <div id="checkoutSummary"></div>
        <form id="checkoutForm" onsubmit="submitCheckout(event)">
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px">
            <input required placeholder="Nome" name="name" />
            <input required placeholder="Email" name="email" />
            <input required placeholder="Endereço" name="address" />
            <input required placeholder="Cidade" name="city" />
          </div>
          <div style="margin-top:12px;display:flex;gap:8px;justify-content:flex-end">
            <button type="button" onclick="closeModal('modalCheckout')" class="btn">Cancelar</button>
            <button type="submit" class="btn btn-primary">Pagar (Simulado)</button>
          </div>
        </form>
      </div>
    </div>

  </div>

  <script>
    // ========== Configuráveis (edite livremente) ==========
    const STORE_NAMES = [
      {pt:'Ecomecee', en:'EcomPulse'},
      {pt:'Loja ViraTudo', en:'ViralCart'},
      {pt:'ImpactoShop', en:'ImpactShop'},
      {pt:'TrendyBrasil', en:'TrendlyCo'}
    ];

    const THEMES = {luxe:'theme-luxe', light:'theme-light', colorful:'theme-colorful'};

    const featuredProduct = {id:0, title:{pt:'Mini Ventilador Portátil - TurboCool', en:'Mini Portable Fan - TurboCool'}, price_br:89.90, price_us:17.90, img:'https://images.unsplash.com/photo-1521791136064-7986c2920216?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder', desc:{pt:'Compacto, silencioso e recarregável — perfeito para verão e viagens.', en:'Compact, silent & rechargeable — perfect for travel.'}};

    const SAMPLE_PRODUCTS = [
      {id:1,title:{pt:'Fone Retro Bluetooth',en:'Retro Bluetooth Headphones'},price:129.90,img:'https://images.unsplash.com/photo-1598300055156-5a5a3b1b7e1f?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder'},
      {id:2,title:{pt:'Luminária Lua',en:'Moon Lamp'},price:79.90,img:'https://images.unsplash.com/photo-1580657017924-4f19d3b0fa5b?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder'},
      {id:3,title:{pt:'Garrafa Térmica Smart',en:'Smart Thermo Bottle'},price:99.90,img:'https://images.unsplash.com/photo-1512496015851-a90fb38ba796?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder'}
    ];

    // ========== Init ==========
    document.getElementById('year').innerText = new Date().getFullYear();
    let lang = localStorage.getItem('site_lang') || 'pt';
    let theme = localStorage.getItem('site_theme') || 'luxe';
    document.getElementById('app').className = 'site '+THEMES[theme];
    document.getElementById('themeSelect').value = theme;

    // pick store name
    const pick = STORE_NAMES[0];
    function setStoreName(){
      const sn = pick[lang] || pick.pt;
      document.getElementById('storeName').innerText = sn + ' — Produtos Virais';
      document.getElementById('storeNameFooter').innerText = sn;
      document.getElementById('logo').innerText = sn.split(' ').map(x=>x[0]).join('').slice(0,3).toUpperCase();
    }
    setStoreName();

    function setLang(l){ lang = l; localStorage.setItem('site_lang',l); translateAll(); setStoreName(); }
    function changeTheme(sel){ theme = sel; localStorage.setItem('site_theme',sel); document.getElementById('app').className = 'site '+THEMES[sel]; }

    function translateAll(){
      document.getElementById('featuredTitle').innerText = featuredProduct.title[lang];
      document.getElementById('shortDesc').innerText = featuredProduct.desc[lang];
      document.getElementById('price').innerHTML = (lang==='pt'? 'R$ '+featuredProduct.price_br.toFixed(2) : '$'+featuredProduct.price_us.toFixed(2)) + ' <span class="muted" style="font-weight:400;font-size:14px">(simulado)</span>';
      document.getElementById('category').innerText = (lang==='pt'? 'Acessórios • Lançamento' : 'Accessories • New');
      // other translations could be added here
    }
    translateAll();

    // ========== Cart logic (localStorage) ==========
    const CART_KEY = 'ecom_cart_v1';
    function getCart(){return JSON.parse(localStorage.getItem(CART_KEY) || '[]')}
    function saveCart(c){localStorage.setItem(CART_KEY, JSON.stringify(c)); renderCart();}

    function addToCart(product, openModal=false){
      const cart = getCart();
      const existing = cart.find(i=>i.id===product.id);
      if(existing){ existing.q++ } else { cart.push({id:product.id,title:product.title[lang]||product.title,price:(product.price_br||product.price_us||0),img:product.img,q:1}) }
      saveCart(cart);
      if(openModal) openCart();
    }

    function addSample(id){ const p = SAMPLE_PRODUCTS.find(x=>x.id===id); addToCart({id:p.id,title:p.title,price:p.price,img:p.img}); }

    function renderCart(){
      const cart = getCart();
      const list = document.getElementById('cartList'); list.innerHTML='';
      let subtotal=0; let count=0;
      cart.forEach(it=>{ subtotal += (it.price||0)*it.q; count+=it.q; const row = document.createElement('div'); row.className='cart-item'; row.innerHTML = `<img src="${it.img}"/><div style="flex:1"><div style="font-weight:700">${(typeof it.title==='object')?it.title[lang]||it.title.pt:it.title}</div><div class="small">R$ ${(it.price||0).toFixed(2)} x ${it.q}</div></div><div style="display:flex;flex-direction:column;gap:6px"><button class="btn" onclick="changeQty(${it.id},1)">+</button><button class="btn" onclick="changeQty(${it.id},-1)">-</button></div>`; list.appendChild(row);
      })
      document.getElementById('subtotal').innerText = 'R$ '+subtotal.toFixed(2);
      document.getElementById('cartCount').innerText = count;
    }
    renderCart();

    function changeQty(id,delta){ const cart = getCart(); const idx = cart.findIndex(i=>i.id===id); if(idx===-1) return; cart[idx].q += delta; if(cart[idx].q<=0) cart.splice(idx,1); saveCart(cart); }

    function openCart(){ document.getElementById('modalCheckout').classList.add('open'); updateCheckoutSummary(); }
    function closeModal(id){ document.getElementById(id).classList.remove('open'); }

    function updateCheckoutSummary(){ const cart = getCart(); const sum = cart.reduce((s,i)=>s+(i.price||0)*i.q,0); const el = document.getElementById('checkoutSummary'); if(cart.length===0) el.innerHTML='<div class="small">Seu carrinho está vazio.</div>'; else el.innerHTML = `<div class="small">Itens: ${cart.length} — Subtotal: R$ ${sum.toFixed(2)}</div>`; }

    function openCheckout(){ openCart(); }

    function submitCheckout(e){ e.preventDefault(); const cart = getCart(); if(cart.length===0){ alert('Carrinho vazio'); return; } // Simula process
      // Exemplo: você pode redirecionar para Mercado Pago com dados gerados no servidor. Aqui mostramos aviso e limpa carrinho.
      alert('Pagamento simulado realizado com sucesso — obrigado!'); localStorage.removeItem(CART_KEY); renderCart(); closeModal('modalCheckout'); }

    function externalPay(provider){ // redirect example (placeholders) 
      if(provider==='mercadopago'){
        window.open('https://www.mercadopago.com.br/', '_blank');
      } else if(provider==='paypal'){
        window.open('https://www.paypal.com/', '_blank');
      }
    }

    // small helpers
    document.addEventListener('click',function(ev){ if(ev.target.classList && ev.target.classList.contains('modal')) closeModal('modalCheckout') });

    // allow adding featured via sample button
    const featuredProductObj = {...featuredProduct, price:featuredProduct.price_br}
    window.featuredProduct = featuredProductObj;

    // small ux: allow pressing 't' to cycle themes
    document.addEventListener('keydown',(e)=>{ if(e.key==='t'){ const keys=Object.keys(THEMES); const i = keys.indexOf(theme); const nx = keys[(i+1)%keys.length]; changeTheme(nx); document.getElementById('themeSelect').value=nx; }});

  </script>
</body>
</html>
