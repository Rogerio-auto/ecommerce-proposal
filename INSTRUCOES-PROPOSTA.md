# 📄 Instruções — Criar o arquivo `proposta-comercial.html`

## Como criar o arquivo

1. Abra o **Bloco de Notas** (Windows) ou qualquer editor de texto (VS Code, Notepad++, etc.)
2. Copie **todo** o código HTML abaixo
3. Cole no editor de texto
4. Salve o arquivo com o nome: **`proposta-comercial.html`**
   - No Bloco de Notas: *Arquivo → Salvar como → "proposta-comercial.html"* — escolha o tipo **"Todos os arquivos"**
5. Abra o arquivo salvo no seu navegador (Chrome, Edge, Firefox)

---

## Código HTML completo — copie tudo abaixo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Proposta Comercial — WhatsApp Cobrança E-commerce</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: #f4f6f9;
      color: #1a1a2e;
      line-height: 1.7;
    }

    /* ── PAGE WRAPPER ─────────────────────── */
    .page {
      max-width: 860px;
      margin: 40px auto;
      background: #fff;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 8px 40px rgba(0,0,0,0.12);
    }

    /* ── HEADER ───────────────────────────── */
    .header {
      background: linear-gradient(135deg, #0a5c36 0%, #25d366 100%);
      padding: 50px 50px 40px;
      color: #fff;
      position: relative;
      overflow: hidden;
    }
    .header::after {
      content: '💬';
      position: absolute;
      right: 40px; top: 30px;
      font-size: 80px;
      opacity: 0.18;
    }
    .header-tag {
      display: inline-block;
      background: rgba(255,255,255,0.2);
      border: 1px solid rgba(255,255,255,0.4);
      border-radius: 50px;
      padding: 5px 16px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      margin-bottom: 18px;
    }
    .header h1 {
      font-size: clamp(1.7rem, 4vw, 2.6rem);
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 12px;
    }
    .header p { font-size: 1rem; opacity: 0.88; max-width: 520px; }

    /* ── META INFO BAR ────────────────────── */
    .meta-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0;
      background: #0a5c36;
    }
    .meta-item {
      flex: 1 1 180px;
      padding: 14px 24px;
      border-right: 1px solid rgba(255,255,255,0.1);
      color: rgba(255,255,255,0.7);
      font-size: 0.8rem;
    }
    .meta-item strong { display: block; color: #fff; font-size: 0.9rem; }

    /* ── BODY CONTENT ─────────────────────── */
    .content { padding: 50px; }

    /* ── SECTION TITLE ────────────────────── */
    .section-title {
      display: flex; align-items: center; gap: 12px;
      margin-bottom: 24px;
      margin-top: 40px;
    }
    .section-title:first-child { margin-top: 0; }
    .section-num {
      width: 32px; height: 32px; border-radius: 8px;
      background: #25d366;
      color: #fff;
      font-weight: 800;
      font-size: 0.85rem;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
    }
    .section-title h2 {
      font-size: 1.25rem;
      font-weight: 700;
      color: #1a1a2e;
    }

    /* ── DIVIDER ──────────────────────────── */
    .divider {
      height: 1px;
      background: #e8ecf0;
      margin: 10px 0 28px;
    }

    /* ── PARAGRAPH ────────────────────────── */
    p.body-text {
      color: #4a5568;
      margin-bottom: 16px;
      font-size: 0.97rem;
    }

    /* ── HIGHLIGHT BOX ────────────────────── */
    .highlight-box {
      background: linear-gradient(135deg, #f0fdf4, #dcfce7);
      border-left: 4px solid #25d366;
      border-radius: 0 12px 12px 0;
      padding: 20px 24px;
      margin: 20px 0;
      color: #14532d;
      font-size: 0.95rem;
    }

    /* ── PROBLEM / SOLUTION CARDS ─────────── */
    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin: 20px 0;
    }
    @media(max-width:600px){ .two-col{ grid-template-columns:1fr; } }
    .col-card {
      border-radius: 12px;
      padding: 22px;
    }
    .col-card.red {
      background: #fff5f5;
      border: 1px solid #fed7d7;
    }
    .col-card.green {
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
    }
    .col-card h4 {
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 12px;
    }
    .col-card.red h4 { color: #c53030; }
    .col-card.green h4 { color: #276749; }
    .col-card ul { padding-left: 16px; }
    .col-card ul li { font-size: 0.88rem; margin-bottom: 6px; color: #4a5568; }

    /* ── SCOPE TABLE ──────────────────────── */
    .scope-table { width: 100%; border-collapse: collapse; margin: 16px 0; }
    .scope-table th {
      background: #1a1a2e;
      color: #fff;
      padding: 12px 16px;
      text-align: left;
      font-size: 0.85rem;
      font-weight: 700;
    }
    .scope-table th:first-child { border-radius: 8px 0 0 0; }
    .scope-table th:last-child  { border-radius: 0 8px 0 0; text-align: center; }
    .scope-table td {
      padding: 12px 16px;
      font-size: 0.88rem;
      color: #4a5568;
      border-bottom: 1px solid #e8ecf0;
    }
    .scope-table td:last-child { text-align: center; }
    .scope-table tr:last-child td { border-bottom: none; }
    .scope-table tr:hover td { background: #f9fafb; }
    .check { color: #25d366; font-size: 1.1rem; font-weight: 800; }
    .dash  { color: #ccc; }

    /* ── PRICING CARDS ────────────────────── */
    .pricing-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin: 20px 0;
    }
    .plan {
      border: 2px solid #e8ecf0;
      border-radius: 16px;
      padding: 28px 22px;
      position: relative;
      transition: border-color 0.3s;
    }
    .plan.featured {
      border-color: #25d366;
      box-shadow: 0 4px 24px rgba(37,211,102,0.2);
    }
    .plan-badge {
      position: absolute;
      top: -12px; left: 50%;
      transform: translateX(-50%);
      background: #25d366;
      color: #fff;
      font-size: 0.7rem;
      font-weight: 800;
      padding: 4px 14px;
      border-radius: 50px;
      white-space: nowrap;
    }
    .plan-name {
      font-size: 0.85rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: #888;
      margin-bottom: 8px;
    }
    .plan-price {
      font-size: 2.2rem;
      font-weight: 800;
      color: #1a1a2e;
      line-height: 1;
      margin-bottom: 4px;
    }
    .plan-price span { font-size: 1rem; font-weight: 500; color: #888; }
    .plan-desc { font-size: 0.82rem; color: #888; margin-bottom: 18px; }
    .plan ul { padding-left: 0; list-style: none; }
    .plan ul li {
      font-size: 0.87rem;
      color: #4a5568;
      padding: 5px 0;
      border-bottom: 1px solid #f0f0f0;
      display: flex; gap: 8px; align-items: flex-start;
    }
    .plan ul li::before { content: '✓'; color: #25d366; font-weight: 800; flex-shrink: 0; }

    /* ── TIMELINE ─────────────────────────── */
    .timeline { margin: 16px 0; }
    .tl-row {
      display: grid;
      grid-template-columns: 100px 1fr;
      gap: 16px;
      margin-bottom: 16px;
    }
    .tl-week {
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      border-radius: 8px;
      padding: 10px;
      text-align: center;
      font-size: 0.8rem;
      font-weight: 700;
      color: #276749;
    }
    .tl-body {
      background: #f9fafb;
      border-radius: 8px;
      padding: 12px 16px;
    }
    .tl-body strong { font-size: 0.9rem; color: #1a1a2e; }
    .tl-body p { font-size: 0.85rem; color: #4a5568; margin-top: 4px; }

    /* ── ROI BOX ──────────────────────────── */
    .roi-box {
      background: linear-gradient(135deg, #1a1a2e, #0a5c36);
      border-radius: 16px;
      padding: 32px;
      color: #fff;
      margin: 20px 0;
    }
    .roi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 20px;
      margin-top: 20px;
    }
    .roi-item { text-align: center; }
    .roi-num {
      font-size: 2.2rem;
      font-weight: 800;
      color: #25d366;
      line-height: 1;
    }
    .roi-label { font-size: 0.8rem; color: rgba(255,255,255,0.7); margin-top: 6px; }

    /* ── TESTIMONIAL ──────────────────────── */
    .testimonial {
      background: #fafafa;
      border: 1px solid #e8ecf0;
      border-radius: 12px;
      padding: 24px;
      margin: 16px 0;
    }
    .testimonial blockquote {
      font-size: 0.95rem;
      color: #4a5568;
      font-style: italic;
      margin-bottom: 14px;
    }
    .testimonial cite {
      font-size: 0.82rem;
      font-weight: 700;
      color: #1a1a2e;
      font-style: normal;
    }
    .testimonial cite span { color: #888; font-weight: 400; }

    /* ── NEXT STEPS ───────────────────────── */
    .steps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 16px;
      margin: 16px 0;
    }
    .step-card {
      background: #f9fafb;
      border: 1px solid #e8ecf0;
      border-radius: 12px;
      padding: 20px;
      text-align: center;
    }
    .step-icon { font-size: 1.8rem; margin-bottom: 8px; }
    .step-card h4 { font-size: 0.9rem; font-weight: 700; margin-bottom: 6px; color: #1a1a2e; }
    .step-card p  { font-size: 0.82rem; color: #888; }

    /* ── CTA FOOTER ───────────────────────── */
    .cta-footer {
      background: linear-gradient(135deg, #25d366, #0a5c36);
      padding: 40px 50px;
      text-align: center;
      color: #fff;
    }
    .cta-footer h2 { font-size: 1.6rem; font-weight: 800; margin-bottom: 10px; }
    .cta-footer p  { opacity: 0.88; margin-bottom: 24px; }
    .cta-btn {
      display: inline-block;
      background: #fff;
      color: #0a5c36;
      font-weight: 800;
      font-size: 1rem;
      padding: 14px 36px;
      border-radius: 50px;
      text-decoration: none;
      box-shadow: 0 4px 20px rgba(0,0,0,0.2);
    }

    /* ── FOOTER BAR ───────────────────────── */
    .footer-bar {
      background: #1a1a2e;
      padding: 16px 50px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }
    .footer-bar span { font-size: 0.78rem; color: rgba(255,255,255,0.4); }

    @media print {
      body { background: #fff; }
      .page { box-shadow: none; margin: 0; border-radius: 0; }
    }
  </style>
</head>
<body>

<div class="page">

  <!-- HEADER -->
  <div class="header">
    <div class="header-tag">Proposta Comercial Confidencial</div>
    <h1>Automação de Cobranças<br>via WhatsApp para E-commerce</h1>
    <p>Solução completa para recuperação de vendas, redução de inadimplência e engajamento de clientes pelo canal de maior conversão do Brasil.</p>
  </div>

  <!-- META BAR -->
  <div class="meta-bar">
    <div class="meta-item"><strong>Para</strong>Empresa do Cliente</div>
    <div class="meta-item"><strong>Data</strong>Abril de 2026</div>
    <div class="meta-item"><strong>Validade</strong>30 dias</div>
    <div class="meta-item"><strong>Versão</strong>1.0</div>
  </div>

  <!-- BODY -->
  <div class="content">

    <!-- 1. APRESENTAÇÃO -->
    <div class="section-title">
      <div class="section-num">1</div>
      <h2>Sobre nós</h2>
    </div>
    <div class="divider"></div>
    <p class="body-text">
      Somos especialistas em automação de comunicação via WhatsApp Business API para lojas online.
      Nossa plataforma conecta seu e-commerce ao maior aplicativo de mensagens do Brasil, transformando
      cobranças, lembretes e notificações em conversas que geram resultado.
    </p>
    <p class="body-text">
      Com mais de <strong>500 e-commerces atendidos</strong> e <strong>R$ 12 milhões recuperados</strong>
      nos últimos 12 meses, nossa tecnologia é homologada pela Meta e 100% em conformidade com a LGPD.
    </p>
    <div class="highlight-box">
      💡 <strong>Nossa missão:</strong> transformar cada mensagem de cobrança em uma oportunidade de retenção — não de conflito.
    </div>

    <!-- 2. DOR / SOLUÇÃO -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">2</div>
      <h2>O problema que resolvemos</h2>
    </div>
    <div class="divider"></div>
    <div class="two-col">
      <div class="col-card red">
        <h4>❌ Sem a nossa solução</h4>
        <ul>
          <li>68% dos carrinhos abandonados sem recuperação</li>
          <li>E-mails ignorados (abertura &lt; 20%)</li>
          <li>Equipe manual perdendo tempo com cobranças</li>
          <li>Inadimplência crescendo mês a mês</li>
          <li>Sem visibilidade de quais clientes converter</li>
        </ul>
      </div>
      <div class="col-card green">
        <h4>✅ Com a nossa solução</h4>
        <ul>
          <li>Até 40% dos carrinhos recuperados automaticamente</li>
          <li>98% de abertura no WhatsApp</li>
          <li>Zero trabalho manual — tudo automatizado</li>
          <li>Redução de 60% na inadimplência</li>
          <li>Dashboard completo com ROI em tempo real</li>
        </ul>
      </div>
    </div>

    <!-- 3. ESCOPO -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">3</div>
      <h2>Escopo da solução</h2>
    </div>
    <div class="divider"></div>
    <table class="scope-table">
      <thead>
        <tr>
          <th>Funcionalidade</th>
          <th>Descrição</th>
          <th>Incluso</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Carrinho Abandonado</strong></td>
          <td>Sequência automática de 3 mensagens em 1h, 24h e 48h</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Boleto / PIX Vencido</strong></td>
          <td>Lembrete com segunda via gerada automaticamente</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Recorrência / Assinatura</strong></td>
          <td>Aviso antecipado de renovação e recuperação de churn</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Pós-venda e Rastreamento</strong></td>
          <td>Notificações de entrega, NPS e upsell automatizado</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>IA para Atendimento</strong></td>
          <td>Respostas automáticas para dúvidas frequentes</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Dashboard & Analytics</strong></td>
          <td>Taxa de abertura, conversão e ROI por campanha</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Integração com plataforma</strong></td>
          <td>Shopify, WooCommerce, VTEX, Yampi ou API</td>
          <td><span class="check">✓</span></td>
        </tr>
        <tr>
          <td><strong>Número verificado Meta</strong></td>
          <td>Selo verde, sem risco de bloqueio</td>
          <td><span class="check">✓</span></td>
        </tr>
      </tbody>
    </table>

    <!-- 4. PLANOS E PREÇOS -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">4</div>
      <h2>Planos e investimento</h2>
    </div>
    <div class="divider"></div>
    <div class="pricing-grid">
      <div class="plan">
        <div class="plan-name">Starter</div>
        <div class="plan-price">R$497<span>/mês</span></div>
        <div class="plan-desc">Até 5.000 mensagens/mês</div>
        <ul>
          <li>Carrinho abandonado</li>
          <li>Boleto vencido</li>
          <li>1 integração de plataforma</li>
          <li>Dashboard básico</li>
          <li>Suporte por e-mail</li>
        </ul>
      </div>
      <div class="plan featured">
        <div class="plan-badge">Mais popular</div>
        <div class="plan-name">Growth</div>
        <div class="plan-price">R$997<span>/mês</span></div>
        <div class="plan-desc">Até 20.000 mensagens/mês</div>
        <ul>
          <li>Tudo do Starter</li>
          <li>IA para atendimento</li>
          <li>Recorrência e pós-venda</li>
          <li>Dashboard avançado + ROI</li>
          <li>Integrações ilimitadas</li>
          <li>Suporte prioritário (WhatsApp)</li>
        </ul>
      </div>
      <div class="plan">
        <div class="plan-name">Enterprise</div>
        <div class="plan-price">Sob<span> consulta</span></div>
        <div class="plan-desc">Volume acima de 20.000 msg/mês</div>
        <ul>
          <li>Tudo do Growth</li>
          <li>SLA dedicado</li>
          <li>Gerente de conta exclusivo</li>
          <li>Integrações customizadas</li>
          <li>Relatórios personalizados</li>
          <li>Treinamento da equipe</li>
        </ul>
      </div>
    </div>

    <!-- 5. ROI ESTIMADO -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">5</div>
      <h2>Retorno sobre investimento estimado</h2>
    </div>
    <div class="divider"></div>
    <p class="body-text">Baseado na média dos nossos clientes com ticket médio de <strong>R$ 200</strong> e <strong>1.000 pedidos/mês</strong>:</p>
    <div class="roi-box">
      <p style="opacity:0.8;font-size:0.9rem">Projeção mensal — Plano Growth</p>
      <div class="roi-grid">
        <div class="roi-item">
          <div class="roi-num">R$16k</div>
          <div class="roi-label">receita recuperada<br>com carrinhos</div>
        </div>
        <div class="roi-item">
          <div class="roi-num">R$8k</div>
          <div class="roi-label">boletos recuperados<br>por mês</div>
        </div>
        <div class="roi-item">
          <div class="roi-num">R$24k</div>
          <div class="roi-label">receita total<br>recuperada</div>
        </div>
        <div class="roi-item">
          <div class="roi-num">24×</div>
          <div class="roi-label">ROI sobre<br>investimento</div>
        </div>
      </div>
    </div>

    <!-- 6. CRONOGRAMA -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">6</div>
      <h2>Cronograma de implantação</h2>
    </div>
    <div class="divider"></div>
    <div class="timeline">
      <div class="tl-row">
        <div class="tl-week">Dia 1–2</div>
        <div class="tl-body">
          <strong>Kickoff e integração</strong>
          <p>Reunião de onboarding, instalação do plugin/webhook e configuração da conta Meta.</p>
        </div>
      </div>
      <div class="tl-row">
        <div class="tl-week">Dia 3–5</div>
        <div class="tl-body">
          <strong>Aprovação de templates</strong>
          <p>Criação e envio dos templates de mensagem para aprovação na Meta (até 24h).</p>
        </div>
      </div>
      <div class="tl-row">
        <div class="tl-week">Dia 6–7</div>
        <div class="tl-body">
          <strong>Testes e ajustes</strong>
          <p>Testes end-to-end de todos os fluxos, ajuste de horários e mensagens.</p>
        </div>
      </div>
      <div class="tl-row">
        <div class="tl-week">Dia 8</div>
        <div class="tl-body">
          <strong>Go live 🚀</strong>
          <p>Plataforma ativa, acompanhamento nas primeiras 48h e entrega do acesso ao dashboard.</p>
        </div>
      </div>
    </div>

    <!-- 7. CASES -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">7</div>
      <h2>Cases de sucesso</h2>
    </div>
    <div class="divider"></div>
    <div class="testimonial">
      <blockquote>
        "Em 30 dias recuperamos R$ 28 mil em carrinhos abandonados que antes simplesmente sumiam.
         O ROI foi imediato e a implantação levou menos de uma semana."
      </blockquote>
      <cite>Carlos M. <span>— Diretor de E-commerce, Loja de Moda SP</span></cite>
    </div>
    <div class="testimonial">
      <blockquote>
        "Nossa inadimplência caiu 58% no primeiro mês. As mensagens são personalizadas e os
         clientes respondem — algo que nunca acontecia com e-mail."
      </blockquote>
      <cite>Ana L. <span>— CEO, E-commerce de Suplementos</span></cite>
    </div>

    <!-- 8. PRÓXIMOS PASSOS -->
    <div class="section-title" style="margin-top:40px">
      <div class="section-num">8</div>
      <h2>Próximos passos</h2>
    </div>
    <div class="divider"></div>
    <div class="steps-grid">
      <div class="step-card">
        <div class="step-icon">📞</div>
        <h4>1. Alinhar proposta</h4>
        <p>Reunião de 30 min para tirar dúvidas e ajustar o escopo</p>
      </div>
      <div class="step-card">
        <div class="step-icon">✍️</div>
        <h4>2. Assinar contrato</h4>
        <p>Contrato digital, sem burocracia, 100% online</p>
      </div>
      <div class="step-card">
        <div class="step-icon">⚙️</div>
        <h4>3. Onboarding</h4>
        <p>Nossa equipe cuida de toda a implantação técnica</p>
      </div>
      <div class="step-card">
        <div class="step-icon">📈</div>
        <h4>4. Resultados</h4>
        <p>Primeiros resultados em até 7 dias após o go live</p>
      </div>
    </div>

  </div><!-- /content -->

  <!-- CTA FOOTER -->
  <div class="cta-footer">
    <h2>Vamos começar?</h2>
    <p>Esta proposta é válida por 30 dias. Entre em contato agora e garanta a implantação esta semana.</p>
    <a class="cta-btn" href="https://wa.me/5500000000000?text=Quero+contratar+a+solução" target="_blank">
      💬 Aceitar proposta pelo WhatsApp
    </a>
  </div>

  <!-- FOOTER BAR -->
  <div class="footer-bar">
    <span>Proposta Comercial Confidencial — Abril 2026</span>
    <span>Válida por 30 dias a partir da data de envio</span>
  </div>

</div><!-- /page -->

</body>
</html>
```

---

## ✅ Checklist rápido

- [ ] Copiei todo o código HTML acima
- [ ] Colei no Bloco de Notas (ou VS Code)
- [ ] Salvei como `proposta-comercial.html` (tipo: **Todos os arquivos**)
- [ ] Abri no navegador — o documento aparece formatado corretamente

## 💡 Dica — personalizar

| O que mudar | Onde procurar no código |
|-------------|------------------------|
| Nome da empresa cliente | `Para` na meta-bar → `Empresa do Cliente` |
| Número do WhatsApp | `wa.me/5500000000000` → troque pelo seu |
| Preços dos planos | Seção `plan-price` de cada card de plano |
| Projeção de ROI | Seção `roi-box` — valores `roi-num` |
| Assinaturas dos cases | Tags `cite` na seção de cases |
| Data da proposta | Altere `Abril de 2026` na meta-bar e no footer |

## 🖨️ Para imprimir em PDF

1. Abra o arquivo no Chrome
2. `Ctrl + P` (ou `Cmd + P` no Mac)
3. Destino: **Salvar como PDF**
4. Layout: **Retrato**, margens: **Nenhuma**
5. Clique em **Salvar**
