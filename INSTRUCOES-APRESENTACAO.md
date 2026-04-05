# 📊 Instruções — Criar o arquivo `apresentacao-whatsapp-cobranca.html`

## Como criar o arquivo

1. Abra o **Bloco de Notas** (Windows) ou qualquer editor de texto (VS Code, Notepad++, etc.)
2. Copie **todo** o código HTML abaixo
3. Cole no editor de texto
4. Salve o arquivo com o nome: **`apresentacao-whatsapp-cobranca.html`**
   - No Bloco de Notas: *Arquivo → Salvar como → "apresentacao-whatsapp-cobranca.html"* — escolha o tipo **"Todos os arquivos"**
5. Abra o arquivo salvo no seu navegador (Chrome, Edge, Firefox)

---

## Código HTML completo — copie tudo abaixo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Apresentação — WhatsApp Cobrança E-commerce</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: #0f0f1a;
      color: #f0f0f0;
    }
    /* ── SLIDE ───────────────────────────────── */
    .slide {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 60px 40px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .slide:nth-child(odd)  { background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 100%); }
    .slide:nth-child(even) { background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%); }

    /* ── ACCENT CIRCLE ───────────────────────── */
    .slide::before {
      content: '';
      position: absolute;
      width: 500px; height: 500px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(37,211,102,0.12) 0%, transparent 70%);
      top: -100px; right: -100px;
      pointer-events: none;
    }

    /* ── BADGE ───────────────────────────────── */
    .badge {
      display: inline-block;
      background: rgba(37,211,102,0.15);
      border: 1px solid rgba(37,211,102,0.4);
      color: #25d366;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 2px;
      text-transform: uppercase;
      padding: 6px 18px;
      border-radius: 50px;
      margin-bottom: 24px;
    }

    /* ── HEADINGS ────────────────────────────── */
    h1 {
      font-size: clamp(2rem, 5vw, 3.5rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 20px;
    }
    h2 {
      font-size: clamp(1.6rem, 4vw, 2.6rem);
      font-weight: 700;
      margin-bottom: 16px;
    }
    h3 {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 8px;
      color: #25d366;
    }
    .highlight { color: #25d366; }
    .sub {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      color: #a0a0b8;
      max-width: 700px;
      line-height: 1.7;
      margin-bottom: 40px;
    }

    /* ── HERO LOGO ───────────────────────────── */
    .logo-wrap {
      width: 90px; height: 90px;
      background: #25d366;
      border-radius: 24px;
      display: flex; align-items: center; justify-content: center;
      font-size: 2.8rem;
      margin-bottom: 30px;
      box-shadow: 0 0 40px rgba(37,211,102,0.4);
    }

    /* ── CARDS GRID ──────────────────────────── */
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      width: 100%;
      max-width: 900px;
      margin-top: 20px;
    }
    .card {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 16px;
      padding: 28px 22px;
      transition: transform 0.3s, border-color 0.3s;
    }
    .card:hover {
      transform: translateY(-6px);
      border-color: rgba(37,211,102,0.5);
    }
    .card-icon { font-size: 2rem; margin-bottom: 12px; }

    /* ── STAT ROW ────────────────────────────── */
    .stats {
      display: flex;
      flex-wrap: wrap;
      gap: 32px;
      justify-content: center;
      margin-top: 20px;
    }
    .stat { text-align: center; }
    .stat-num {
      font-size: 3rem;
      font-weight: 800;
      color: #25d366;
      line-height: 1;
    }
    .stat-label { font-size: 0.85rem; color: #a0a0b8; margin-top: 6px; }

    /* ── TIMELINE ────────────────────────────── */
    .timeline { width: 100%; max-width: 700px; text-align: left; margin-top: 20px; }
    .tl-item {
      display: flex;
      gap: 20px;
      margin-bottom: 28px;
      align-items: flex-start;
    }
    .tl-dot {
      min-width: 44px; height: 44px;
      background: rgba(37,211,102,0.15);
      border: 2px solid #25d366;
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-weight: 800;
      color: #25d366;
      font-size: 0.9rem;
      flex-shrink: 0;
    }
    .tl-text p { color: #a0a0b8; font-size: 0.95rem; margin-top: 4px; }

    /* ── CHAT MOCKUP ─────────────────────────── */
    .chat-box {
      background: #111827;
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 20px;
      padding: 24px;
      width: 100%;
      max-width: 400px;
      text-align: left;
      margin-top: 20px;
    }
    .chat-header {
      display: flex; align-items: center; gap: 12px;
      padding-bottom: 16px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
      margin-bottom: 16px;
    }
    .chat-avatar {
      width: 40px; height: 40px; border-radius: 50%;
      background: #25d366;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.1rem;
    }
    .chat-name { font-weight: 700; font-size: 0.95rem; }
    .chat-status { font-size: 0.75rem; color: #25d366; }
    .msg {
      background: rgba(37,211,102,0.12);
      border-radius: 0 12px 12px 12px;
      padding: 12px 16px;
      font-size: 0.88rem;
      line-height: 1.6;
      color: #d0f0da;
      margin-bottom: 10px;
    }
    .msg.customer {
      background: rgba(255,255,255,0.06);
      border-radius: 12px 12px 0 12px;
      text-align: right;
      color: #d0d0e0;
    }
    .msg-time { font-size: 0.7rem; color: #666; margin-top: 4px; text-align: right; }

    /* ── FEATURES LIST ───────────────────────── */
    .feat-list { width: 100%; max-width: 800px; text-align: left; margin-top: 10px; }
    .feat-item {
      display: flex; gap: 14px; align-items: flex-start;
      padding: 16px 0;
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }
    .feat-icon {
      width: 36px; height: 36px; border-radius: 10px;
      background: rgba(37,211,102,0.15);
      display: flex; align-items: center; justify-content: center;
      font-size: 1rem; flex-shrink: 0;
    }
    .feat-item p { font-size: 0.9rem; color: #a0a0b8; margin-top: 2px; }

    /* ── CTA BUTTON ──────────────────────────── */
    .btn {
      display: inline-block;
      background: #25d366;
      color: #000;
      font-weight: 800;
      font-size: 1rem;
      padding: 16px 40px;
      border-radius: 50px;
      text-decoration: none;
      margin-top: 10px;
      box-shadow: 0 8px 30px rgba(37,211,102,0.35);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .btn:hover { transform: scale(1.05); box-shadow: 0 12px 40px rgba(37,211,102,0.5); }

    /* ── DIVIDER ─────────────────────────────── */
    .divider {
      width: 60px; height: 4px;
      background: #25d366;
      border-radius: 4px;
      margin: 0 auto 24px;
    }

    /* ── PAGE NUMBER ─────────────────────────── */
    .page-num {
      position: absolute;
      bottom: 20px; right: 30px;
      font-size: 0.75rem;
      color: rgba(255,255,255,0.2);
      font-weight: 600;
    }
  </style>
</head>
<body>

<!-- ═══════════════════════════════════════════
     SLIDE 1 — CAPA
════════════════════════════════════════════ -->
<section class="slide">
  <div class="logo-wrap">💬</div>
  <div class="badge">Solução de Cobrança Automatizada</div>
  <h1>Aumente a Recuperação de<br><span class="highlight">Vendas pelo WhatsApp</span></h1>
  <p class="sub">
    Automatize cobranças, reduza inadimplência e recupere até
    <strong style="color:#fff">40% mais pedidos</strong>
    com mensagens inteligentes no maior canal de mensagens do Brasil.
  </p>
  <a class="btn" href="#slide2">Ver a Solução ↓</a>
  <span class="page-num">01</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 2 — O PROBLEMA
════════════════════════════════════════════ -->
<section class="slide" id="slide2">
  <div class="badge">O Problema</div>
  <h2>Quanto você perde sem<br><span class="highlight">cobrança automatizada?</span></h2>
  <div class="divider"></div>
  <div class="stats">
    <div class="stat">
      <div class="stat-num">68%</div>
      <div class="stat-label">dos carrinhos são<br>abandonados</div>
    </div>
    <div class="stat">
      <div class="stat-num">R$80bi</div>
      <div class="stat-label">perdidos em inadimplência<br>no e-commerce/ano</div>
    </div>
    <div class="stat">
      <div class="stat-num">3×</div>
      <div class="stat-label">mais abertura no<br>WhatsApp vs. e-mail</div>
    </div>
    <div class="stat">
      <div class="stat-num">47%</div>
      <div class="stat-label">dos clientes respondem<br>à 1ª mensagem</div>
    </div>
  </div>
  <span class="page-num">02</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 3 — A SOLUÇÃO
════════════════════════════════════════════ -->
<section class="slide">
  <div class="badge">A Solução</div>
  <h2>Como nossa plataforma<br><span class="highlight">resolve isso</span></h2>
  <div class="divider"></div>
  <div class="cards">
    <div class="card">
      <div class="card-icon">🛒</div>
      <h3>Carrinho Abandonado</h3>
      <p style="color:#a0a0b8;font-size:0.9rem">Mensagem automática em até 1h após abandono com link direto para finalização</p>
    </div>
    <div class="card">
      <div class="card-icon">📅</div>
      <h3>Boleto Vencido</h3>
      <p style="color:#a0a0b8;font-size:0.9rem">Sequência de lembretes com segunda via instantânea via PIX ou boleto</p>
    </div>
    <div class="card">
      <div class="card-icon">🔄</div>
      <h3>Recorrência</h3>
      <p style="color:#a0a0b8;font-size:0.9rem">Aviso antecipado de renovação e recuperação de assinantes cancelados</p>
    </div>
    <div class="card">
      <div class="card-icon">📦</div>
      <h3>Pós-Venda</h3>
      <p style="color:#a0a0b8;font-size:0.9rem">Rastreamento de entrega, NPS automático e upsell personalizado</p>
    </div>
  </div>
  <span class="page-num">03</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 4 — DEMO DO CHAT
════════════════════════════════════════════ -->
<section class="slide">
  <div class="badge">Na Prática</div>
  <h2>Mensagem que<br><span class="highlight">realmente converte</span></h2>
  <div class="chat-box">
    <div class="chat-header">
      <div class="chat-avatar">🛍️</div>
      <div>
        <div class="chat-name">Loja Exemplo</div>
        <div class="chat-status">● online agora</div>
      </div>
    </div>
    <div class="msg">
      Oi, <strong>Maria</strong>! 👋 Você deixou alguns itens no carrinho.<br><br>
      🛒 <em>Tênis Runner Pro</em> — R$ 299,90<br><br>
      Posso garantir os itens por mais <strong>2 horas</strong>. Quer finalizar?<br><br>
      👉 <span style="color:#25d366">bit.ly/finalizar-pedido</span>
    </div>
    <div class="msg-time">09:42 ✓✓</div>
    <div class="msg customer">Sim! Me manda o link de pagamento 😊</div>
    <div class="msg-time">09:43 ✓✓</div>
    <div class="msg">
      Perfeito! 🎉 Aqui está seu link seguro:<br><br>
      💳 <span style="color:#25d366">bit.ly/pagar-agora</span><br><br>
      Aceitamos PIX, cartão e boleto!
    </div>
    <div class="msg-time">09:43 ✓✓</div>
  </div>
  <span class="page-num">04</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 5 — FUNCIONALIDADES
════════════════════════════════════════════ -->
<section class="slide">
  <div class="badge">Funcionalidades</div>
  <h2>Tudo que você precisa<br><span class="highlight">em uma plataforma</span></h2>
  <div class="feat-list">
    <div class="feat-item">
      <div class="feat-icon">⚡</div>
      <div>
        <h3>Envio em massa com personalização</h3>
        <p>Nome, produto, valor e link únicos por cliente — sem parecer spam</p>
      </div>
    </div>
    <div class="feat-item">
      <div class="feat-icon">🤖</div>
      <div>
        <h3>IA para resposta automática</h3>
        <p>Responde dúvidas frequentes, gera 2ª via e encaminha para humano quando necessário</p>
      </div>
    </div>
    <div class="feat-item">
      <div class="feat-icon">📊</div>
      <div>
        <h3>Dashboard em tempo real</h3>
        <p>Taxa de abertura, resposta, conversão e ROI por campanha</p>
      </div>
    </div>
    <div class="feat-item">
      <div class="feat-icon">🔗</div>
      <div>
        <h3>Integração nativa</h3>
        <p>Shopify, WooCommerce, VTEX, Magento, Yampi e API aberta</p>
      </div>
    </div>
    <div class="feat-item">
      <div class="feat-icon">✅</div>
      <div>
        <h3>WhatsApp Business API oficial</h3>
        <p>Número verificado, sem risco de bloqueio e com suporte Meta</p>
      </div>
    </div>
  </div>
  <span class="page-num">05</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 6 — COMO FUNCIONA
════════════════════════════════════════════ -->
<section class="slide">
  <div class="badge">Processo</div>
  <h2>Como funciona na<br><span class="highlight">prática</span></h2>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-dot">1</div>
      <div class="tl-text">
        <h3>Conexão com sua loja</h3>
        <p>Instalação do plugin ou webhook em menos de 10 minutos. Sem código.</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot">2</div>
      <div class="tl-text">
        <h3>Configuração dos fluxos</h3>
        <p>Escolha os gatilhos: carrinho abandonado, boleto vencido, renovação próxima.</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot">3</div>
      <div class="tl-text">
        <h3>Aprovação dos templates</h3>
        <p>Submetemos as mensagens para aprovação na Meta (leva ~24h).</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot">4</div>
      <div class="tl-text">
        <h3>Ativação e monitoramento</h3>
        <p>Campanha no ar! Acompanhe resultados em tempo real no dashboard.</p>
      </div>
    </div>
  </div>
  <span class="page-num">06</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 7 — RESULTADOS
════════════════════════════════════════════ -->
<section class="slide">
  <div class="badge">Resultados Comprovados</div>
  <h2>O que nossos clientes<br><span class="highlight">alcançaram</span></h2>
  <div class="divider"></div>
  <div class="stats">
    <div class="stat">
      <div class="stat-num">+40%</div>
      <div class="stat-label">recuperação de carrinhos<br>abandonados</div>
    </div>
    <div class="stat">
      <div class="stat-num">98%</div>
      <div class="stat-label">taxa de abertura<br>das mensagens</div>
    </div>
    <div class="stat">
      <div class="stat-num">-60%</div>
      <div class="stat-label">redução de<br>inadimplência</div>
    </div>
    <div class="stat">
      <div class="stat-num">8×</div>
      <div class="stat-label">ROI médio<br>comprovado</div>
    </div>
  </div>
  <span class="page-num">07</span>
</section>

<!-- ═══════════════════════════════════════════
     SLIDE 8 — CTA FINAL
════════════════════════════════════════════ -->
<section class="slide">
  <div class="logo-wrap">🚀</div>
  <div class="badge">Próximo Passo</div>
  <h2>Pronto para <span class="highlight">recuperar</span><br>suas vendas?</h2>
  <p class="sub">
    Fale com um especialista hoje e veja uma demonstração personalizada
    para o seu e-commerce. Sem compromisso.
  </p>
  <a class="btn" href="https://wa.me/5500000000000?text=Quero+uma+demonstração" target="_blank">
    💬 Falar no WhatsApp agora
  </a>
  <p style="color:#555;font-size:0.8rem;margin-top:20px">Implantação em até 48h · Suporte dedicado · Contrato mensal</p>
  <span class="page-num">08</span>
</section>

</body>
</html>
```

---

## ✅ Checklist rápido

- [ ] Copiei todo o código HTML acima
- [ ] Colei no Bloco de Notas (ou VS Code)
- [ ] Salvei como `apresentacao-whatsapp-cobranca.html` (tipo: **Todos os arquivos**)
- [ ] Abri no navegador — as 8 seções aparecem corretamente

## 💡 Dica — personalizar

| O que mudar | Onde procurar no código |
|-------------|------------------------|
| Número do WhatsApp no botão final | `wa.me/5500000000000` → troque pelo seu |
| Cor verde WhatsApp | `#25d366` (aparece várias vezes) |
| Nome da empresa | Substitua `Loja Exemplo` no chat |
| Números dos resultados | Slide 7 — os `stat-num` |
