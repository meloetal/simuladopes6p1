<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulação Clínica: Operação Tamponamento</title>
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
  }
  .container {
    background: #fff;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    max-width: 600px;
    width: 90%;
  }
  h2 {
    color: #0056b3;
    border-bottom: 2px solid #0056b3;
    padding-bottom: 10px;
  }
  .scenario {
    font-size: 1.1em;
    line-height: 1.6;
    margin-bottom: 20px;
  }
  .options {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  button {
    background-color: #e9ecef;
    border: 1px solid #ced4da;
    padding: 15px;
    border-radius: 5px;
    cursor: pointer;
    text-align: left;
    font-size: 1em;
    transition: background 0.2s;
  }
  button:hover {
    background-color: #dbe2e8;
  }
  .error {
    color: #721c24;
    background-color: #f8d7da;
    padding: 10px;
    border-radius: 5px;
    margin-top: 15px;
    display: none;
  }
  .success {
    text-align: center;
    color: #155724;
  }
</style>
</head>
<body>

<div class="container" id="app">
  <!-- O conteúdo será injetado via JavaScript -->
</div>

<script>
  const stages = [
    {
      title: "Fase 1: O Enigma Fisiopatológico",
      scenario: "Paciente de 45 anos chega à emergência. O quadro é diagnosticado pela presença de atrito e/ou derrame pericárdico, abafamento de bulhas, dor ou desconforto precordial[cite: 1]. A pressão arterial está caindo e há turgência jugular. Qual é a suspeita primária e o exame de imagem essencial para avaliar a restrição diastólica?",
      options: [
        { text: "A) Infarto Agudo do Miocárdio / Radiografia de Tórax", correct: false },
        { text: "B) Pericardite aguda evoluindo para tamponamento cardíaco / Ecocardiograma", correct: true },
        { text: "C) Embolia Pulmonar / Eletrocardiograma contínuo", correct: false }
      ],
      errorMsg: "Conduta incorreta. Lembre-se que o abafamento de bulhas e o atrito indicam líquido no saco pericárdico, exigindo avaliação mecânica direta das câmaras."
    },
    {
      title: "Fase 2: O Código do Traçado",
      scenario: "O ecocardiograma confirmou o derrame pericárdico moderado. Ao analisar o Eletrocardiograma (ECG) para diferenciar de isquemia primária, qual alteração clássica justifica o diagnóstico de pericardite?",
      options: [
        { text: "A) Infradesnivelamento do segmento ST isolado em V5 e V6.", correct: false },
        { text: "B) Supradesnivelamento difuso e côncavo do segmento ST associado ao infradesnivelamento do intervalo PR.", correct: true },
        { text: "C) Bloqueio de ramo esquerdo novo e inversão de onda T.", correct: false }
      ],
      errorMsg: "Incorreto. A pericardite afeta o epicárdio de forma difusa, gerando um vetor elétrico diferente da isquemia coronariana focal. O segmento PR também é fundamental nesta análise."
    },
    {
      title: "Fase 3: A Prescrição Salvadora",
      scenario: "O paciente foi estabilizado, não tem indicação imediata de pericardiocentese, e você precisa iniciar o tratamento farmacológico para controle inflamatório e prevenção de recorrência. Qual é a base terapêutica correta?",
      options: [
        { text: "A) AINEs em altas doses associados à Colchicina (inibição da polimerização dos microtúbulos).", correct: true },
        { text: "B) Betabloqueadores e nitratos sublinguais.", correct: false },
        { text: "C) Antibioticoterapia de amplo espectro imediata para todos os derrames.", correct: false }
      ],
      errorMsg: "Erro de prescrição. O tratamento de primeira linha exige supressão do processo inflamatório intenso, não redução de frequência cardíaca."
    }
  ];

  let currentStage = 0;
  const appDiv = document.getElementById('app');

  function renderStage() {
    if (currentStage >= stages.length) {
      appDiv.innerHTML = `
        <div class="success">
          <h2>Missão Cumprida!</h2>
          <p>O paciente foi estabilizado com sucesso. Você dominou a fisiopatologia, o ECG e a farmacologia pericárdica.</p>
          <p><strong>Faça um print desta tela e envie no grupo da disciplina.</strong></p>
        </div>
      `;
      return;
    }

    const stage = stages[currentStage];
    let html = `<h2>${stage.title}</h2><p class="scenario">${stage.scenario}</p><div class="options">`;
    
    stage.options.forEach((opt, index) => {
      html += `<button onclick="checkAnswer(${index})">${opt.text}</button>`;
    });

    html += `</div><div class="error" id="errorMsg">${stage.errorMsg}</div>`;
    appDiv.innerHTML = html;
  }

  window.checkAnswer = function(index) {
    const stage = stages[currentStage];
    if (stage.options[index].correct) {
      currentStage++;
      renderStage();
    } else {
      document.getElementById('errorMsg').style.display = 'block';
    }
  }

  renderStage();
</script>
</body>
</html>
