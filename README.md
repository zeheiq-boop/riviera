<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Colar Riviera Moissanite Premium</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f8f8f8;
      color: #333;
    }
    header {
      background: #000;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    .hero {
      padding: 40px 20px;
      text-align: center;
      background: linear-gradient(135deg, #ffffff, #eaeaea);
    }
    .hero img {
      max-width: 300px;
      border-radius: 10px;
    }
    .hero h1 {
      font-size: 28px;
      margin: 20px 0 10px;
    }
    .hero p {
      font-size: 18px;
      color: #555;
    }
    .price {
      font-size: 32px;
      color: #27ae60;
      margin: 20px 0;
      font-weight: bold;
    }
    .btn {
      background: #27ae60;
      color: #fff;
      padding: 15px 30px;
      text-decoration: none;
      border-radius: 5px;
      font-size: 18px;
      display: inline-block;
      transition: 0.3s;
    }
    .btn:hover {
      background: #219150;
    }
    .section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }
    .features {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
    }
    .feature {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    footer {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 20px;
      font-size: 14px;
    }
    @media (max-width: 600px) {
      .features {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

<header>
  <h2>Joias Premium</h2>
</header>

<section class="hero">
  <img src="https://via.placeholder.com/300" alt="Colar Riviera Moissanite">
  <h1>Colar Riviera Moissanite Premium</h1>
  <p>Brilho intenso e sofisticação em cada detalhe</p>
  <div class="price">R$ 297,00</div>
  <a href="#comprar" class="btn">Comprar Agora</a>
</section>

<section class="section">
  <h2>Por que escolher este colar?</h2>
  <div class="features">
    <div class="feature">💎 Moissanite de alto brilho (mais intenso que diamante)</div>
    <div class="feature">✨ Prata 925 com banho de ródio (não escurece)</div>
    <div class="feature">🔥 Design Riviera sofisticado e atemporal</div>
    <div class="feature">🎁 Ideal para presentes especiais</div>
  </div>
</section>

<section class="section">
  <h2>Descrição</h2>
  <p>
    O Colar Riviera Moissanite Premium combina luxo e elegância em uma peça única.
    Produzido em prata 925 com banho de ródio, garante durabilidade e brilho duradouro.
    As pedras de moissanite proporcionam um efeito luminoso impressionante, perfeito
    para destacar qualquer look.
  </p>
</section>

<section class="section" id="comprar" style="text-align:center;">
  <h2>Garanta o seu agora</h2>
  <p>Estoque limitado. Aproveite a oferta especial!</p>
  <a href="#" class="btn" onclick="comprar()">Finalizar Compra</a>
</section>

<footer>
  © 2026 - Todos os direitos reservados
</footer>

<script>
  function comprar() {
    alert("Redirecionando para pagamento...");
    // aqui você pode colocar link do checkout (Mercado Pago, Stripe, etc)
    window.location.href = "https://seu-checkout.com";
  }
</script>

</body>
</html>
