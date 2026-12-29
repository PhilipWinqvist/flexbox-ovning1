<!DOCTYPE html>
<html lang="sv">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flexbox Parkeringsgarage</title>
  <style>
    body {
      margin: 0;
      padding: 24px;
      background: #121827;
      font-family: Arial, sans-serif;
      color: #4fb3ff;
    }

    h1 {
      text-align: center;
    }

    /* Krav 1: max 800px bred och centrerad */
    .garage {
      max-width: 800px;
      margin: 0 auto;
      padding: 16px;
      background: #1e2a3d;
      border: 2px solid #4a5a70;
      border-radius: 12px;

      /* Krav 2: rutorna på rad */
      display: flex;
      flex-direction: row;

      /* Krav 3: bryt till ny rad när det inte får plats */
      flex-wrap: wrap;

      /* Krav 4: jämnt mellanrum */
      gap: 16px;
    }

    .spot {
      flex: 1 1 calc(25% - 16px);
      min-width: 140px;
      height: 90px;
      background: #2c3a52;
      border: 2px dashed #f0a020;
      border-radius: 8px;

      /* Krav 5: bilen centrerad vågrätt och lodrätt */
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .car {
      font-size: 36px;
    }
  </style>
</head>
<body>
  <h1>Flexbox Parkeringsgarage</h1>

  <div class="garage">
    <div class="spot"><span class="car" id="car1">🚗</span></div>
    <div class="spot"><span class="car" id="car2">🚗</span></div>
    <div class="spot"><span class="car" id="car3">🚗</span></div>
    <div class="spot"><span class="car" id="car4">🚗</span></div>
    <div class="spot"><span class="car" id="car5">🚗</span></div>
    <div class="spot"><span class="car" id="car6">🚗</span></div>
    <div class="spot"><span class="car" id="car7">🚗</span></div>
    <div class="spot"><span class="car" id="car8">🚗</span></div>
  </div>
</body>
</html>
