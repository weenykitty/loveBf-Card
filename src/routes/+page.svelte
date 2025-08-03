<script>
  let openEnvelope = $state(false)
  let openLetter = $state(false)
  let showLetter = $state(false)

  const handleClickEnvelope = () => {
    openEnvelope = !openEnvelope;
    if (!openLetter) {
      setTimeout(() => {
        showLetter = true;
        setTimeout(() => {
          showLetter = false;
          openLetter = true;
        }, 500);
      }, 1000);
    }
  }
  const handleKeyDownEnvelope = (event) => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      handleClickEnvelope();
    }
  }

  const handleClickLetter = () => {
    if (openLetter) {
      showLetter = true;
      setTimeout(() => {
        showLetter = false;
        openLetter = false;
      }, 500)
    }
  }
  const handleKeyDownLetter = (event) => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      handleClickLetter();
    }
  }
</script>


<h1>~ Feliz dia mi amorcito ~ 🥹💗</h1>
<div class="container">
  <div class={`wrap ${openEnvelope ? 'envelope-open' : ''}`}>
    <div
      class='envelope'
      role="button"
      tabindex={0}
      onclick={handleClickEnvelope}
      onkeydown={handleKeyDownEnvelope}
    >
      <div
        class={`
          letter
          ${openLetter ? 'letter-open' : ''}
          ${showLetter ? 'letter-show' : ''}
        `}
        role="button"
        tabindex={4}
        onclick={handleClickLetter}
        onkeydown={handleKeyDownLetter}
      >
        <div class="content">
          <strong>Mi amor Are</strong>:
          <p>Mi amor hoy dia es <strong>Tu dia especial</strong>, hoy vamos a divertirnos pasarla bien seguir <strong>mejorando cada vez mas</strong> como lo hemos estado logrando, perdon si no te gustan las cartas ami tmb se me hacen un poco aburridas pero en este caso es virtual e interactivo la que te hice, y pues me parecio interesante hacerla para ti, te ano unu, mi amor 😽.</p>
          <p>Que quieres hacer el dia de hoy?, hay que hacer cosas que te gustan. Y bueno las cosas que te gustan me gustan tambien a mi asi que e sta bien uwu, , <strong>hay que disfrutarlo hoy dia y siempre</strong>.
          </p>
          <p>PDST: K mrd se pone aqui wn xd, lo unico que se esque tienen esto ni se para que, pero no tienen las cartillas, pero bueno loviu.</p>

        </div>
      </div>
    </div>
    <div
      class="heart"
      role="button"
      tabindex={1}
      onclick={handleClickEnvelope}
      onkeydown={handleKeyDownEnvelope}
    ></div>
    <div class="solapa-right"
      role="button"
      tabindex={2}
      onclick={handleClickEnvelope}
      onkeydown={handleKeyDownEnvelope}
    ></div>
    <div class="solapa-left"
      role="button"
      tabindex={3}
      onclick={handleClickEnvelope}
      onkeydown={handleKeyDownEnvelope}
    ></div>
  </div>
</div>

<style>
  h1 {
    font-family: "Playwrite AU SA", cursive;
    text-align: center;
    font-size: 60px;
    margin-bottom: 50px;
    color: #444;
  }
  .container {
    width: 400px;
  }
  .wrap {
    position: relative;
    border-radius: 10px;
    background-color: var(--background-envelope);
    box-shadow: 0 0 40px var(--shadow);
  }
  .envelope {
    position: relative;
    width: 400px;
    height: 300px;
  }
  .envelope::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    z-index: 4;
    border-top: 180px solid var(--solapa-envelope);
    border-right: 200px solid transparent;
    border-left: 200px solid transparent;
    transform-origin: top;
    transition: all 0.5s ease-in-out 0.7s;
    border-radius: 10px;
  }
  .solapa-right {
    position: absolute;
    inset: 0;
    clip-path: polygon(100% 0, 0% 100%, 100% 100%);
    background-color: var(--body-envelope);
    border-bottom-right-radius: 10px;
    border-top-right-radius: 10px;
    border-bottom-left-radius: 10px;
  }
  .solapa-left {
    position: absolute;
    inset: 0;
    clip-path: polygon(0 0, 0 100%, 100% 100%);
    background-color: var(--body-envelope);
    border-top-left-radius: 10px;
    border-bottom-left-radius: 10px;
    border-bottom-right-radius: 10px;
  }
  .letter {
    position: absolute;
    bottom: 0;
    width: 100%;
    height: 100%;
    background-color: var(--primary);
    text-align: center;
    box-shadow: 0 0 5px var(--shadow);
    padding: 20px;
    border-radius: 10px;
    transition: transform 0.5s ease-in-out;
  }
  .content {
    font-family: "Gill Sans", Calibri, sans-serif;
    color: var(--text);
    text-align: left;
    border: 3px dotted var(--text);
    padding: 10px;
    height: 100%;
    line-height: 16px;
    cursor: pointer;
  }
  .heart {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 30px;
    height: 30px;
    background-color: var(--heart);
    transform: translate(-50%,0) rotate(45deg);
    transition: transform 0.5s ease-in-out 1s;
    z-index: 999;
    cursor: pointer;
  }
  .heart::before,
  .heart::after {
    content: "";
    position: absolute;
    width: 30px;
    height: 30px;
    background-color: var(--heart);
    border-radius: 100%;
  }
  .heart:before {
    top: -15px;
  }
  .heart::after {
    right: 15px;
  }

  .envelope-open .envelope::before {
    transform: rotateX(180deg);
    z-index: 0;
  }

  .letter.letter-show {
    transform: translateY(-290px);
  }

  .letter.letter-open {
    z-index:10000;
  }

  @media screen and (max-width:400px) {
    .container {
      width: 300px;
    }
    .envelope {
      width: 300px;
      height: 250px;
    }
    .wrap::before {
      border-top: 150px solid var(--solapa-envelope);
      border-right: 150px solid transparent;
      border-left: 150px solid transparent;
    }
  }
</style>