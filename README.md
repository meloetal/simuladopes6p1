<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulação Clínica Avançada: O Desafio da Pericardite</title>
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
    max-width: 750px;
    width: 90%;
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
  .ecg-box, .eco-box {
    background: #000;
    padding: 12px;
    border-radius: 6px;
    margin: 15px 0;
    text-align: center;
  }
  .ecg-box svg, .eco-box img {
    width: 100%;
    max-width: 450px;
    height: auto;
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
  button.option-btn:active {
    transform: scale(0.98);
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
  .error h4 {
    margin-top: 0;
    margin-bottom: 5px;
    color: #dc3545;
  }
  .error-ref {
    font-size: 0.9em;
    font-style: italic;
    margin-top: 10px;
    color: #495057;
  }
  .success {
    text-align: center;
    color: #155724;
  }
  .success h2 {
    color: #28a745;
    font-size: 2em;
    border: none;
    margin-bottom: 10px;
  }
  .game-over {
    text-align: center;
    color: #721c24;
  }
  .game-over h2 {
    color: #dc3545;
    font-size: 2em;
    border: none;
    margin-bottom: 10px;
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
  .btn-retry:hover {
    background-color: #004494;
  }
  textarea {
    width: 100%;
    height: 140px;
    padding: 10px;
    margin-top: 10px;
    margin-bottom: 20px;
    border: 1px solid #ced4da;
    border-radius: 4px;
    font-family: inherit;
    resize: vertical;
    box-sizing: border-box;
  }
  #final-summary {
    display: none;
    text-align: left;
  }
  #copy-btn {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 1em;
  }
  #copy-btn:hover {
    background-color: #218838;
  }
</style>
</head>
<body>

<div class="container">
  <div class="header-bar" id="header-bar">
    <h2 id="stage-title">Simulação Clínica - Plantão de Urgência</h2>
    <div id="timer-container">
      ⏱️ <span id="timer">15:00</span>
    </div>
  </div>
  <div id="app"></div>
</div>

<script>
  const stages = [
    // ETAPA 1: Clínica, Etiologia e Patologia (2 Questões)
    {
      title: "Etapa 1 (Questão 1/6): Anamnese e Manifestações Clínicas",
      scenario: "<b>Identificação:</b> J.R.M, 35 anos, masculino, hígido.<br><b>Quadro Clínico:</b> Dor torácica retroesternal de forte intensidade há 2 dias, contínua, que piora com inspiração profunda e ao deitar em decúbito dorsal, apresentando alívio marcante ao sentar e inclinar o tronco para frente. Relata IVAS (quadro gripal) há 7 dias. Ao exame físico, ausculta cardíaca revela atrito pericárdico.<br><br>Baseado na semiologia e epidemiologia, qual é o agrupamento correto de hipótese diagnóstica e característica clínica fundamental?",
      options: [
        { text: "A) Infarto Agudo do Miocárdio; dor isquêmica tipicamente irradiada para mandíbula e piorada pelo esforço físico.", correct: false },
        { text: "B) Pericardite Aguda; dor torácica pleurítica e postural (alívio com inclinação anterior) associada a atrito pericárdico.", correct: true },
        { text: "C) Embolia Pulmonar; dispneia súbita e dor pleurítica sem alteração postural com antecedência de quadro viral.", correct: false },
        { text: "D) Dissecção Aórtica Aguda; dor transfixante em dorso com assimetria de pulsos periféricos.", correct: false }
      ],
      errorMsg: "<h4>Erro Clínico!</h4><p>A dor que piora com o decúbito e melhora com a inclinação para frente, precedida por infecção viral, é clássica de inflamação pericárdica.</p>",
      errorRef: "<b>Estudo Dirigido:</b> Consulte <i>Harrison Medicina Interna</i> ou <i>Goldman-Cecil</i> para as manifestações clínicas das doenças do pericárdio."
    },
    {
      title: "Etapa 1 (Questão 2/6): Fisiopatologia e Patologia",
      scenario: "<b>Evolução do Caso:</b> Você identificou o quadro inflamatório inicial. Do ponto de vista anatomopatológico e fisiopatológico, o pericárdio reage à agressão viral ou idiopática desencadeando alterações teciduais específicas.<br><br>Qual é o processo anatomopatológico característico dessa fase inicial da pericardite aguda e sua implicação mecânica?",
      options: [
        { text: "A) Necrose caseosa extensa com liquefação tecidual e rotura da parede livre ventricular.", correct: false },
        { text: "B) Inflamação com exsudação de fibrina, leucócitos e líquido seroso (pericardite fibrinosa), gerando o atrito friccional.", correct: true },
        { text: "C) Proliferação tumoral maligna primária com invasão endotelial endocárdica estrita.", correct: false },
        { text: "D) Fibrose cicatrizante crônica irreversível com calcificação precoce no primeiro dia de sintomas.", correct: false }
      ],
      errorMsg: "<h4>Erro Fisiopatológico!</h4><p>A deposição de fibrina na superfície pericárdica áspera é o substrato morfofuncional que gera o atrito característico e a dor inflamatória.</p>",
      errorRef: "<b>Estudo Dirigido:</b> Revise <i>Robbins e Cotran – Patologia</i> para os padrões de inflamação serosa e fibrinosa do pericárdio."
    },

    // ETAPA 2: Exames Complementares, Imagem e ECG (2 Questões)
    {
      title: "Etapa 2 (Questão 3/6): Eletrocardiografia Avançada",
      scenario: "<b>Exames Complementares:</b> Para descartar sobreposição isquêmica e confirmar o envolvimento miocárdico/epicárdico difuso, você solicita um Eletrocardiograma (ECG).<br><br><b>Analise o traçado eletrocardiográfico abaixo:</b><br><div class='ecg-box'><svg viewBox='0 0 600 150' xmlns='http://www.w3.org/2000/svg'><defs><pattern id='grid' width='10' height='10' patternUnits='userSpaceOnUse'><path d='M 10 0 L 0 0 0 10' fill='none' stroke='#1a331a' stroke-width='0.5'/></pattern><pattern id='bigGrid' width='50' height='50' patternUnits='userSpaceOnUse'><rect width='50' height='50' fill='url(#grid)'/><path d='M 50 0 L 0 0 0 50' fill='none' stroke='#2e592e' stroke-width='1'/></pattern></defs><rect width='600' height='150' fill='url(#bigGrid)'/><polyline fill='none' stroke='#00ff00' stroke-width='2' points='0,75 40,75 50,68 60,75 70,110 85,25 95,35 110,75 140,75 180,75 190,68 200,75 210,110 225,25 235,35 250,75 280,75 320,75 330,68 340,75 350,110 365,25 375,35 390,75 420,75 460,75 470,68 480,75 490,110 505,25 515,35 530,75 560,75 600,75'/></svg></div><br>Qual é o diagnóstico eletrocardiográfico compatível com o traçado visualizado?",
      options: [
        { text: "A) Infradesnivelamento de ST localizado em parede inferior com ondas Q profundas.", correct: false },
        { text: "B) Supradesnivelamento difuso e côncavo do segmento ST associado a infradesnivelamento do intervalo PR.", correct: true },
        { text: "C) Bloqueio divisional anterossuperior esquerdo com padrão S1Q3T3.", correct: false },
        { text: "D) Padrão de Brugada tipo 1 com elevação em sela em precordiais direitas.", correct: false }
      ],
      errorMsg: "<h4>Erro na Interpretação do ECG!</h4><p>Observe a imagem: o supra de ST é difuso e côncavo para cima, acompanhado pelo desnível do segmento PR, típico da pericardite.</p>",
      errorRef: "<b>Estudo Dirigido:</b> Estude <i>Eletrocardiograma (ECG) Essencial (Sanches)</i> ou <i>Friedmann</i> para o padrão evolutivo da pericardite."
    },
    {
      title: "Etapa 2 (Questão 4/6): Ecocardiografia e Tamponamento Cardíaco",
      scenario: "<b>Evolução Grave no Plantão:</b> Um segundo paciente chega com dispneia intensa, hipotensão, abafamento de bulhas e turgência jugular proeminente (Tríade de Beck). Você solicita imediatamente um Ecocardiograma Transtorácico de urgência.<br><br><b>Analise a imagem ecocardiográfica abaixo:</b><br><div class='eco-box'><svg viewBox='0 0 500 500' xmlns='http://www.w3.org/2000/svg'><!-- Fundo Preto --><rect width='500' height='500' fill='#000000'/>
    <!-- Janela do Ultrassom (Cone Acústico) -->
    <path d='M250,20 L480,450 A450,450 0 0,1 20,450 Z' fill='#080808' stroke='#222' stroke-width='2'/>
    <!-- Tecido Cardíaco (Miocárdio) -->
    <path d='M140,220 C140,120 360,120 360,220 C360,320 140,320 140,220 Z' fill='#4a4a4a' filter='blur(1px)'/>
    <circle cx='250' cy='220' r='55' fill='none' stroke='#888' stroke-width='25' opacity='0.6'/>
    <!-- Ventrículo Esquerdo (VE) -->
    <circle cx='250' cy='220' r='25' fill='#000'/>
    <text x='235' y='225' fill='#ffffff' font-size='16' font-weight='bold' font-family='sans-serif'>VE</text>
    <!-- Ventrículo Direito (VD) Colapsado -->
    <path d='M150,180 Q190,140 220,165 Q180,185 165,220 Q140,195 150,180 Z' fill='#000'/>
    <text x='160' y='170' fill='#ffffff' font-size='16' font-weight='bold' font-family='sans-serif'>VD</text>
    <!-- Rótulos de Derrame Pericárdico (DP) -->
    <text x='100' y='240' fill='#ffffff' font-size='22' font-weight='bold' font-family='sans-serif'>DP</text>
    <text x='170' y='380' fill='#ffffff' font-size='28' font-weight='bold' font-family='sans-serif'>DP</text>
    <!-- Eixo de Medição -->
    <line x1='250' y1='20' x2='250' y2='290' stroke='#cccccc' stroke-dasharray='5,5' stroke-width='2'/>
    <line x1='250' y1='290' x2='250' y2='440' stroke='#ffff00' stroke-dasharray='5,5' stroke-width='3'/>
    <text x='265' y='410' fill='#ffff00' font-size='16' font-weight='bold' font-family='sans-serif'>65mm</text>

    <!-- Marcador da Sonda (Probe) -->
    <circle cx='290' cy='30' r='12' fill='#3b5998'/>
    <text x='284' y='35' fill='#ffffff' font-size='14' font-weight='bold' font-family='sans-serif'>P</text>
  </svg>
</div><br><b>Questão:</b> A imagem demonstra um enorme derrame pericárdico circunferencial (marcado como DP, medindo 65mm) com compressão das câmaras cardíacas direitas. Qual é o diagnóstico fisiopatológico e a conduta médica imediata obrigatória para este cenário?",
      options: [
        { text: "A) Pericardite aguda simples; mantida apenas com repouso domiciliar e analgésicos comuns.", correct: false },
        { text: "B) Tamponamento cardíaco obstrutivo grave; exige pericardiocentese de alívio urgente para restaurar o enchimento diastólico.", correct: true },
        { text: "C) Infarto do miocárdio com derrame pleural bilateral sem repercussão hemodinâmica.", correct: false },
        { text: "D) Cardiomiopatia hipertrófica obstrutiva congênita com indicação de transplante imediato.", correct: false }
      ],
      errorMsg: "<h4>Erro Clínico Crítico!</h4><p>A presença de derrame volumoso com colapso/compressão cavitária e hipotensão caracteriza tamponamento cardíaco, uma emergência médica que exige descompressão imediata.</p>",
      errorRef: "<b>Estudo Dirigido:</b> Revise o <i>Tratado de Cardiologia SOCESP</i> e a <i>Diretriz da SBC</i> sobre os sinais de restrição diastólica e indicação de pericardiocentese."
    },

    // ETAPA 3: Manejo Terapêutico e Farmacodinâmica (2 Questões)
    {
      title: "Etapa 3 (Questão 5/6): Terapêutica de Primeira Linha",
      scenario: "<b>Retorno ao Caso Inicial (Ambulatorial):</b> O paciente anterior apresenta pericardite aguda idiopática não complicada, sem critérios de alto risco para internação hospitalar. Você opta pelo tratamento ambulatorial supervisionado.<br><br>Qual é a combinação farmacológica recomendada pelas diretrizes atuais como primeira linha de tratamento para supressão da inflamação e prevenção de recorrências?",
      options: [
        { text: "A) Corticosteroides em altas doses diárias associados a betabloqueadores cardiosseletivos.", correct: false },
        { text: "B) AINEs (ex: Ibuprofeno ou AAS) em doses plenas associados à Colchicina.", correct: true },
        { text: "C) Antibioticoterapia empírica com Macrolídeos de amplo espectro por 21 dias.", correct: false },
        { text: "D) Opióides fortes isolados para controle rigoroso da dor torácica aguda.", correct: false }
      ],
      errorMsg: "<h4>Erro de Prescrição!</h4><p>O uso isolado de corticoides em altas doses aumenta as taxas de recorrência. A primeira linha padrão-ouro consiste em AINEs associados à colchicina.</p>",
      errorRef: "<b>Estudo Dirigido:</b> Revise a <i>Diretriz Brasileira de Miocardites e Pericardites (SBC)</i> e as <i>ESC Guidelines</i>."
    },
    {
      title: "Etapa 3 (Questão 6/6): Farmacodinâmica e Mecanismo de Ação",
      scenario: "<b>Farmacologia Aplicada:</b> Na prescrição selecionada na etapa anterior, um dos fármacos fundamentais para evitar recidivas de pericardite atua diretamente na inibição da polimerização dos microtúbulos e na supressão da migração e ativação dos neutrófilos.<br><br>A qual fármaco esta descrição farmacodinâmica se refere e qual é a principal classe dos coadjuvantes na inibição da dor/inflamação?",
      options: [
        { text: "A) Colchicina (inibição de microtúbulos); coadjuvantes: Anti-inflamatórios Não Esteroides (AINEs - inibidores da COX).", correct: true },
        { text: "B) Digoxina (inibição da bomba Na+/K+ ATPase); coadjuvantes: Diuréticos de alça.", correct: false },
        { text: "C) Espironolactona (antagonista da aldosterona); coadjuvantes: IECA.", correct: false },
        { text: "D) Amiodarona (bloqueio de canais de potássio); coadjuvantes: Antagonistas dos canais de cálcio.", correct: false }
      ],
      errorMsg: "<h4>Erro Farmacológico!</h4><p>A colchicina possui mecanismo exclusivo de ligação à tubulina, inibindo microtúbulos, enquanto os AINEs inibem as ciclooxigenases (COX).</p>",
      errorRef: "<b>Estudo Dirigido:</b> Consulte <i>Rang & Dale Farmacologia</i> ou <i>Goodman & Gilman</i> para os mecanismos de ação da colchicina e AINEs."
    }
  ];

  let currentStage = 0;
  let timeLeft = 900; // 15 minutos (900 segundos)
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
    
    if (timeLeft <= 120 && timeLeft > 0) {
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
        <h2>Tempo Esgotado! 🚑</h2>
        <p>O plantão encerrou e o caso clínico não foi concluído dentro do prazo estipulado de 15 minutos.</p>
        <button class="btn-retry" onclick="location.reload()">Reiniciar Simulação</button>
      </div>
    `;
  }

  function renderStage() {
    if (currentStage >= stages.length) {
      clearInterval(timerInterval);
      headerBar.style.display = 'none';
      appDiv.innerHTML = `
        <div class="success">
          <h2>🎉 Simulação Concluída com Sucesso!</h2>
          <p>Você completou todas as etapas de clínica, patologia, ECG, ecocardiograma de tamponamento e farmacologia.</p>
          <hr style="border: 1px solid #d4edda; margin: 20px 0;">
        </div>
        <div id="final-summary" style="display: block;">
            <h3>Relatório de Conduta Clínica / Fórum de Discussão</h3>
            <p>Elabore um resumo estruturado da sua conduta para postar no fórum da disciplina. Siga a estrutura: <b>1. Hipótese e Patologia; 2. Análise de Exames (ECG e Ecocardiograma com Derrame/Tamponamento); 3. Manejo Farmacológico.</b></p>
            <textarea id="summary-text" placeholder="Exemplo: Paciente diagnosticado com pericardite aguda e complicações como derrame pericárdico volumoso (tamponamento cardíaco), manejados com exames complementares e terapia combinada de AINE e colchicina..."></textarea>
            <button id="copy-btn" onclick="copySummary()">Copiar Resumo para o Fórum</button>
        </div>
      `;
      return;
    }

    const stage = stages[currentStage];
    titleDiv.textContent = stage.title;
    
    let html = `<div class="scenario">${stage.scenario}</div><div class="options">`;
    
    stage.options.forEach((opt, index) => {
      html += `<button class="option-btn" onclick="checkAnswer(${index})">${opt.text}</button>`;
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
      errorDiv.innerHTML = `${stage.errorMsg}<div class="error-ref">${stage.errorRef}</div>`;
      
      timeLeft = Math.max(0, timeLeft - 60); // Penalidade de 1 minuto por erro
      updateTimerDisplay();
      
      document.body.style.backgroundColor = '#f8d7da';
      setTimeout(() => { document.body.style.backgroundColor = '#f0f4f8'; }, 400);
      
      if (timeLeft === 0) gameOver();
    }
  }

  window.copySummary = function() {
    const textArea = document.getElementById('summary-text');
    textArea.select();
    document.execCommand('copy');
    const btn = document.getElementById('copy-btn');
    btn.textContent = "Copiado!";
    btn.style.backgroundColor = "#17a2b8";
    setTimeout(() => {
        btn.textContent = "Copiar Resumo para o Fórum";
        btn.style.backgroundColor = "#28a745";
    }, 3000);
  }

  startTimer();
  renderStage();
</script>
</body>
</html>
