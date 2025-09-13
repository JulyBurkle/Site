<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="Juliana Holtz — Sites modernos e estratégicos que conectam pessoas ao seu negócio. Diagnóstico grátis, hospedagem e e-mail profissional." />
  <title>Juliana Holtz — Sites que conectam clientes à sua marca</title>
  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <!-- Tailwind Play CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    :root{
      --bordo:#6B0A0A; /* bordo profundo */
      --dourado:#C6A15C; /* dourado suave */
      --off:#FFF9F7;
    }
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;}
    h1,h2,h3{font-family:'Playfair Display', serif}
    .btn-prim{background:linear-gradient(90deg,var(--bordo),#8B1212);color:white}
    .btn-prim:hover{transform:translateY(-3px)}
    .accent{color:var(--bordo)}
    .gold{color:var(--dourado)}
  </style>
</head>
<body class="bg-white text-gray-800 antialiased leading-relaxed">

<!-- NAV -->
<nav class="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
  <a class="flex items-center gap-3" href="#"><div class="w-10 h-10 rounded-full bg-gradient-to-br from-rose-600 to-rose-400 flex items-center justify-center text-white font-semibold">JH</div><span class="font-semibold">Juliana Holtz</span></a>
  <div class="hidden md:flex items-center gap-6 text-sm">
    <a href="#servicos" class="hover:underline">Serviços</a>
    <a href="#portifolio" class="hover:underline">Portfólio</a>
    <a href="#contato" class="hover:underline">Contato</a>
    <a href="#diagnostico" class="btn-prim px-4 py-2 rounded-2xl text-sm">Quero meu diagnóstico grátis</a>
  </div>
  <div class="md:hidden"> <!-- mobile CTA -->
    <a href="#diagnostico" class="text-sm btn-prim px-3 py-2 rounded-2xl">Diagnóstico</a>
  </div>
</nav>

<!-- HERO -->
<header class="bg-[var(--off)]">
  <div class="max-w-6xl mx-auto px-6 py-20 lg:flex lg:items-center lg:justify-between">
    <div class="lg:w-1/2">
      <h1 class="text-4xl lg:text-5xl font-semibold leading-tight mb-4">✨ <span class="accent">Conecte seu negócio</span> aos clientes certos — sites que encantam e convertem.</h1>
      <p class="text-lg text-gray-700 mb-6">Um site bem construído não é apenas uma vitrine: é a porta de entrada para atrair, envolver e gerar resultados reais para sua marca. Desenvolvemos websites modernos, rápidos e estratégicos — com hospedagem e e-mail profissional.</p>
      <div class="flex gap-4 items-center">
        <a href="#diagnostico" class="btn-prim inline-block px-6 py-3 rounded-2xl font-medium shadow transition-transform">Quero meu diagnóstico grátis</a>
        <a href="#portifolio" class="underline">Ver portfólio</a>
      </div>
      <p class="text-sm text-gray-500 mt-4">Sem compromisso • Atendimento humano • Resposta rápida</p>

      <!-- trust strip -->
      <div class="mt-8 flex flex-wrap gap-4 items-center text-sm text-gray-600">
        <span class="px-3 py-2 bg-white rounded-lg shadow">+ de 50 projetos</span>
        <span class="px-3 py-2 bg-white rounded-lg shadow">Hospedagem & e-mail profissional</span>
        <span class="px-3 py-2 bg-white rounded-lg shadow">Suporte pós-lançamento</span>
      </div>
    </div>

    <div class="mt-10 lg:mt-0 lg:w-1/2 flex justify-center">
      <div class="w-full max-w-md rounded-3xl shadow-lg overflow-hidden" aria-hidden="true">
        <img src="https://images.unsplash.com/photo-1526378725175-2005bdb5b241?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=4f6a3e6b0b2b6f63e6ad3f1f3f3b2a1a" alt="Mockup de site" class="w-full h-64 object-cover">
        <div class="p-6 bg-white">
          <h3 class="font-semibold mb-2">Design que seduz e vende</h3>
          <p class="text-sm text-gray-600">Layouts pensados para envolver o cliente ideal e transformar interesse em contato.</p>
        </div>
      </div>
    </div>
  </div>
</header>

<!-- O QUE EU ENTREGO -->
<section id="servicos" class="max-w-6xl mx-auto px-6 py-14">
  <div class="grid md:grid-cols-3 gap-6">
    <div class="p-6 rounded-2xl border shadow-sm">
      <h4 class="text-xl font-semibold mb-2">Criação de Sites Profissionais</h4>
      <p class="text-sm text-gray-600 mb-3">Sites completos, responsivos e otimizados para conversão — seu negócio com presença profissional que gera confiança.</p>
      <span class="text-sm gold font-semibold">Benefício:</span> <span class="text-sm">Mais visibilidade e clientes reais.</span>
    </div>
    <div class="p-6 rounded-2xl border shadow-sm">
      <h4 class="text-xl font-semibold mb-2">Hospedagem & E-mail Profissional</h4>
      <p class="text-sm text-gray-600 mb-3">Serviço estável para manter sua marca online e comunicação profissional com domínio e e-mails confiáveis.</p>
      <span class="text-sm gold font-semibold">Benefício:</span> <span class="text-sm">Credibilidade e comunicação que funciona.</span>
    </div>
    <div class="p-6 rounded-2xl border shadow-sm">
      <h4 class="text-xl font-semibold mb-2">Conteúdo & Design Estratégico</h4>
      <p class="text-sm text-gray-600 mb-3">Paleta, tipografia e textos pensados para conectar emocionalmente e converter visitantes em clientes.</p>
      <span class="text-sm gold font-semibold">Benefício:</span> <span class="text-sm">Reconhecimento e profissionalismo percebido pelo cliente.</span>
    </div>
  </div>
</section>

<!-- COMO FUNCIONA -->
<section class="bg-rose-50 py-12">
  <div class="max-w-4xl mx-auto px-6 text-center">
    <h2 class="text-2xl font-semibold mb-4">Como funciona — 3 passos simples</h2>
    <div class="grid md:grid-cols-3 gap-6 mt-6">
      <div class="p-6 bg-white rounded-2xl shadow">
        <h3 class="font-semibold mb-2">1. Briefing rápido</h3>
        <p class="text-sm text-gray-600">Entendo seu negócio, público e objetivos para desenhar a solução certa.</p>
      </div>
      <div class="p-6 bg-white rounded-2xl shadow">
        <h3 class="font-semibold mb-2">2. Design estratégico</h3>
        <p class="text-sm text-gray-600">Layout que converte + identidade visual alinhada à sua essência.</p>
      </div>
      <div class="p-6 bg-white rounded-2xl shadow">
        <h3 class="font-semibold mb-2">3. Lançamento & suporte</h3>
        <p class="text-sm text-gray-600">Treinamento rápido e suporte pós-lançamento — parceria contínua.</p>
      </div>
    </div>
  </div>
</section>

<!-- CASE / PROVA SOCIAL -->
<section id="portifolio" class="max-w-6xl mx-auto px-6 py-14">
  <h2 class="text-2xl font-semibold mb-6">Resultados & Depoimentos</h2>
  <div class="grid md:grid-cols-2 gap-6">
    <div class="p-6 border rounded-2xl">
      <h3 class="font-semibold mb-2">[Nome do cliente] — Aumento de contatos</h3>
      <p class="text-sm text-gray-600 mb-4">Em X semanas aumentamos contatos em Y% usando uma landing page focada e integração com WhatsApp.</p>
      <blockquote class="text-sm italic text-gray-700">“Juliana transformou nosso site em uma máquina de captação — atendimento excelente.”</blockquote>
    </div>
    <div class="p-6 border rounded-2xl">
      <h3 class="font-semibold mb-2">Projeto destaque</h3>
      <p class="text-sm text-gray-600 mb-4">Problema → Ação → Resultado: redesign da home, otimização de velocidade e melhoria no CTA resultaram em +30% de leads.</p>
    </div>
  </div>
</section>

<!-- PACOTES -->
<section class="bg-white py-12">
  <div class="max-w-6xl mx-auto px-6">
    <h2 class="text-2xl font-semibold mb-6">Pacotes</h2>
    <div class="grid md:grid-cols-3 gap-6">
      <div class="p-6 rounded-2xl border shadow-sm">
        <h4 class="font-semibold mb-2">Básico</h4>
        <p class="text-sm text-gray-600 mb-4">One-page + formulário</p>
        <div class="font-semibold mb-3">A partir de: R$ X</div>
        <a href="#contato" class="inline-block px-4 py-2 rounded-2xl border">Peça um orçamento</a>
      </div>
      <div class="p-6 rounded-2xl border shadow-sm bg-[linear-gradient(90deg,var(--bordo),#8B1212)] text-white">
        <h4 class="font-semibold mb-2">Profissional (mais vendido)</h4>
        <p class="text-sm mb-4">Site institucional 4–6 páginas + SEO básico</p>
        <div class="font-semibold mb-3">A partir de: R$ Y</div>
        <a href="#contato" class="inline-block px-4 py-2 rounded-2xl bg-gold text-[var(--bordo)] font-semibold">Peça um orçamento</a>
      </div>
      <div class="p-6 rounded-2xl border shadow-sm">
        <h4 class="font-semibold mb-2">Lançamento</h4>
        <p class="text-sm text-gray-600 mb-4">Landing page + integração WhatsApp/CRM</p>
        <div class="font-semibold mb-3">A partir de: R$ Z</div>
        <a href="#contato" class="inline-block px-4 py-2 rounded-2xl border">Peça um orçamento</a>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="bg-rose-50 py-12">
  <div class="max-w-4xl mx-auto px-6">
    <h2 class="text-2xl font-semibold mb-4">Dúvidas frequentes</h2>
    <div class="space-y-4 text-sm text-gray-700">
      <details class="p-4 bg-white rounded-2xl shadow"><summary class="font-semibold">Qual o prazo médio de entrega?</summary><p class="mt-2">Depende do pacote — normalmente entre 7–30 dias após briefing e aprovação.</p></details>
      <details class="p-4 bg-white rounded-2xl shadow"><summary class="font-semibold">Vocês oferecem suporte após o lançamento?</summary><p class="mt-2">Sim — oferecemos suporte e manutenção conforme o plano escolhido.</p></details>
      <details class="p-4 bg-white rounded-2xl shadow"><summary class="font-semibold">Posso mudar o conteúdo depois?</summary><p class="mt-2">Sim — entregamos instruções e fazemos pequenas atualizações conforme combinado.</p></details>
    </div>
  </div>
</section>

<!-- CONTATO -->
<section id="contato" class="max-w-6xl mx-auto px-6 py-14">
  <div class="grid md:grid-cols-2 gap-8 items-start">
    <div>
      <h2 class="text-2xl font-semibold mb-3">Pronto(a) para transformar seu negócio?</h2>
      <p class="text-sm text-gray-600 mb-4">Preencha o formulário ou fale direto comigo pelo WhatsApp — respondo rápido.</p>
      <ul class="text-sm space-y-2 text-gray-700">
        <li><strong>Email:</strong> contato@seudominio.com</li>
        <li><strong>WhatsApp:</strong> <a href="https://wa.me/55SEUNUMERO" class="underline">(xx) xxxxx-xxxx</a> <!-- Substitua --> </li>
        <li><strong>Atendimento:</strong> Resposta em até 24h.</li>
      </ul>
    </div>

    <form action="/submit" method="POST" class="bg-white p-6 rounded-2xl shadow">
      <label class="block text-sm mb-2">Nome <input required name="nome" class="w-full p-3 border rounded mt-1" placeholder="Digite seu nome"></label>
      <label class="block text-sm mb-2">E-mail <input required name="email" type="email" class="w-full p-3 border rounded mt-1" placeholder="seu@exemplo.com"></label>
      <label class="block text-sm mb-2">WhatsApp <input required name="whatsapp" class="w-full p-3 border rounded mt-1" placeholder="(xx) xxxxx-xxxx"></label>
      <label class="block text-sm mb-2">Mensagem <textarea name="mensagem" rows="4" class="w-full p-3 border rounded mt-1" placeholder="Conte o que você precisa (site, landing, redesign…)"></textarea></label>
      <div class="flex items-center gap-4 mt-4">
        <button type="submit" class="btn-prim px-5 py-3 rounded-2xl">Enviar mensagem</button>
        <a href="https://wa.me/55SEUNUMERO?text=Ol%C3%A1%20Juliana%2C%20gostaria%20de%20um%20or%C3%A7amento" class="underline">Ou fale pelo WhatsApp</a>
      </div>
      <p class="text-xs text-gray-500 mt-3">Sem compromisso. Resposta em até 24h. Seus dados serão mantidos em privacidade.</p>
    </form>
  </div>
</section>

<!-- FOOTER -->
<footer class="bg-gray-50 py-8">
  <div class="max-w-6xl mx-auto px-6 text-sm text-gray-600 flex flex-col md:flex-row items-center justify-between gap-4">
    <div>© <strong>Juliana Holtz</strong> — Sites que conectam pessoas ao seu negócio</div>
    <div class="flex gap-4">
      <a href="#" class="underline">Política de Privacidade</a>
      <a href="#" class="underline">Termos</a>
    </div>
  </div>
</footer>

</body>
</html>

