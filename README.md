<!DOCTYPE html>
<html>
<body>
  <canvas id="juego" width="400" height="300" style="border:1px solid black;"></canvas>
  <div style="margin-top: 10px;">
    <button id="izq" style="font-size: 24px; padding: 10px 20px;">⬅️</button>
    <button id="der" style="font-size: 24px; padding: 10px 20px;">➡️</button>
    <button id="pegar" style="font-size: 24px; padding: 10px 20px;">💥</button>
    <button id="agarrar" style="font-size: 24px; padding: 10px 20px;">✊</button>
  </div>
  <script>
    const canvas = document.getElementById("juego");
    const ctx = canvas.getContext("2d");

    const suelo = 260;
    let planetaInicio = 40;
    let planetaFin = 340;
    let edificios = [
      { x: 150, width: 50, height: 100, levantado: false },
      { x: 230, width: 60, height: 140, levantado: false }
    ];
    let titan = { x: 105, y: suelo - 40, size: 40, speed: 5, golpeando: false, agarrando: false };
    let enemigos = [
      { x: 300, y: suelo - 20, size: 20, speed: 2 }
    ];
    let puntos = 0;
    let camaraX = 0;

    let moverIzq = false;
    let moverDer = false;

    const btnIzq = document.getElementById("izq");
    const btnDer = document.getElementById("der");
    const btnPegar = document.getElementById("pegar");
    const btnAgarrar = document.getElementById("agarrar");

    btnIzq.addEventListener("touchstart", () => moverIzq = true);
    btnIzq.addEventListener("touchend", () => moverIzq = false);
    btnIzq.addEventListener("mousedown", () => moverIzq = true);
    btnIzq.addEventListener("mouseup", () => moverIzq = false);

    btnDer.addEventListener("touchstart", () => moverDer = true);
    btnDer.addEventListener("touchend", () => moverDer = false);
    btnDer.addEventListener("mousedown", () => moverDer = true);
    btnDer.addEventListener("mouseup", () => moverDer = false);

    function darGolpe() {
      titan.golpeando = true;
      setTimeout(() => { titan.golpeando = false; }, 150);
    }

    function alternarAgarre() {
      titan.agarrando = !titan.agarrando;
      for (let i = 0; i < edificios.length; i++) {
        let ed = edificios[i];
        let cerca = titan.x + titan.size + 15 > ed.x && titan.x - 15 < ed.x + ed.width;
        if (titan.agarrando && cerca && ed.height > 0) {
          ed.levantado = true;
        } else {
          ed.levantado = false;
        }
      }
    }

    btnPegar.addEventListener("click", darGolpe);
    btnAgarrar.addEventListener("click", alternarAgarre);

    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight") moverDer = true;
      if (e.key === "ArrowLeft") moverIzq = true;
      if (e.key === " ") darGolpe();
    });

    document.addEventListener("keyup", (e) => {
      if (e.key === "ArrowRight") moverDer = false;
      if (e.key === "ArrowLeft") moverIzq = false;
    });

    function actualizar() {
      if (moverDer) {
        titan.x += titan.speed;
        if (titan.x + titan.size > planetaFin - 20) {
          planetaFin += titan.speed;
        }
      }
      if (moverIzq) {
        titan.x -= titan.speed;
        if (titan.x < planetaInicio + 20) {
          planetaInicio -= titan.speed;
        }
      }

      camaraX = titan.x - canvas.width / 2 + titan.size / 2;

      ctx.clearRect(0, 0, canvas.width, canvas.height);

      ctx.save();
      ctx.translate(-camaraX, 0);

      ctx.fillStyle = "brown";
      ctx.fillRect(planetaInicio, suelo, planetaFin - planetaInicio, canvas.height - suelo);

      for (let i = 0; i < edificios.length; i++) {
        let ed = edificios[i];
        if (ed.height > 0) {
          if (ed.levantado) {
            ed.x = titan.x + titan.size;
          }
          let yArriba = ed.levantado ? titan.y - ed.height / 2 : suelo - ed.height;
          ctx.fillStyle = ed.levantado ? "darkgray" : "gray";
          ctx.fillRect(ed.x, yArriba, ed.width, ed.height);

          if (!ed.levantado) {
            let alcance = titan.golpeando ? titan.size + 25 : titan.size;
            if (titan.x + alcance > ed.x && titan.x < ed.x + ed.width) {
              let dano = titan.golpeando ? 8 : 2;
              ed.height = Math.max(0, ed.height - dano);
              puntos += 1;
            }
          }
        }
      }

      for (let i = enemigos.length - 1; i >= 0; i--) {
        let en = enemigos[i];
        en.x -= en.speed;
        ctx.fillStyle = "red";
        ctx.fillRect(en.x, en.y, en.size, en.size);

        let golpeaEnemigo = titan.golpeando && titan.x + titan.size + 25 > en.x && titan.x < en.x + en.size;
        if (golpeaEnemigo) {
          enemigos.splice(i, 1);
          puntos += 10;
        }
      }

      ctx.fillStyle = titan.golpeando ? "orange" : (titan.agarrando ? "blue" : "green");
      ctx.fillRect(titan.x, titan.y, titan.size, titan.size);

      ctx.restore();

      ctx.fillStyle = "black";
      ctx.font = "20px Arial";
      ctx.fillText("Puntos: " + puntos, 20, 30);

      requestAnimationFrame(actualizar);
    }

    actualizar();
  </script>
</body>
</html>
