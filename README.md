<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulador Clínico: FISO III - Hipertensão Arterial e Complicações</title>
<style>
  body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f0f4f8;
    color: #333;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    transition: background-color 0.3s ease;
  }
  .container {
    background: #fff;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    max-width: 850px;
    width: 95%;
    position: relative;
    max-height: 90vh;
    overflow-y: auto;
  }
  .header-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #0056b3;
    padding-bottom: 15px;
    margin-bottom: 20px;
  }
  h2 {
    color: #0056b3;
    margin: 0;
    font-size: 1.3em;
  }
  #timer-container {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 1.2em;
    font-weight: bold;
    color: #856404;
    background: #fff3cd;
    padding: 8px 15px;
    border-radius: 5px;
    border: 1px solid #ffeeba;
    transition: all 0.3s ease;
  }
  #timer-container.danger {
    color: #fff;
    background: #dc3545;
    border-color: #dc3545;
    animation: pulse 1s infinite;
  }
  @keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.05); }
    100% { transform: scale(1); }
  }
  .scenario {
    font-size: 1.02em;
    line-height: 1.6;
    margin-bottom: 20px;
    background-color: #e9ecef;
    padding: 15px;
    border-left: 4px solid #0056b3;
    border-radius: 4px;
  }
  .options {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  button.option-btn {
    background-color: #f8f9fa;
    border: 1px solid #ced4da;
    padding: 14px;
    border-radius: 5px;
    cursor: pointer;
    text-align: left;
    font-size: 0.95em;
    transition: background 0.2s, transform 0.1s, border-color 0.2s;
  }
  button.option-btn:hover {
    background-color: #e2e6ea;
    border-color: #b1bcc2;
  }
  .error {
    color: #721c24;
    background-color: #f8d7da;
    padding: 15px;
    border-radius: 5px;
    border-left: 5px solid #dc3545;
    margin-top: 20px;
    display: none;
    font-weight: 500;
  }
  .error-ref {
    font-size: 0.9em;
    font-style: italic;
    margin-top: 10px;
    color: #495057;
  }
  .success, .game-over {
    text-align: center;
  }
  .btn-retry {
    background-color: #0056b3;
    color: white;
    border: none;
    padding: 12px 25px;
    border-radius: 5px;
    font-size: 1.1em;
    cursor: pointer;
    margin-top: 20px;
  }
</style>
</head>
<body>
<div class="container">
  <div class="header-bar" id="header-bar">
    <h2 id="stage-title">Simulação Clínica - FISO III / APS</h2>
    <div id="timer-container">⏱️ <span id="timer">25:00</span></div>
  </div>
  <div id="app"></div>
</div>

<script>
  const stages = [
    {
      title: "Questão 1/10: Nefropatia Hipertensiva",
      scenario: "<b>Cenário UBS:</b> Um paciente de 60 anos, hipertenso crônico sem controle adequado há anos, realiza exames de rotina na UBS. O resultado mostra perda leve da função renal e presença de proteínas na urina (albuminúria).<br><br>Qual é o nome da alteração renal clássica causada pela pressão alta prolongada nesse paciente?",
      options: [
        { text: "A) Glomerulonefrite aguda de origem bacteriana direta.", correct: false },
        { text: "B) Infarto renal bilateral fulminante.", correct: false },
        { text: "C) Nefrosclerose hipertensiva, decorrente do dano vascular crônico nos glomérulos.", correct: true },
        { text: "D) Necrose tubular aguda isolada por uso de analgésicos.", correct: false }
      ],
      errorMsg: "Erro Clínico! A hipertensão arterial sistêmica mal controlada gera estresse mecânico crônico sobre a microvasculatura renal, provocando a nefroesclerose hipertensiva.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial / Bogliolo - Patologia."
    },
    {
      title: "Questão 2/10: Hipertensão Secundária - Endócrina",
      scenario: "<b>Cenário UBS:</b> Um paciente jovem de 28 anos chega à UBS com pressão arterial muito alta (170/100 mmHg) resistente a múltiplos medicamentos. Os exames mostram também o potássio sérico baixo (hipocalemia).<br><br>Entre as causas de hipertensão secundária, qual hipótese endocrinológica deve ser investigada prioritariamente?",
      options: [
        { text: "A) Hipotireoidismo congênito leve.", correct: false },
        { text: "B) Aldosteronismo primário.", correct: true },
        { text: "C) Diabetes mellitus tipo 1.", correct: false },
        { text: "D) Deficiência isolada de vitamina D.", correct: false }
      ],
      errorMsg: "Erro Diagnóstico! O aldosteronismo primário é uma causa endócrina clássica de hipertensão secundária resistente associada à hipocalemia espontânea.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    },
    {
      title: "Questão 3/10: Retinopatia Hipertensiva",
      scenario: "<b>Cenário UBS:</b> Durante o atendimento de rotina na UBS, um paciente hipertenso crônico relata turvação visual leve. O médico avalia o fundo de olho e identifica estreitamento arteriolar focal e cruzamentos arteriovenosos patológicos.<br><br>Como a equipe deve analisar essa manifestação clínica no âmbito das complicações da HAS?",
      options: [
        { text: "A) Como sinais clássicos de retinopatia hipertensiva, refletindo o dano microvascular crônico sistêmico provocado pela pressão alta.", correct: true },
        { text: "B) Como um quadro infeccioso agudo de origem conjuntival sem relação com a pressão arterial.", correct: false },
        { text: "C) Como um sinal exclusivo de catarata senil em estágio avançado.", correct: false },
        { text: "D) Como uma alteração degenerativa benigna restrita ao cristalino.", correct: false }
      ],
      errorMsg: "Erro Semiopsicológico! Os achados fundoscópicos de estreitamento arteriolar refletem a angiopatia hipertensiva, servindo como importante marcador de dano a órgãos-alvo.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    },
    {
      title: "Questão 4/10: Farmacologia e Estenose de Artéria Renal",
      scenario: "<b>Cenário UBS:</b> Um paciente tabagista idoso é atendido na UBS com pressão alta de difícil controle. Logo após o médico iniciar o uso de um Inibidor da ECA (IECA), o paciente apresenta uma piora aguda e importante da função renal (subida da creatinina).<br><br>Qual causa de hipertensão secundária deve ser lembrada?",
      options: [
        { text: "A) Feocromocitoma produtor exclusivo de adrenalina livre.", correct: false },
        { text: "B) Hipertensão essencial primária sem relação com os rins.", correct: false },
        { text: "C) Doença inflamatória aguda da bexiga urinária.", correct: false },
        { text: "D) Estenose (estreitamento) bilateral da artéria renal ou em rim único.", correct: true }
      ],
      errorMsg: "Erro Farmacológico/Fisiopatológico! Na estenose de artéria renal, a filtração glomerular depende da angiotensina II. O bloqueio com IECA remove a constrição compensatória da arteríola eferente, causando queda abrupta da função renal.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    },
    {
      title: "Questão 5/10: Aterosclerose e Doença Arterial Periférica",
      scenario: "<b>Cenário UBS:</b> Um paciente de 58 anos com diabetes e pressão alta relata dor nas panturrilhas ao caminhar curtas distâncias que passa ao descansar. Na UBS, identifica-se um quadro de Doença Arterial Periférica (DAP).<br><br>Como a HAS contribui para esse problema?",
      options: [
        { text: "A) Provocando a dilatação permanente e inofensiva das veias superficiais.", correct: false },
        { text: "B) Impedindo totalmente o fluxo de sangue venoso de retorno ao coração.", correct: false },
        { text: "C) Acelerando o processo de aterosclerose e causando disfunção endotelial crônica nas artérias dos membros.", correct: true },
        { text: "D) Causando hipotensão arterial crônica nos membros inferiores.", correct: false }
      ],
      errorMsg: "Erro Fisiopatológico! A HAS associada ao diabetes danifica o endotélio vascular, acelerando a aterosclerose sistêmica, o que compromete o fluxo arterial nos membros inferiores (DAP).",
      errorRef: "Referência: Bogliolo - Patologia / DBHA."
    },
    {
      title: "Questão 6/10: Síndrome de Cushing e HAS",
      scenario: "<b>Cenário UBS:</b> Uma paciente de 40 anos passa na UBS relatando ganho de peso rápido na região central do corpo, aparecimento de estrias avermelhadas largas e pressão alta recente.<br><br>Entre as causas secundárias de hipertensão, qual condição endócrina apresenta esse perfil clássico?",
      options: [
        { text: "A) Hipotireoidismo leve assintomático.", correct: false },
        { text: "B) Síndrome de Cushing (excesso de glicocorticoides).", correct: true },
        { text: "C) Diabetes insipidus nefrogênico.", correct: false },
        { text: "D) Hipertireoidismo primário isolado.", correct: false }
      ],
      errorMsg: "Erro Diagnóstico! O quadro clínico de ganho de peso central, estrias rubras e HAS sugere fortemente excesso crônico de cortisol (Síndrome de Cushing).",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    },
    {
      title: "Questão 7/10: Repercussão Cardíaca da HAS",
      scenario: "<b>Cenário UBS:</b> Um paciente hipertenso de 62 anos procura a UBS com dor no peito em aperto aos esforços físicos (angina). O médico explica que o coração sofreu consequências da pressão alta associada à aterosclerose nas coronárias.<br><br>Qual o principal mecanismo associado à HAS que predispõe à isquemia?",
      options: [
        { text: "A) A redução imediata da frequência cardíaca gerando desmaios frequentes.", correct: false },
        { text: "B) O afinamento excessivo das paredes de todas as artérias do corpo.", correct: false },
        { text: "C) A diminuição permanente da resistência vascular em órgãos nobres.", correct: false },
        { text: "D) O aumento do trabalho cardíaco exigido pela pressão alta, somado ao estreitamento das artérias coronárias por placas.", correct: true }
      ],
      errorMsg: "Erro Fisiopatológico! A HAS eleva a pós-carga, aumentando o trabalho miocárdico e o consumo de oxigênio, enquanto a disfunção endotelial acelera a formação de placas coronarianas.",
      errorRef: "Referência: Guyton e Hall - Tratado de Fisiologia Médica."
    },
    {
      title: "Questão 8/10: Apneia do Sono e HAS Resistente",
      scenario: "<b>Cenário UBS:</b> Na UBS, um paciente obeso, com hipertensão de difícil controle, relata roncos muito fortes à noite, engasgos frequentes e muita sonolência durante o dia.<br><br>Qual causa secundária de hipertensão deve ser investigada?",
      options: [
        { text: "A) Apneia Obstrutiva do Sono (AOS).", correct: true },
        { text: "B) Glomerulonefrite crônica bacteriana.", correct: false },
        { text: "C) Coarctação congênita da aorta abdominal.", correct: false },
        { text: "D) Hipertensão pulmonar primária isolada.", correct: false }
      ],
      errorMsg: "Erro Clínico! A AOS provoca hipóxia intermitente durante o sono, induzindo intensa hiperativação simpática e estresse oxidativo que sustentam a HAS resistente.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    },
    {
      title: "Questão 9/10: Farmacologia - Mecanismo dos IECAs",
      scenario: "<b>Cenário UBS:</b> Um paciente hipertenso e diabético inicia tratamento medicamentoso na UBS com um Inibidor da Enzima Conversora de Angiotensina (IECA).<br><br>Do ponto de vista da farmacologia cardiovascular, qual é o mecanismo de ação primário dessa medicação?",
      options: [
        { text: "A) Bloqueio direto dos receptores beta-1 adrenérgicos no coração.", correct: false },
        { text: "B) Inibição da conversão de angiotensina I em angiotensina II, reduzindo a vasoconstrição.", correct: true },
        { text: "C) Aumento direto da reabsorção de sódio e água nos túbulos renais distais.", correct: false },
        { text: "D) Estímulo direto à secreção de aldosterona pelas glândulas adrenais.", correct: false }
      ],
      errorMsg: "Erro Farmacológico! Os IECAs bloqueiam a conversão de Angiotensina I em Angiotensina II, reduzindo a vasoconstrição sistêmica e a liberação de aldosterona.",
      errorRef: "Referência: Guyton e Hall - Tratado de Fisiologia Médica."
    },
    {
      title: "Questão 10/10: Abordagem Multiprofissional na APS",
      scenario: "<b>Cenário UBS:</b> A equipe multiprofissional da UBS planeja uma estratégia de intervenção para reduzir a morbimortalidade em pacientes com HAS mal controlada.<br><br>Com base nas diretrizes de atenção primária, qual conduta integrada reúne adequadamente o manejo ideal da HAS?",
      options: [
        { text: "A) Focar exclusivamente na distribuição mensal de medicamentos padronizados, dispensando a solicitação de exames de rotina.", correct: false },
        { text: "B) Encaminhar imediatamente todos os hipertensos da comunidade para hospitais terciários de alta complexidade.", correct: false },
        { text: "C) Realizar busca ativa, promover a adesão ao tratamento medicamentoso e não medicamentoso, rastrear lesões de órgãos-alvo e investigar causas secundárias em casos resistentes.", correct: true },
        { text: "D) Substituir o tratamento farmacológico por medidas de relaxamento isoladas.", correct: false }
      ],
      errorMsg: "Erro de Gestão em Saúde! A abordagem multiprofissional na UBS envolve controle rigoroso da PA, busca ativa, rastreio de lesões de órgãos-alvo e manejo integrado.",
      errorRef: "Referência: Diretrizes Brasileiras de Hipertensão Arterial (DBHA)."
    }
  ];

  // --- LÓGICA DE EMBARALHAMENTO (RANDOMIZAÇÃO) ---
  function shuffleArray(array) {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
  }

  stages.forEach(stage => {
    // 1. Remove as letras fixas originais (A), B), C), D)) da string base
    stage.options.forEach(opt => {
      opt.text = opt.text.replace(/^[A-E]\)\s*/, '');
    });
    // 2. Embaralha as alternativas da questão
    shuffleArray(stage.options);
  });
  // -----------------------------------------------

  let currentStage = 0;
  let timeLeft = 1500; // 25 minutos
  let timerInterval;
  
  const appDiv = document.getElementById('app');
  const timerDiv = document.getElementById('timer');
  const timerContainer = document.getElementById('timer-container');
  const titleDiv = document.getElementById('stage-title');
  const headerBar = document.getElementById('header-bar');

  function updateTimerDisplay() {
    if (timeLeft < 0) timeLeft = 0;
    const minutes = Math.floor(timeLeft / 60);
    const seconds = timeLeft % 60;
    timerDiv.textContent = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
    if (timeLeft <= 180 && timeLeft > 0) {
      timerContainer.classList.add('danger');
    } else {
      timerContainer.classList.remove('danger');
    }
  }

  function startTimer() {
    updateTimerDisplay();
    timerInterval = setInterval(() => {
      timeLeft--;
      updateTimerDisplay();
      if (timeLeft <= 0) {
        clearInterval(timerInterval);
        gameOver();
      }
    }, 1000);
  }

  function gameOver() {
    headerBar.style.display = 'none';
    appDiv.innerHTML = `
      <div class="game-over">
        <h2 style="color:#dc3545;">Tempo Esgotado! 🚑</h2>
        <p>O tempo encerrou e o simulador foi encerrado.</p>
        <button class="btn-retry" onclick="location.reload()">Reiniciar Simulador</button>
      </div>
    `;
  }

  function renderStage() {
    if (currentStage >= stages.length) {
      clearInterval(timerInterval);
      headerBar.style.display = 'none';
      appDiv.innerHTML = `
        <div class="success">
          <h2 style="color:#28a745; margin-bottom: 10px;">🎉 Simulação Concluída com Sucesso!</h2>
          <p>Você completou todas as etapas do simulador clínico integrado para o eixo FISO III.</p>
          <hr style="border: 1px solid #d4edda; margin: 20px 0;">
        </div>
      `;
      return;
    }

    const stage = stages[currentStage];
    titleDiv.textContent = stage.title;
    
    let html = `<div class="scenario">${stage.scenario}</div><div class="options">`;
    const letters = ['A', 'B', 'C', 'D', 'E']; // Vetor de indexação de letras
    
    stage.options.forEach((opt, index) => {
      // Reinsere a letra sequencial independentemente de qual alternativa caiu na posição
      html += `<button class="option-btn" onclick="checkAnswer(${index})"><strong>${letters[index]})</strong> ${opt.text}</button>`;
    });
    
    html += `</div><div class="error" id="errorMsg"></div>`;
    appDiv.innerHTML = html;
  }

  window.checkAnswer = function(index) {
    const stage = stages[currentStage];
    if (stage.options[index].correct) {
      currentStage++;
      renderStage();
    } else {
      const errorDiv = document.getElementById('errorMsg');
      errorDiv.style.display = 'block';
      errorDiv.innerHTML = `<strong>${stage.errorMsg}</strong><div class="error-ref">${stage.errorRef}</div>`;
      timeLeft = Math.max(0, timeLeft - 60);
      updateTimerDisplay();
      document.body.style.backgroundColor = '#f8d7da';
      setTimeout(() => { document.body.style.backgroundColor = '#f0f4f8'; }, 400);
      if (timeLeft === 0) gameOver();
    }
  }

  startTimer();
  renderStage();
</script>
</body>
</html>
  
