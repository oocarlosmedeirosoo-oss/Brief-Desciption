<h1 align="center">
  <span id="typewriter">Hello World, I'm Carlos Medeiros! 👋</span>
  <span class="cursor">|</span>
</h1>

<style>
  #typewriter {
    font-size: 1.8rem;
    font-weight: bold;
    background: linear-gradient(90deg, #3776ab, #ffd343);
    -webkit-background-clip: text;
    -webkit-text-commit-color: transparent;
    color: #3776ab; /* Fallback color */
    white-space: nowrap;
    overflow: hidden;
    border-right: 4px solid #3776ab;
    animation: 
      typing 3s steps(30, end) forwards,
      blink 0.75s step-end infinite;
    display: inline-block;
    width: 0;
    margin-right: 5px;
  }

  .cursor {
    display: inline-block;
    width: 3px;
    height: 1.8rem;
    background-color: #3776ab;
    animation: blink 0.75s step-end infinite;
    margin-left: 2px;
    vertical-align: middle;
  }

  @keyframes typing {
    from { width: 0; }
    to { width: 100%; }
  }

  @keyframes blink {
    from, to { border-color: transparent; }
    50% { border-color: #3776ab; }
  }
  
  /* Ajuste para telas menores */
  @media (max-width: 600px) {
    #typewriter { font-size: 1.2rem; }
    .cursor { height: 1.2rem; }
  }
</style>
