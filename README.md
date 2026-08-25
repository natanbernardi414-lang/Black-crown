<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Black Crown Barbearia</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: #111;
      color: white;
    }

    /* MENU */
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      padding: 20px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(17,17,17,0.95);
      z-index: 100;
    }

    .logo {
      font-size: 22px;
      font-weight: bold;
      letter-spacing: 2px;
    }

    .logo span {
      color: #d6a84f;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
    }

    nav a:hover {
      color: #d6a84f;
    }

    /* INÍCIO */
    header {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding: 100px 8%;
      background: linear-gradient(135deg, #111, #292929);
    }

    .hero {
      max-width: 650px;
    }

    .tag {
      color: #d6a84f;
      text-transform: uppercase;
      letter-spacing: 3px;
      font-size: 14px;
    }

    h1 {
      font-size: clamp(45px, 8vw, 75px);
      line-height: 1;
      margin: 20px 0;
    }

    h1 span {
      color: #d6a84f;
    }

    .hero p {
      color: #bbb;
      margin-bottom: 30px;
      font-size: 17px;
    }

    .btn {
      display: inline-block;
      padding: 14px 25px;
      background: #d6a84f;
      color: #111;
      text-decoration: none;
      font-weight: bold;
      border-radius: 6px;
    }

    .btn:hover {
      transform: translateY(-3px);
    }

    /* SEÇÕES */
    section {
      padding: 80px 8%;
      max-width: 1200px;
      margin: auto;
    }

    .titulo {
      text-align: center;
      margin-bottom: 45px;
    }

    .titulo small {
      color: #d6a84f;
      text-transform: uppercase;
      letter-spacing: 2px;
    }

    .titulo h2 {
      font-size: 40px;
      margin-top: 8px;
    }

    /* SERVIÇOS */
    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .card {
      background: #1c1c1c;
      padding: 30px;
      border-radius: 12px;
      border: 1px solid #333;
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-7px);
      border-color: #d6a84f;
    }

    .icone {
      font-size: 35px;
    }

    .card h3 {
      margin: 15px 0 8px;
    }

    .card p {
      color: #aaa;
      font-size: 14px;
    }

    .preco {
      color: #d6a84f;
      font-size: 24px;
      font-weight: bold;
      margin-top: 15px;
    }

    /* SOBRE */
    .sobre {
      max-width: none;
      background: #191919;
    }

    .sobre-conteudo {
      max-width: 1200px;
      margin: auto;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
      align-items: center;
    }

    .sobre p {
      color: #bbb;
      line-height: 1.8;
    }

    .info {
      background: #111;
      padding: 30px;
      border-radius: 12px;
      border: 1px solid #333;
    }

    .info h3 {
      margin-bottom: 10px;
    }

    /* CONTATO */
    .contato {
      text-align: center;
    }

    .contato p {
      color: #aaa;
      margin: 15px auto 30px;
      max-width: 600px;
    }

    /* RODAPÉ */
    footer {
      text-align: center;
      padding: 25px;
      background: #080808;
      color: #777;
      font-size: 13px;
    }

    /* CELULAR */
    @media (max-width: 750px) {

      nav a {
        display: none;
      }

      header {
        padding: 100px 7%;
      }

      .cards {
        grid-template-columns: 1fr;
      }

      .sobre-conteudo {
        grid-template-columns: 1fr;
      }

      section {
        padding: 60px 7%;
      }

      .titulo h2 {
        font-size: 32px;
      }
    }
  </style>
</head>

<body>

  <!-- MENU -->
  <nav>
    <div class="logo">
      BLACK <span>CROWN</span>
    </div>

    <div>
      <a href="#servicos">Serviços</a>
      <a href="#sobre">Sobre</a>
      <a href="#contato">Contato</a>
    </div>
  </nav>


  <!-- INÍCIO -->
  <header>

    <div class="hero">

      <div class="tag">
        Barbearia • Estilo • Tradição
      </div>

      <h1>
        Seu estilo.<br>
        <span>Sua coroa.</span>
      </h1>

      <p>
        Cortes modernos, barba impecável e aquele
        atendimento de respeito.
      </p>

      <a class="btn" href="#contato">
        Agendar horário
      </a>

    </div>

  </header>


  <!-- SERVIÇOS -->
  <section id="servicos">

    <div class="titulo">
      <small>O que fazemos</small>
      <h2>Serviços</h2>
    </div>

    <div class="cards">

      <div class="card">
        <div class="icone">✂️</div>

        <h3>Corte Masculino</h3>

        <p>
          Corte personalizado de acordo
          com seu estilo.
        </p>

        <div class="preco">
          R$ 35
        </div>
      </div>


      <div class="card">
        <div class="icone">🧔</div>

        <h3>Barba</h3>

        <p>
          Acabamento completo para deixar
          sua barba alinhada.
        </p>

        <div class="preco">
          R$ 25
        </div>
      </div>


      <div class="card">
        <div class="icone">👑</div>

        <h3>Corte + Barba</h3>

        <p>
          O combo completo para sair
          daqui renovado.
        </p>

        <div class="preco">
          R$ 55
        </div>
      </div>

    </div>

  </section>


  <!-- SOBRE -->
  <section class="sobre" id="sobre">

    <div class="sobre-conteudo">

      <div>

        <div class="titulo" style="text-align:left">
          <small>Sobre nós</small>

          <h2>
            Mais que um corte.
          </h2>
        </div>

        <p>
          A Black Crown é uma barbearia fictícia
          criada para demonstrar como poderia ser
          um site profissional para um negócio.
        </p>

        <br>

        <p>
          Nosso objetivo é unir um visual clássico
          com uma experiência moderna e descontraída.
        </p>

      </div>


      <div class="info">

        <h3>📍 Onde estamos</h3>

        <p>
          Rua das Palmeiras, 123<br>
          Centro — Cidade Exemplo, MG
        </p>

        <br>

        <h3>🕐 Horários</h3>

        <p>
          Segunda a sexta: 09h às 19h<br>
          Sábado: 09h às 17h
        </p>

      </div>

    </div>

  </section>


  <!-- CONTATO -->
  <section class="contato" id="contato">

    <div class="titulo">

      <small>Fale com a gente</small>

      <h2>
        Pronto para renovar o visual?
      </h2>

    </div>

    <p>
      Agende seu horário e venha conhecer
      a Black Crown.
    </p>

    <a
      class="btn"
      href="#"
      onclick="agendar()"
    >
      📱 Agendar pelo WhatsApp
    </a>

  </section>


  <!-- RODAPÉ -->
  <footer>

    © 2026 Black Crown Barbearia

  </footer>


  <script>

    function agendar() {

      alert(
        "Este é um botão de demonstração! 😎\n\n" +
        "Em um site real, ele poderia abrir o WhatsApp da barbearia."
      );

    }

  </script>

</body>
</html>
