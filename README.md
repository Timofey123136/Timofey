# Timofey
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Крестики-нолики</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #fff;
            padding: 20px;
        }
        
        .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            max-width: 800px;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.08);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        
        h1 {
            margin-bottom: 10px;
            color: #4cc9f0;
            text-align: center;
            font-size: 2.8rem;
            text-shadow: 0 0 10px rgba(76, 201, 240, 0.5);
        }
        
        .subtitle {
            margin-bottom: 25px;
            color: #b8c1ec;
            font-size: 1.2rem;
            text-align: center;
        }
        
        .game-info {
            display: flex;
            justify-content: space-between;
            width: 100%;
            margin-bottom: 25px;
            padding: 15px;
            background-color: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
        }
        
        .player-turn {
            font-size: 1.4rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .player-turn .x {
            color: #f72585;
        }
        
        .player-turn .o {
            color: #4cc9f0;
        }
        
        .score-board {
            display: flex;
            gap: 20px;
        }
        
        .score {
            text-align: center;
            padding: 8px 15px;
            border-radius: 8px;
            background-color: rgba(0, 0, 0, 0.3);
            min-width: 80px;
        }
        
        .score-x {
            border: 2px solid #f72585;
        }
        
        .score-o {
            border: 2px solid #4cc9f0;
        }
        
        .score-title {
            font-size: 0.9rem;
            color: #b8c1ec;
        }
        
        .score-value {
            font-size: 1.8rem;
            font-weight: bold;
        }
        
        .game-board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-gap: 10px;
            margin-bottom: 25px;
            width: 100%;
            max-width: 450px;
            aspect-ratio: 1 / 1;
        }
        
        .cell {
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .cell:hover {
            background-color: rgba(255, 255, 255, 0.15);
            transform: translateY(-3px);
        }
        
        .cell.x {
            color: #f72585;
            text-shadow: 0 0 10px rgba(247, 37, 133, 0.5);
        }
        
        .cell.o {
            color: #4cc9f0;
            text-shadow: 0 0 10px rgba(76, 201, 240, 0.5);
        }
        
        .cell.win {
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(76, 201, 240, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(76, 201, 240, 0); }
            100% { box-shadow: 0 0 0 0 rgba(76, 201, 240, 0); }
        }
        
        .controls {
            display: flex;
            gap: 15px;
            margin-top: 10px;
        }
        
        button {
            padding: 12px 25px;
            font-size: 1.1rem;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.2s ease;
        }
        
        .reset-btn {
            background-color: #4361ee;
            color: white;
        }
        
        .reset-btn:hover {
            background-color: #3a56d4;
            transform: translateY(-3px);
        }
        
        .new-game-btn {
            background-color: #f72585;
            color: white;
        }
        
        .new-game-btn:hover {
            background-color: #e01e75;
            transform: translateY(-3px);
        }
        
        .message {
            font-size: 1.5rem;
            margin-top: 20px;
            height: 40px;
            text-align: center;
            color: #b8c1ec;
            font-weight: bold;
        }
        
        .winner-message {
            color: #4cc9f0;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .instructions {
            margin-top: 25px;
            padding: 15px;
            background-color: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
            max-width: 450px;
        }
        
        .instructions h3 {
            color: #b8c1ec;
            margin-bottom: 8px;
        }
        
        .instructions p {
            font-size: 0.95rem;
            line-height: 1.5;
            color: #a0a7d0;
        }
        
        @media (max-width: 600px) {
            .game-board {
                max-width: 350px;
            }
            
            .cell {
                font-size: 3rem;
            }
            
            h1 {
                font-size: 2.2rem;
            }
            
            .game-info {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }
            
            .controls {
                flex-direction: column;
                width: 100%;
            }
            
            button {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Крестики-нолики</h1>
        <p class="subtitle">Сыграйте в классическую игру против друга</p>
        
        <div class="game-info">
            <div class="player-turn">
                Сейчас ход: <span id="current-player" class="x">X</span>
            </div>
            <div class="score-board">
                <div class="score score-x">
                    <div class="score-title">Крестики (X)</div>
                    <div class="score-value" id="score-x">0</div>
                </div>
                <div class="score score-o">
                    <div class="score-title">Нолики (O)</div>
                    <div class="score-value" id="score-o">0</div>
                </div>
            </div>
        </div>
        
        <div class="game-board" id="game-board">
            <!-- Клетки будут созданы через JavaScript -->
        </div>
        
        <div class="message" id="message"></div>
        
        <div class="controls">
            <button class="reset-btn" id="reset-btn">Сбросить игру</button>
            <button class="new-game-btn" id="new-game-btn">Новая игра</button>
        </div>
        
        <div class="instructions">
            <h3>Как играть:</h3>
            <p>Игроки по очереди ставят крестики (X) и нолики (O) на поле 3x3. Первый игрок, выстроивший в ряд 3 своих фигуры по горизонтали, вертикали или диагонали, выигрывает. Если все клетки заполнены, но ни один игрок не выстроил ряд, игра заканчивается вничью.</p>
        </div>
    </div>

    <script>
        // Игровые переменные
        let currentPlayer = 'X';
        let gameBoard = ['', '', '', '', '', '', '', '', ''];
        let gameActive = true;
        let scores = { X: 0, O: 0 };
        
        // Выигрышные комбинации
        const winPatterns = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8], // Горизонтальные
            [0, 3, 6], [1, 4, 7], [2, 5, 8], // Вертикальные
            [0, 4, 8], [2, 4, 6]             // Диагональные
        ];
        
        // Элементы DOM
        const gameBoardElement = document.getElementById('game-board');
        const currentPlayerElement = document.getElementById('current-player');
        const messageElement = document.getElementById('message');
        const resetButton = document.getElementById('reset-btn');
        const newGameButton = document.getElementById('new-game-btn');
        const scoreXElement = document.getElementById('score-x');
        const scoreOElement = document.getElementById('score-o');
        
        // Инициализация игрового поля
        function initGameBoard() {
            gameBoardElement.innerHTML = '';
            
            for (let i = 0; i < 9; i++) {
                const cell = document.createElement('div');
                cell.classList.add('cell');
                cell.dataset.index = i;
                cell.addEventListener('click', () => cellClick(i));
                gameBoardElement.appendChild(cell);
            }
        }
        
        // Обработка клика по клетке
        function cellClick(index) {
            // Если игра не активна или клетка уже занята, выходим
            if (!gameActive || gameBoard[index] !== '') return;
            
            // Заполняем клетку
            gameBoard[index] = currentPlayer;
            
            // Обновляем отображение
            updateGameBoard();
            
            // Проверяем на победу
            if (checkWin()) {
                endGame(false);
                return;
            }
            
            // Проверяем на ничью
            if (checkDraw()) {
                endGame(true);
                return;
            }
            
            // Меняем игрока
            currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
            updateCurrentPlayerDisplay();
        }
        
        // Обновление отображения игрового поля
        function updateGameBoard() {
            const cells = document.querySelectorAll('.cell');
            
            cells.forEach((cell, index) => {
                cell.textContent = gameBoard[index];
                if (gameBoard[index] === 'X') {
                    cell.classList.add('x');
                    cell.classList.remove('o');
                } else if (gameBoard[index] === 'O') {
                    cell.classList.add('o');
                    cell.classList.remove('x');
                } else {
                    cell.classList.remove('x', 'o');
                }
            });
        }
        
        // Обновление отображения текущего игрока
        function updateCurrentPlayerDisplay() {
            currentPlayerElement.textContent = currentPlayer;
            currentPlayerElement.className = currentPlayer === 'X' ? 'x' : 'o';
        }
        
        // Проверка на победу
        function checkWin() {
            for (const pattern of winPatterns) {
                const [a, b, c] = pattern;
                
                if (
                    gameBoard[a] !== '' &&
                    gameBoard[a] === gameBoard[b] &&
                    gameBoard[a] === gameBoard[c]
                ) {
                    // Подсветка выигрышной комбинации
                    highlightWinningCells(pattern);
                    return true;
                }
            }
            
            return false;
        }
        
        // Подсветка выигрышных клеток
        function highlightWinningCells(pattern) {
            const cells = document.querySelectorAll('.cell');
            
            pattern.forEach(index => {
                cells[index].classList.add('win');
            });
        }
        
        // Проверка на ничью
        function checkDraw() {
            return !gameBoard.includes('');
        }
        
        // Завершение игры
        function endGame(isDraw) {
            gameActive = false;
            
            if (isDraw) {
                messageElement.textContent = 'Ничья!';
                messageElement.classList.add('winner-message');
            } else {
                messageElement.textContent = `Игрок ${currentPlayer} победил!`;
                messageElement.classList.add('winner-message');
                
                // Обновляем счет
                scores[currentPlayer]++;
                updateScores();
            }
        }
        
        // Обновление счета
        function updateScores() {
            scoreXElement.textContent = scores.X;
            scoreOElement.textContent = scores.O;
        }
        
        // Сброс игры (без сброса счета)
        function resetGame() {
            gameBoard = ['', '', '', '', '', '', '', '', ''];
            gameActive = true;
            currentPlayer = 'X';
            messageElement.textContent = '';
            messageElement.classList.remove('winner-message');
            
            updateCurrentPlayerDisplay();
            updateGameBoard();
            
            // Убираем подсветку выигрышных клеток
            const cells = document.querySelectorAll('.cell');
            cells.forEach(cell => {
                cell.classList.remove('win');
            });
        }
        
        // Новая игра (со сбросом счета)
        function newGame() {
            scores = { X: 0, O: 0 };
            updateScores();
            resetGame();
        }
        
        // Назначение обработчиков событий
        resetButton.addEventListener('click', resetGame);
        newGameButton.addEventListener('click', newGame);
        
        // Инициализация игры
        initGameBoard();
        updateCurrentPlayerDisplay();
        updateScores();
    </script>
</body>
</html>
