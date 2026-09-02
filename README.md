<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulador Clínico: Doenças do Pericárdio</title>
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
  .ecg-box, .eco-box {
    background: #000;
    padding: 12px;
    border-radius: 6px;
    margin: 15px 0;
    text-align: center;
  }
  .ecg-box svg, .eco-box svg {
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
  textarea {
    width: 100%;
    height: 140px;
    padding: 10px;
    margin-top: 10px;
    border: 1px solid #ced4da;
    border-radius: 4px;
    resize: vertical;
  }
</style>
</head>
<body>
<div class="container">
  <div class="header-bar" id="header-bar">
    <h2 id="stage-title">Simulação Clínica - Cardiologia</h2>
    <div id="timer-container">⏱️ <span id="timer">30:00</span></div>
  </div>
  <div id="app"></div>
</div>

<script>
  const stages = [
    // 1. EPIDEMIOLOGIA (1)
    {
      title: "Questão 1/17: Epidemiologia da Pericardite",
      scenario: "Ao analisar os dados da emergência cardiológica, você nota um padrão nas admissões por dor torácica não isquêmica. Cerca de 5% das idas ao pronto-socorro por dor torácica recebem o diagnóstico de pericardite aguda. Qual é o perfil epidemiológico primário e o histórico antecedente clássico mais comumente associado ao desenvolvimento da pericardite aguda idiopática em países desenvolvidos?",
      options: [
        { text: "A) Mulheres idosas, com histórico de infecção bacteriana do trato urinário prévia e febre reumática na infância.", correct: false },
        { text: "B) Homens jovens a de meia-idade (20 a 50 anos), apresentando frequentemente pródromos virais (infecção do trato respiratório superior ou gastrointestinal) 1 a 2 semanas antes do quadro.", correct: true },
        { text: "C) Pacientes pediátricos, associada exclusivamente à Doença de Kawasaki e infecções parasitárias endêmicas.", correct: false },
        { text: "D) Homens e mulheres idosos em proporções iguais, majoritariamente secundária ao hipotireoidismo grave e uremia.", correct: false }
      ],
      errorMsg: "Erro Epidemiológico! O pico de incidência da pericardite aguda viral/idiopática ocorre predominantemente em homens jovens a adultos de meia-idade, muitas vezes após quadro viral transitório.",
      errorRef: "Referência: Tratado de Cardiologia Braunwald."
    },
    // 2. ETIOLOGIA (1)
    {
      title: "Questão 2/17: Etiologia das Doenças do Pericárdio",
      scenario: "Um paciente de 40 anos chega ao pronto-socorro com diagnóstico confirmado de pericardite aguda. Durante a discussão do caso, a equipe médica debate as causas estruturais e infecciosas. Considerando a prevalência etiológica, qual assertiva descreve corretamente o panorama causal da pericardite?",
      options: [
        { text: "A) A pericardite aguda em países desenvolvidos é quase sempre (90%) de origem tuberculosa, exigindo pesquisa imediata de BAAR no líquido pericárdico.", correct: false },
        { text: "B) A maioria dos casos de pericardite aguda presumivelmente idiopática é, na verdade, de origem viral (destacando-se Coxsackievirus, Echovirus e Adenovirus), enquanto a tuberculose continua sendo uma causa primária em países em desenvolvimento.", correct: true },
        { text: "C) A principal etiologia mundial é a uremia secundária à doença renal crônica terminal, justificando a diálise imediata em todos os novos casos sintomáticos.", correct: false },
        { text: "D) Neoplasias primárias do pericárdio (como mesotelioma) representam a causa mais comum de pericardite aguda inflamatória não efusiva.", correct: false }
      ],
      errorMsg: "Erro Etiológico! A ampla maioria das pericardites agudas em países desenvolvidos é classificada como viral ou idiopática. A tuberculose é uma causa importante, mas atrelada a países em desenvolvimento ou imunossuprimidos.",
      errorRef: "Referência: Diretrizes da ESC para o Diagnóstico e Tratamento das Doenças do Pericárdio."
    },
    // 3. FISIOPATOLOGIA (2 PERGUNTAS)
    {
      title: "Questão 3/17: Fisiopatologia da Pericardite",
      scenario: "O paciente da questão anterior evolui com o clássico atrito pericárdico audível à ausculta, variando com a respiração. Do ponto de vista fisiopatológico e anatomopatológico, qual é o mecanismo que gera a dor torácica pleurítica e o atrito pericárdico característico?",
      options: [
        { text: "A) A isquemia miocárdica subendocárdica gerada pela compressão coronariana externa provoca dor, e o atrito surge do espessamento valvar tricúspide.", correct: false },
        { text: "B) A resposta inflamatória induz um exsudato rico em fibrina e leucócitos; a deposição fibrinosa torna as lâminas visceral e parietal ásperas, gerando fricção (atrito) e estimulando fibras nervosas sensoriais (sobretudo no pericárdio parietal diafragmático).", correct: true },
        { text: "C) A dor é causada por distensão aguda e passiva do saco pericárdico por um transudato seroso, que afasta as lâminas visceral e parietal, abolindo a fricção e gerando o atrito por turbulência sanguínea intracavitária.", correct: false },
        { text: "D) O atrito ocorre devido à calcificação difusa e irreversível do pericárdio (pericardite constritiva), que paralisa a diástole ventricular instantaneamente.", correct: false }
      ],
      errorMsg: "Erro Fisiopatológico! A pericardite aguda gera um padrão inflamatório fibrinoso. É essa superfície áspera e recoberta de fibrina roçando entre si que causa o atrito e estimula os nervos aferentes da dor.",
      errorRef: "Referência: Robbins e Cotran - Bases Patológicas das Doenças."
    },
    {
      title: "Questão 4/17: Fisiopatologia do Tamponamento Cardíaco",
      scenario: "Na evolução, o paciente desenvolve um derrame pericárdico circunferencial agudo. A fisiopatologia do tamponamento cardíaco obstrutivo baseia-se em alterações hemodinâmicas críticas devido à restrição do espaço pericárdico. Qual é o fenômeno fisiopatológico central e sua consequência hemodinâmica direta no tamponamento?",
      options: [
        { text: "A) Aumento isolado da pressão no átrio esquerdo, causando edema agudo de pulmão sem impacto no enchimento das câmaras direitas.", correct: false },
        { text: "B) Restrição diastólica que leva à equalização das pressões intracavitárias diastólicas e acentuação da interdependência ventricular, onde a inspiração aumenta o retorno venoso direito deslocando o septo e reduzindo o enchimento e o débito do ventrículo esquerdo.", correct: true },
        { text: "C) Vasodilatação sistêmica severa secundária a toxinas bacterianas pericárdicas, resultando em choque distributivo crônico.", correct: false },
        { text: "D) Hipertrofia miocárdica concêntrica acelerada, que esmaga as cavidades ventriculares e anula a fração de ejeção sistólica.", correct: false }
      ],
      errorMsg: "Erro Hemodinâmico! O tamponamento restringe a expansão das câmaras. As pressões diastólicas se equalizam, e o limite de espaço exacerba a competição entre os ventrículos (interdependência ventricular), base fisiopatológica do pulso paradoxal.",
      errorRef: "Referência: Tratado de Fisiologia Médica - Guyton & Hall."
    },
    // 4. MANIFESTAÇÕES CLÍNICAS (2 PERGUNTAS)
    {
      title: "Questão 5/17: Manifestações Clínicas da Pericardite",
      scenario: "Durante a anamnese detalhada, você solicita que o paciente descreva a dor. Além de retroesternal e pleurítica, a dor da pericardite possui características posturais e irradiações anatômicas específicas. Assinale a alternativa que descreve com alta especificidade a apresentação clínica da dor na pericardite aguda idiopática:",
      options: [
        { text: "A) Dor em queimação, irradiação exclusiva para o ângulo da mandíbula, que melhora com uso de nitratos sublinguais e não se altera com a respiração.", correct: false },
        { text: "B) Dor torácica súbita e excruciante, descrita como rasgando o tórax, com irradiação para a região interescapular, acompanhada de assimetria de pulsos radiais.", correct: false },
        { text: "C) Dor aguda, retroesternal, que piora em decúbito dorsal e ao inspirar fundo, sendo caracteristicamente aliviada ao sentar e inclinar o tronco para frente, frequentemente irradiando para a borda do trapézio (sinal de irritação do nervo frênico).", correct: true },
        { text: "D) Sensação de peso no peito desencadeada exclusivamente por esforço físico, melhorando imediatamente em repouso absoluto.", correct: false }
      ],
      errorMsg: "Erro Semiológico! A dor pericárdica inflamatória é clássica pelo alívio com a inclinação do tronco para frente (que afasta o coração da pleura/pericárdio posterior) e irradiação para o trapézio (nervo frênico).",
      errorRef: "Referência: Goldman-Cecil Medicina."
    },
    {
      title: "Questão 6/17: Manifestações Clínicas do Tamponamento",
      scenario: "Na sala de emergência, um outro paciente chega torporoso, apresentando hipotensão grave (PA 70/40 mmHg), estase jugular patológica e bulhas cardíacas inaudíveis (Tríade de Beck). Ao aferir a pressão arterial com o esfigmomanômetro durante os ciclos respiratórios, você nota uma queda de 18 mmHg na pressão sistólica durante a inspiração. Como se denomina este sinal clínico e qual a sua correlação?",
      options: [
        { text: "A) Sinal de Kussmaul; indica disfunção sistólica isolada do ventrículo esquerdo por infarto prévio.", correct: false },
        { text: "B) Pulso alternante; reflete a exaustão do miocárdio em quadros de insuficiência cardíaca crônica.", correct: false },
        { text: "C) Pulso paradoxal; representa uma queda exagerada (>10 mmHg) da PA sistólica inspiratória, clinicamente indicativo de tamponamento cardíaco devido à interdependência ventricular aguda.", correct: true },
        { text: "D) Pulso bisferiens; indica a presença de pericardite constritiva crônica associada a estenose aórtica severa.", correct: false }
      ],
      errorMsg: "Erro de Exame Físico! A queda >10 mmHg na PAS durante a inspiração é o pulso paradoxal, achado clínico altamente sensível no tamponamento cardíaco devido ao deslocamento do septo interventricular.",
      errorRef: "Referência: Exame Clínico - Porto & Porto."
    },
    // 5. ACHADOS CLÍNICOS E EXAMES (4 PERGUNTAS)
    {
      title: "Questão 7/17: Exames Laboratoriais",
      scenario: "De volta ao paciente com pericardite aguda inicial, você avalia os exames laboratoriais. Para confirmar a inflamação pericárdica sistêmica, monitorar a resposta ao tratamento e avaliar se há miocardite associada (miopericardite), qual painel de biomarcadores séricos fornece as informações mais úteis na fase aguda?",
      options: [
        { text: "A) D-dímero para confirmar o diagnóstico e BNP para afastar a pericardite.", correct: false },
        { text: "B) Proteína C Reativa (PCR) ou VHS para quantificar a inflamação pericárdica e guiar o tempo de tratamento, associados à Troponina (I ou T) para avaliar lesão concomitante do miocárdio subjacente.", correct: true },
        { text: "C) TSH e T4 livre obrigatórios como principal marcador inflamatório da pericardite viral idiopática.", correct: false },
        { text: "D) Hemoculturas em três amostras, pois o leucograma isolado confirma o diagnóstico etiológico de pericardite tuberculosa.", correct: false }
      ],
      errorMsg: "Erro de Propedeutica Laboratorial! A PCR é essencial no diagnóstico e no acompanhamento terapêutico. A Troponina positiva indica o acometimento da camada muscular (miopericardite).",
      errorRef: "Referência: Diretrizes da SBC/ESC sobre Doenças do Pericárdio."
    },
    {
      title: "Questão 8/17: Achados de Imagem (Raio-X)",
      scenario: "O paciente com pericardite aguda sem derrame significativo (menor que 50 mL) é submetido a uma radiografia de tórax PA e Perfil. O que se espera encontrar tipicamente neste exame radiológico para este estágio precoce da doença sem complicações?",
      options: [
        { text: "A) Silhueta cardíaca normal, com pulmões sem congestão venocapilar, uma vez que derrames pequenos (<200ml) ou pericardite seca não causam aumento do índice cardiotorácico.", correct: true },
        { text: "B) Imagem de 'coração em moringa' (coração em garrafa), patognomônica de qualquer inflamação aguda do pericárdio independente do volume.", correct: false },
        { text: "C) Cardiomegalia severa às custas do ventrículo esquerdo com linhas B de Kerley proeminentes nos ápices.", correct: false },
        { text: "D) Calcificações extensas no contorno cardíaco anterior, visíveis apenas no incidência em PA.", correct: false }
      ],
      errorMsg: "Erro de Interpretação Radiográfica! A radiografia de tórax é geralmente normal na pericardite aguda simples. O coração 'em garrafa' exige, tipicamente, mais de 200-250 ml de líquido retido para alargar a silhueta.",
      errorRef: "Referência: Radiologia Torácica Essencial."
    },
    {
      title: "Questão 9/17: Imagem em Tamponamento (Ecocardiograma)",
      scenario: "Você solicita um Ecocardiograma transtorácico de emergência para o paciente com hipotensão e pulso paradoxal. A imagem em eixo paraesternal revela achados ecocardiográficos determinantes de tamponamento obstrutivo. \n\n<div class='eco-box'><svg viewBox='0 0 500 500' xmlns='http://www.w3.org/2000/svg'><rect width='500' height='500' fill='#000000'/><path d='M250,20 L480,450 A450,450 0 0,1 20,450 Z' fill='#080808' stroke='#222' stroke-width='2'/><path d='M140,220 C140,120 360,120 360,220 C360,320 140,320 140,220 Z' fill='#4a4a4a' filter='blur(1px)'/><circle cx='250' cy='220' r='55' fill='none' stroke='#888' stroke-width='25' opacity='0.6'/><circle cx='250' cy='220' r='25' fill='#000'/><text x='235' y='225' fill='#ffffff' font-size='16' font-weight='bold' font-family='sans-serif'>VE</text><path d='M150,180 Q190,140 220,165 Q180,185 165,220 Q140,195 150,180 Z' fill='#000'/><text x='160' y='170' fill='#ffffff' font-size='16' font-weight='bold' font-family='sans-serif'>VD</text><text x='100' y='240' fill='#ffffff' font-size='22' font-weight='bold' font-family='sans-serif'>DP</text><text x='170' y='380' fill='#ffffff' font-size='28' font-weight='bold' font-family='sans-serif'>DP</text><line x1='250' y1='20' x2='250' y2='290' stroke='#cccccc' stroke-dasharray='5,5' stroke-width='2'/><line x1='250' y1='290' x2='250' y2='440' stroke='#ffff00' stroke-dasharray='5,5' stroke-width='3'/><text x='265' y='410' fill='#ffff00' font-size='16' font-weight='bold' font-family='sans-serif'>65mm</text></svg></div>\n\nQuais são os principais achados ecocardiográficos que CONFIRMAM o componente restritivo (tamponamento) além do simples acúmulo de líquido?",
      options: [
        { text: "A) Derrame pericárdico circunferencial volumoso acompanhado de colapso diastólico do ventrículo direito (e/ou átrio direito) e veia cava inferior pletórica (sem variação respiratória).", correct: true },
        { text: "B) Espessamento severo e calcificação do pericárdio sem acúmulo de líquido, com regurgitação aórtica maciça.", correct: false },
        { text: "C) Aumento isolado do diâmetro do ventrículo esquerdo com adelgaçamento de sua parede e formação de aneurisma apical.", correct: false },
        { text: "D) Ausência total de espaço anecoico entre as camadas pericárdicas, demonstrando inflamação puramente fibrinosa.", correct: false }
      ],
      errorMsg: "Erro Ecocardiográfico! O sinal ecográfico vital do tamponamento hemodinâmico é o colapso diastólico das câmaras direitas (que têm paredes mais finas e menor pressão), demonstrando que a pressão pericárdica superou a intracavitária.",
      errorRef: "Referência: Tratado de Ecocardiografia - SOCESP."
    },
    {
      title: "Questão 10/17: Achados Laboratoriais e Citologia do Derrame",
      scenario: "Realizada a pericardiocentese de alívio no paciente com tamponamento, o líquido pericárdico é encaminhado para análise. Em um cenário onde a etiologia suspeita seja tuberculosa e não idiopática, qual perfil bioquímico/citológico e qual marcador são classicamente encontrados nesse exsudato?",
      options: [
        { text: "A) Transudato claro, hipocelular, com níveis normais de ADA (Adenosina Deaminase).", correct: false },
        { text: "B) Exsudato hemorrágico com predomínio absoluto de polimorfonucleares (neutrófilos) e glicose elevada.", correct: false },
        { text: "C) Exsudato linfocítico com elevação significativa dos níveis de Adenosina Deaminase (ADA) e elevação de proteínas totais.", correct: true },
        { text: "D) Líquido quiloso com alta concentração de triglicerídeos e ADA indetectável.", correct: false }
      ],
      errorMsg: "Erro de Análise de Fluido! A pericardite tuberculosa cursa classicamente com derrame do tipo exsudativo, predomínio linfomonocitário e níveis marcadamente elevados de ADA (> 40 U/L).",
      errorRef: "Referência: Diretriz de Miocardites e Pericardites da SBC."
    },
    // 6. ELETROCARDIOGRAFIA (3 PERGUNTAS)
    {
      title: "Questão 11/17: Eletrocardiograma - Fase Aguda (Estágio 1)",
      scenario: "O paciente com dor torácica aguda (sem tamponamento) realiza um ECG de 12 derivações à admissão, horas após o início da dor. \n\n<div class='ecg-box'><svg viewBox='0 0 600 150' xmlns='http://www.w3.org/2000/svg'><defs><pattern id='grid' width='10' height='10' patternUnits='userSpaceOnUse'><path d='M 10 0 L 0 0 0 10' fill='none' stroke='#1a331a' stroke-width='0.5'/></pattern><pattern id='bigGrid' width='50' height='50' patternUnits='userSpaceOnUse'><rect width='50' height='50' fill='url(#grid)'/><path d='M 50 0 L 0 0 0 50' fill='none' stroke='#2e592e' stroke-width='1'/></pattern></defs><rect width='600' height='150' fill='url(#bigGrid)'/><polyline fill='none' stroke='#00ff00' stroke-width='2' points='0,75 40,75 50,68 60,75 70,110 85,25 95,35 110,75 140,75 180,75 190,68 200,75 210,110 225,25 235,35 250,75 280,75 320,75 330,68 340,75 350,110 365,25 375,35 390,75 420,75 460,75 470,68 480,75 490,110 505,25 515,35 530,75 560,75 600,75'/></svg></div>\n\nQual padrão eletrocardiográfico acima é considerado a marca registrada (Estágio 1) da pericardite aguda transmural?",
      options: [
        { text: "A) Infradesnivelamento de ST côncavo em derivações inferiores, acompanhado de inversão profunda de onda T logo na primeira hora.", correct: false },
        { text: "B) Supradesnivelamento difuso do segmento ST de concavidade superior (em forma de 'sela' ou 'sorriso') na maioria das derivações, associado ao infradesnivelamento do segmento PR (mais bem visto em DII e V5/V6) e supra de PR em aVR.", correct: true },
        { text: "C) Ondas Q patológicas generalizadas indicando necrose miocárdica inflamatória difusa, sem supradesnivelamento de ST.", correct: false },
        { text: "D) Bloqueio de ramo esquerdo novo com supradesnivelamento convexo apenas em parede anterior (V1-V4).", correct: false }
      ],
      errorMsg: "Erro Eletrocardiográfico! A inflamação do epicárdio gera uma corrente de lesão difusa: supra de ST côncavo e infra de PR (devido à lesão atrial). aVR costuma mostrar padrão oposto (infra de ST e supra de PR).",
      errorRef: "Referência: Tratado de Eletrocardiografia - Chou."
    },
    {
      title: "Questão 12/17: Eletrocardiograma - Evolução Temporal",
      scenario: "Ao longo de dias a semanas, o eletrocardiograma da pericardite aguda passa por estágios sequenciais previsíveis (Estágios I a IV). Como você explicaria a alteração patognomônica da onda T durante a transição do Estágio I para os Estágios II e III?",
      options: [
        { text: "A) A onda T sofre inversão profunda e simétrica nas primeiras 2 horas de dor (Estágio I), retornando ao normal no Estágio II.", correct: false },
        { text: "B) A onda T permanece positiva no Estágio I (junto com o supra de ST), torna-se achatada/isoelétrica no Estágio II (quando o ST retorna à linha de base), e subsequentemente sofre inversão difusa no Estágio III.", correct: true },
        { text: "C) A onda T torna-se apiculada (hiperaguda) no Estágio III, refletindo o acúmulo celular massivo no espaço pericárdico crônico.", correct: false },
        { text: "D) Na pericardite, a onda T não sofre qualquer alteração, servindo como critério de exclusão para miocardite associada.", correct: false }
      ],
      errorMsg: "Erro na Evolução ECG! Diferente do IAM (onde a inversão de T pode ocorrer com o ST ainda elevado), na pericardite a inversão de T (Estágio III) só ocorre APÓS o segmento ST ter retornado à linha de base (pseudonormalização - Estágio II).",
      errorRef: "Referência: Eletrocardiografia de Macfarlane."
    },
    {
      title: "Questão 13/17: Eletrocardiograma - Diagnóstico Diferencial",
      scenario: "É crucial diferenciar o ECG da Pericardite Aguda do ECG do Infarto Agudo do Miocárdio com Supradesnivelamento de ST (IAMCSST). Qual característica eletrocardiográfica atua como um forte diferenciador indicando fortemente Pericardite em detrimento do IAM?",
      options: [
        { text: "A) A presença do Sinal de Spodick (infradesnivelamento do segmento TP, inclinação descendente), ausência de imagem 'em espelho' (infradesnivelamento recíproco de ST), exceto em aVR e V1, e ausência de ondas Q patológicas.", correct: true },
        { text: "B) Supradesnivelamento de ST convexo (em formato de 'dorso de golfinho') e presença imediata de ondas Q em V1 a V3.", correct: false },
        { text: "C) Supradesnivelamento de ST restrito a apenas um território vascular (ex: DII, DIII e aVF) com infra recíproco exuberante em I e aVL.", correct: false },
        { text: "D) Alterações dinâmicas e rápidas da onda T que inverte de polaridade enquanto o segmento ST ainda encontra-se supradesnivelado nas derivações inferiores.", correct: false }
      ],
      errorMsg: "Erro no Diagnóstico Diferencial! A ausência de imagem em espelho (alterações recíprocas focais) e a presença do sinal de Spodick (segmento TP descendente) são marcadores robustos a favor da pericardite contra o IAM.",
      errorRef: "Referência: Manual de ECG - Marriott."
    },
    // 7. FARMACOLOGIA (4 PERGUNTAS)
    {
      title: "Questão 14/17: Farmacologia - AINEs",
      scenario: "Decidido o diagnóstico de Pericardite Aguda Idiopática, você inicia a terapia farmacológica sistêmica de primeira linha. Os Anti-inflamatórios Não Esteroides (AINEs) como Ácido Acetilsalicílico (AAS) ou Ibuprofeno são prescritos em altas doses. Qual o mecanismo de ação primário dessa classe farmacológica que justifica sua ação no alívio da dor e resolução da exsudação pericárdica?",
      options: [
        { text: "A) Inibição irreversível dos receptores de interleucina-1 (IL-1) no pericárdio, bloqueando diretamente os macrófagos e as células endoteliais.", correct: false },
        { text: "B) Ativação da transcrição de genes supressores de tumor no cardiomiócito, estabilizando as membranas e reduzindo o edema local.", correct: false },
        { text: "C) Inibição sistêmica da bomba de sódio-potássio ATPase nas fibras nociceptivas aferentes do nervo frênico.", correct: false },
        { text: "D) Inibição das enzimas Ciclooxigenases (COX-1 e COX-2), bloqueando a síntese local de prostaglandinas pro-inflamatórias, o que reduz o edema fibrinoso, o eritema e a ativação dos nociceptores pleuropericárdicos.", correct: true }
      ],
      errorMsg: "Erro Farmacológico! O mecanismo base dos AINEs é o bloqueio das ciclooxigenases (COX), interrompendo a via do ácido araquidônico e, consequentemente, a produção de prostaglandinas inflamatórias responsáveis pela dor e aumento da permeabilidade capilar.",
      errorRef: "Referência: Goodman & Gilman - As Bases Farmacológicas da Terapêutica."
    },
    {
      title: "Questão 15/17: Farmacologia - Colchicina",
      scenario: "Junto ao AINE, as diretrizes orientam o uso precoce de um segundo fármaco adyuvante sistêmico por 3 meses, visando aumentar a taxa de remissão precoce e, crucialmente, prevenir recorrências (pericardite recorrente). Trata-se da Colchicina. Qual é a via mecanicista da Colchicina na inflamação do pericárdio?",
      options: [
        { text: "A) Liga-se fortemente à tubulina, inibindo a polimerização dos microtúbulos intracelulares; isso compromete profundamente a locomoção, quimiotaxia, diapedese e desgranulação dos neutrófilos e outras células inflamatórias.", correct: true },
        { text: "B) Atua como um potente antagonista competitivo dos receptores de angiotensina II, promovendo vasodilatação esplâncnica que drena o líquido pericárdico.", correct: false },
        { text: "C) Inibe a enzima xantina oxidase, reduzindo a deposição de cristais de ácido úrico no saco pericárdico, os verdadeiros causadores das recidivas virais.", correct: false },
        { text: "D) Estimula a secreção endógena e massiva de cortisol pela glândula adrenal, resolvendo o processo inflamatório em nível genômico sem imunossupressão prolongada.", correct: false }
      ],
      errorMsg: "Erro no Mecanismo da Colchicina! A colchicina é um antimitótico clássico que bloqueia a polimerização dos microtúbulos. Sem microtúbulos, os neutrófilos não conseguem se mover (quimiotaxia) nem secretar citocinas de maneira eficaz, abortando a resposta aguda recorrente.",
      errorRef: "Referência: Rang & Dale Farmacologia."
    },
    {
      title: "Questão 16/17: Farmacologia - Corticosteroides",
      scenario: "O paciente questiona por que não foi prescrito um corticoide potente (como a prednisona), já que possui efeito inflamatório tão forte. As diretrizes relegam os corticosteroides para segunda linha ou casos refratários. Sob o ponto de vista da farmacodinâmica e da história natural da pericardite, por que o uso inicial de glicocorticoides é desencorajado nas formas virais/idiopáticas simples?",
      options: [
        { text: "A) Porque inibem os receptores de aldosterona e induzem falência renal oligúrica aguda fatal se coadministrados com altas doses de AAS.", correct: false },
        { text: "B) Porque, embora promovam potente supressão genética das citocinas pró-inflamatórias e alívio rápido, o uso precoce de corticosteroides aumenta drasticamente o risco de cronicidade (pericardite recorrente intratável) ao suprimir o clearance viral natural e induzir rebote inflamatório severo ao desmame.", correct: true },
        { text: "C) Porque os glicocorticoides aumentam paradoxalmente a transcrição do COX-2, exacerbando a dor e a inflamação aguda nas primeiras 48 horas.", correct: false },
        { text: "D) Porque eles provocam espasmo direto da artéria coronária direita, gerando infarto inferior simulando pericardite.", correct: false }
      ],
      errorMsg: "Erro na Terapêutica Corticoide! Os corticosteroides alteram severamente o clearance imunológico e causam intenso efeito 'rebote'. Seu uso precoce é o principal preditor isolado de pericardite recorrente e dependência crônica.",
      errorRef: "Referência: Diretrizes da ESC para Pericardite / Ensaios COPE e ICAP."
    },
    {
      title: "Questão 17/17: Farmacologia Avançada - Imunobiológicos",
      scenario: "Considere um paciente ambulatorial que, após meses, desenvolveu pericardite incessantemente recorrente e corticodependente, sem resposta às terapias tradicionais (AINE + Colchicina). O inflamassoma (especificamente o NLRP3) tem demonstrado papel central na patogênese dessa refratariedade. Diante disso, qual classe farmacológica emergente, de alto nível e custo, foca no bloqueio mecanicista desta via exata?",
      options: [
        { text: "A) Inibidores da ECA (como Enalapril), focando na reversão do remodelamento cardíaco elétrico a longo prazo.", correct: false },
        { text: "B) Anticorpos monoclonais antagonistas do receptor de IL-1 (como Anakinra ou Rilonacept), que bloqueiam diretamente o produto inflamatório efetor final do inflamassoma NLRP3, interrompendo o ciclo de autoimunidade autoinflamatória do pericárdio.", correct: true },
        { text: "C) Inibidores da fosfodiesterase tipo 5 (Sildenafil), pois a vasodilatação pulmonar descomprime passivamente o ventrículo direito colapsado.", correct: false },
        { text: "D) Antibióticos macrolídeos de longo prazo (como Azitromicina), pois promovem a supressão do RNA viral integrativo oculto no citoplasma miocárdico residual.", correct: false }
      ],
      errorMsg: "Erro de Imunofarmacologia Avançada! A pericardite refratária possui cunho autoinflamatório mediado pela Interleucina-1 (ativada pelo inflamassoma NLRP3). Inibidores de IL-1 (Anakinra) revolucionaram o tratamento dos casos corticosteroides-dependentes intratáveis.",
      errorRef: "Referência: Trial AIRTRIP / Atualizações em Terapêutica Cardiológica."
    }
  ];

  let currentStage = 0;
  let timeLeft = 1800; // 30 minutos (1800 segundos)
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
        <p>O tempo encerrou e a simulação de alto nível não pôde ser concluída.</p>
        <button class="btn-retry" onclick="location.reload()">Reiniciar Desafio</button>
      </div>
    `;
  }

  function renderStage() {
    if (currentStage >= stages.length) {
      clearInterval(timerInterval);
      headerBar.style.display = 'none';
      appDiv.innerHTML = `
        <div class="success">
          <h2 style="color:#28a745; margin-bottom: 10px;">🎉 Simulação Plena Concluída!</h2>
          <p>Você dominou com excelência os fundamentos epidemiológicos, fisiopatológicos, diagnósticos (Ecocardiograma e ECG) e bases farmacológicas complexas das doenças pericárdicas.</p>
          <hr style="border: 1px solid #d4edda; margin: 20px 0;">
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
      errorDiv.innerHTML = `<strong>${stage.errorMsg}</strong><div class="error-ref">${stage.errorRef}</div>`;
      
      timeLeft = Math.max(0, timeLeft - 60); // Penalidade de 1 minuto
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
