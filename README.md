<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>As Aventuras do Agrinho: Sustentabilidade no Campo</title>
    <style>
        :root {
            --primary: #4caf50;
            --primary-dark: #2e7d32;
            --accent: #ffeb3b;
            --bg: #e8f5e9;
            --card-bg: #ffffff;
            --text: #333333;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        h1 {
            color: var(--primary-dark);
            font-size: 2.2rem;
            margin-bottom: 5px;
        }

        .subtitle {
            color: #555;
            font-size: 1rem;
        }

        .game-container {
            background: var(--card-bg);
            max-width: 600px;
            width: 100%;
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.12);
            text-align: center;
        }

        .status-bar {
            display: flex;
            justify-content: space-between;
            background: #f1f8e9;
            padding: 12px 20px;
            border-radius: 8px;
            margin-bottom: 25px;
            font-weight: bold;
            border: 1px solid #c8e6c9;
        }

        .status-item {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .question-box {
            font-size: 1.2rem;
            margin-bottom: 25px;
            line-height: 1.5;
            min-height: 70px;
            color: #1b5e20;
            font-weight: 600;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .btn-option {
            background-color: #f5f5f5;
            border: 2px solid #e0e0e0;
            padding: 15px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            text-align: left;
            transition: all 0.2s ease;
            font-weight: 500;
        }

        .btn-option:hover {
            background-color: #e8f5e9;
            border-color: var(--primary);
            transform: translateY(-2px);
        }

        .feedback-box {
            margin-top: 20px;
            padding: 15px;
            border-radius: 8px;
            font-weight: bold;
            display: none;
        }

        .feedback-success {
            background-color: #c8e6c9;
            color: #1b5e20;
        }

        .feedback-error {
            background-color: #ffcdd2;
            color: #b71c1c;
        }

        .btn-next {
            margin-top: 20px;
            background-color: var(--primary-dark);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            display: none;
        }

        .btn-next:hover {
            background-color: #143d16;
        }

        .screen {
            display: none;
        }

        .screen.active {
            display: block;
        }

        .btn-start {
            background-color: var(--primary-dark);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 10px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
            transition: background 0.2s;
        }

        .btn-start:hover {
            background-color: #143d16;
        }

        .character-icon {
            font-size: 4rem;
            margin-bottom: 15px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Missão Agrinho 🌱</h1>
        <p class="subtitle">Proteja o meio ambiente e ajude a comunidade rural!</p>
    </header>

    <div class="game-container">
        
        <!-- Tela Inicial -->
        <div id="start-screen" class="screen active">
            <div class="character-icon">🤠🧑‍🌾</div>
            <h2>Bem-vindo à Fazenda Sustentável</h2>
            <p style="margin: 15px 0; color: #666; line-height: 1.6;">
                Tome as decisões corretas sobre preservação, uso da água e cidadania para ganhar Pontos de Ecologia e se tornar um guardião da natureza!
            </p>
            <button class="btn-start" id="start-btn">Começar Desafio</button>
        </div>

        <!-- Tela do Jogo -->
        <div id="game-screen" class="screen">
            <div class="status-bar">
                <div class="status-item">🌍 Progresso: <span id="progress-display">1/5</span></div>
                <div class="status-item">⭐ EcoPontos: <span id="score-display">0</span></div>
            </div>

            <div class="question-box" id="question-text">
                Carregando pergunta...
            </div>

            <div class="options-container" id="options-box">
                <!-- Botões gerados via JS -->
            </div>

            <div class="feedback-box" id="feedback-message"></div>
            
            <button class="btn-next" id="next-btn">Próxima Missão ➡️</button>
        </div>

        <!-- Tela de Fim de Jogo -->
        <div id="end-screen" class="screen">
            <div class="character-icon">🏆</div>
            <h2>Missão Cumprida!</h2>
            <p style="margin: 15px 0; font-size: 1.2rem;">
                Você terminou o desafio com <strong id="final-score" style="color: var(--primary-dark);">0</strong> EcoPontos!
            </p>
            <p id="final-feedback" style="color: #555; margin-bottom: 25px;"></p>
            <button class="btn-start" onclick="location.reload()">Jogar Novamente</button>
        </div>

    </div>

    <script>
        // Banco de dados das missões do Agrinho
        const quizData = [
            {
                question: "1. Próximo à plantação corre um pequeno riacho. O que deve ser feito para protegê-lo?",
                options: [
                    { text: "Preservar a Mata Ciliar (árvores nativas na margem).", correct: true, points: 20, feedback: "Correto! A mata ciliar segura a terra e evita o assoreamento do rio." },
                    { text: "Retirar as árvores para plantar lavoura até a beira da água.", correct: false, points: 0, feedback: "Incorreto. Sem árvores, a terra cai no rio e a água seca." }
                ]
            },
            {
                question: "2. Sobraram embalagens vazias de defensivos agrícolas após o uso. Qual o destino correto?",
                options: [
                    { text: "Queimar ou enterrar no fundo da propriedade.", correct: false, points: 0, feedback: "Incorreto. Isso polui o solo, o ar e o lençol freático." },
                    { text: "Realizar a tríplice lavagem e devolver nos postos de coleta.", correct: true, points: 20, feedback: "Excelente! A logística reversa garante o descarte seguro e reciclagem." }
                ]
            },
            {
                question: "3. Qual é a melhor técnica para evitar a erosão do solo em terrenos inclinados?",
                options: [
                    { text: "Plantio em curvas de nível e rotação de culturas.", correct: true, points: 20, feedback: "Certo! Isso segura a água da chuva e mantém o solo fértil." },
                    { text: "Arar a terra de cima para baixo para escoar a água mais rápido.", correct: false, points: 0, feedback: "Incorreto. Isso cria enxurradas que destroem a camada fértil do solo." }
                ]
            },
            {
                question: "4. No agronegócio moderno, como os drones e a tecnologia ajudam o meio ambiente?",
                options: [
                    { text: "Gastando mais energia e combustível sem necessidade.", correct: false, points: 0, feedback: "Incorreto. A tecnologia otimiza o trabalho no campo." },
                    { text: "Mapeando pragas para aplicar insumos apenas onde é necessário.", correct: true, points: 20, feedback: "Perfeito! Isso reduz o desperdício e economiza recursos." }
                ]
            },
            {
                question: "5. Cidadania também faz parte do Agrinho. Como ajudar a comunidade local?",
                options: [
                    { text: "Compartilhando conhecimentos sobre sustentabilidade com vizinhos.", correct: true, points: 20, feedback: "Muito bem! O conhecimento compartilhado transforma toda a comunidade." },
                    { text: "Cuidar apenas da própria fazenda e ignorar o resto da região.", correct: false, points: 0, feedback: "Incorreto. O bem-estar coletivo fortalece a agricultura familiar." }
                ]
            }
        ];

        // Estado do jogo
        let currentQuestionIndex = 0;
        let score = 0;

        // Elementos das telas
        const startScreen = document.getElementById('start-screen');
        const gameScreen = document.getElementById('game-screen');
        const endScreen = document.getElementById('end-screen');

        // Elementos interativos
        const startBtn = document.getElementById('start-btn');
        const nextBtn = document.getElementById('next-btn');
        const questionText = document.getElementById('question-text');
        const optionsBox = document.getElementById('options-box');
        const feedbackMessage = document.getElementById('feedback-message');
        
        // Displays
