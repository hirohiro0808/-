<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#1a1a2e">
    <title>贪吃蛇游戏</title>
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🐍</text></svg>">
    <style>
        /* 重置样式 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none;
            user-select: none;
            touch-action: manipulation;
        }
        
        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen-Sans, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
            color: #fff;
        }
        
        /* 容器 */
        .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            height: 100vh;
            max-height: -webkit-fill-available;
            padding: 10px;
            padding-bottom: env(safe-area-inset-bottom, 10px);
            padding-top: env(safe-area-inset-top, 10px);
        }
        
        /* 顶部栏 */
        .header {
            width: 100%;
            text-align: center;
            padding: 10px 0;
        }
        
        .game-title {
            font-size: 2.2rem;
            font-weight: 800;
            background: linear-gradient(to right, #00b4db, #0083b0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 5px;
            text-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
        }
        
        .subtitle {
            color: #a0a0c0;
            font-size: 0.9rem;
        }
        
        /* 游戏区域 */
        .game-area {
            position: relative;
            width: 95%;
            max-width: 500px;
            margin: 0 auto;
        }
        
        #gameCanvas {
            display: block;
            width: 100%;
            height: auto;
            background-color: #0a0e27;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border: 2px solid rgba(255, 255, 255, 0.1);
        }
        
        /* 统计信息 */
        .stats {
            display: flex;
            justify-content: space-around;
            width: 95%;
            max-width: 500px;
            margin: 15px auto;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 15px;
            padding: 15px;
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .stat-item {
            text-align: center;
            flex: 1;
        }
        
        .stat-label {
            font-size: 0.85rem;
            color: #a0a0c0;
            margin-bottom: 5px;
        }
        
        .stat-value {
            font-size: 1.8rem;
            font-weight: 700;
            color: #00b4db;
        }
        
        /* 控制区域 */
        .controls {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 95%;
            max-width: 500px;
            margin-top: 10px;
        }
        
        /* 方向控制 */
        .d-pad {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: repeat(3, 1fr);
            gap: 10px;
            width: 200px;
            height: 200px;
            margin-bottom: 20px;
        }
        
        .dir-btn {
            background: rgba(255, 255, 255, 0.12);
            border: none;
            border-radius: 15px;
            color: white;
            font-size: 1.8rem;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.1s;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        }
        
        .dir-btn:active {
            transform: scale(0.92);
            background: rgba(0, 180, 219, 0.4);
        }
        
        .dir-up {
            grid-column: 2;
            grid-row: 1;
        }
        
        .dir-down {
            grid-column: 2;
            grid-row: 3;
        }
        
        .dir-left {
            grid-column: 1;
            grid-row: 2;
        }
        
        .dir-right {
            grid-column: 3;
            grid-row: 2;
        }
        
        /* 动作按钮 */
        .action-buttons {
            display: flex;
            justify-content: space-between;
            width: 100%;
            margin-top: 10px;
        }
        
        .action-btn {
            flex: 1;
            margin: 0 8px;
            padding: 18px 5px;
            border: none;
            border-radius: 15px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }
        
        .action-btn:active {
            transform: scale(0.96);
        }
        
        .start-btn {
            background: linear-gradient(to right, #00b09b, #96c93d);
            color: white;
        }
        
        .pause-btn {
            background: linear-gradient(to right, #ff9a00, #ff5e00);
            color: white;
        }
        
        /* 游戏结束界面 */
        .game-over {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border-radius: 12px;
            z-index: 100;
        }
        
        .game-over-content {
            text-align: center;
            padding: 30px;
            background: rgba(26, 26, 46, 0.95);
            border-radius: 20px;
            border: 2px solid rgba(0, 180, 219, 0.5);
            max-width: 80%;
        }
        
        .game-over-title {
            font-size: 2.5rem;
            color: #ff4757;
            margin-bottom: 15px;
        }
        
        .final-score {
            font-size: 1.8rem;
            margin-bottom: 25px;
            color: #00b4db;
        }
        
        .restart-btn {
            background: linear-gradient(to right, #8e2de2, #4a00e0);
            color: white;
            padding: 18px 30px;
            border: none;
            border-radius: 15px;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }
        
        .restart-btn:active {
            transform: scale(0.96);
        }
        
        /* 难度选择 */
        .difficulty {
            display: flex;
            justify-content: center;
            margin: 15px 0;
            width: 95%;
            max-width: 500px;
        }
        
        .diff-btn {
            padding: 12px 20px;
            margin: 0 5px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            border-radius: 50px;
            color: #a0a0c0;
            font-size: 0.95rem;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .diff-btn.active {
            background: #00b4db;
            color: white;
            box-shadow: 0 4px 10px rgba(0, 180, 219, 0.4);
        }
        
        /* 底部说明 */
        .instructions {
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.6);
            text-align: center;
            padding: 10px;
            margin-top: 10px;
        }
        
        /* 响应式调整 */
        @media (max-height: 700px) {
            .d-pad {
                width: 170px;
                height: 170px;
                margin-bottom: 10px;
            }
            
            .action-btn {
                padding: 15px 5px;
                font-size: 1rem;
            }
            
            .stats {
                padding: 12px;
                margin: 10px auto;
            }
            
            .stat-value {
                font-size: 1.6rem;
            }
        }
        
        @media (max-width: 380px) {
            .game-title {
                font-size: 1.9rem;
            }
            
            .d-pad {
                width: 160px;
                height: 160px;
            }
            
            .action-buttons {
                flex-direction: column;
                gap: 10px;
            }
            
            .action-btn {
                margin: 0;
            }
        }
        
        /* Safari专用优化 */
        @supports (-webkit-touch-callout: none) {
            .container {
                height: -webkit-fill-available;
            }
            
            .dir-btn {
                -webkit-appearance: none;
            }
            
            .action-btn, .restart-btn, .diff-btn {
                -webkit-appearance: none;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="game-title">贪吃蛇</h1>
            <p class="subtitle">滑动屏幕或使用方向按钮控制</p>
        </div>
        
        <div class="game-area">
            <canvas id="gameCanvas"></canvas>
            
            <div class="game-over" id="gameOverScreen">
                <div class="game-over-content">
                    <h2 class="game-over-title">游戏结束!</h2>
                    <p class="final-score">得分: <span id="finalScore">0</span></p>
                    <button class="restart-btn" id="restartBtn">重新开始游戏</button>
                </div>
            </div>
        </div>
        
        <div class="stats">
            <div class="stat-item">
                <div class="stat-label">得分</div>
                <div class="stat-value" id="score">0</div>
            </div>
            <div class="stat-item">
                <div class="stat-label">最高分</div>
                <div class="stat-value" id="highScore">0</div>
            </div>
            <div class="stat-item">
                <div class="stat-label">长度</div>
                <div class="stat-value" id="length">3</div>
            </div>
        </div>
        
        <div class="difficulty">
            <button class="diff-btn active" data-speed="150">简单</button>
            <button class="diff-btn" data-speed="100">中等</button>
            <button class="diff-btn" data-speed="70">困难</button>
        </div>
        
        <div class="controls">
            <div class="d-pad">
                <button class="dir-btn dir-up" id="upBtn">↑</button>
                <button class="dir-btn dir-down" id="downBtn">↓</button>
                <button class="dir-btn dir-left" id="leftBtn">←</button>
                <button class="dir-btn dir-right" id="rightBtn">→</button>
            </div>
            
            <div class="action-buttons">
                <button class="action-btn start-btn" id="startBtn">开始游戏</button>
                <button class="action-btn pause-btn" id="pauseBtn" disabled>暂停</button>
            </div>
        </div>
        
        <div class="instructions">
            滑动屏幕或点击方向按钮控制贪吃蛇。吃到食物得分，撞墙或撞到自己游戏结束。
        </div>
    </div>

    <script>
        // 游戏变量
        let canvas = document.getElementById('gameCanvas');
        let ctx = canvas.getContext('2d');
        let scoreElement = document.getElementById('score');
        let highScoreElement = document.getElementById('highScore');
        let lengthElement = document.getElementById('length');
        let gameOverScreen = document.getElementById('gameOverScreen');
        let finalScoreElement = document.getElementById('finalScore');
        
        // 控制按钮
        let upBtn = document.getElementById('upBtn');
        let downBtn = document.getElementById('downBtn');
        let leftBtn = document.getElementById('leftBtn');
        let rightBtn = document.getElementById('rightBtn');
        let startBtn = document.getElementById('startBtn');
        let pauseBtn = document.getElementById('pauseBtn');
        let restartBtn = document.getElementById('restartBtn');
        let diffButtons = document.querySelectorAll('.diff-btn');
        
        // 游戏参数
        let gridSize = 20;
        let speed = 150;
        let score = 0;
        let highScore = localStorage.getItem('snakeHighScore') || 0;
        let gameRunning = false;
        let gameLoop;
        let direction = 'right';
        let nextDirection = 'right';
        
        // 蛇初始状态
        let snake = [
            {x: 10, y: 10},
            {x: 9, y: 10},
            {x: 8, y: 10}
        ];
        
        // 食物初始位置
        let food = {x: 15, y: 15};
        
        // 初始化画布
        function initCanvas() {
            const container = document.querySelector('.game-area');
            const containerWidth = container.clientWidth;
            
            // 计算合适的网格数量（确保是偶数）
            const gridCount = Math.floor(containerWidth / gridSize);
            canvas.width = gridCount * gridSize;
            canvas.height = canvas.width; // 保持正方形
            
            // 更新食物位置（确保在画布内）
            if (food.x >= canvas.width / gridSize) {
                food.x = Math.floor((canvas.width / gridSize) / 2);
            }
            if (food.y >= canvas.height / gridSize) {
                food.y = Math.floor((canvas.height / gridSize) / 2);
            }
            
            drawGame();
        }
        
        // 绘制游戏
        function drawGame() {
            // 清空画布
            ctx.fillStyle = '#0a0e27';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // 绘制网格
            drawGrid();
            
            // 绘制食物
            drawFood();
            
            // 绘制蛇
            drawSnake();
        }
        
        // 绘制网格
        function drawGrid() {
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.05)';
            ctx.lineWidth = 1;
            
            // 垂直线
            for (let x = 0; x <= canvas.width; x += gridSize) {
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, canvas.height);
                ctx.stroke();
            }
            
            // 水平线
            for (let y = 0; y <= canvas.height; y += gridSize) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(canvas.width, y);
                ctx.stroke();
            }
        }
        
        // 绘制食物
        function drawFood() {
            // 食物主体
            ctx.fillStyle = '#ff4757';
            ctx.beginPath();
            ctx.arc(
                food.x * gridSize + gridSize / 2,
                food.y * gridSize + gridSize / 2,
                gridSize / 2 - 2,
                0,
                Math.PI * 2
            );
            ctx.fill();
            
            // 高光效果
            ctx.fillStyle = '#ff6b81';
            ctx.beginPath();
            ctx.arc(
                food.x * gridSize + gridSize / 2 - 3,
                food.y * gridSize + gridSize / 2 - 3,
                3,
                0,
                Math.PI * 2
            );
            ctx.fill();
        }
        
        // 绘制蛇
        function drawSnake() {
            // 绘制蛇的每一节
            for (let i = 0; i < snake.length; i++) {
                // 蛇头
                if (i === 0) {
                    ctx.fillStyle = '#00b4db';
                    ctx.fillRect(
                        snake[i].x * gridSize + 1, 
                        snake[i].y * gridSize + 1, 
                        gridSize - 2, 
                        gridSize - 2
                    );
                    
                    // 绘制眼睛
                    ctx.fillStyle = '#ffffff';
                    let eyeX1, eyeY1, eyeX2, eyeY2;
                    
                    // 根据方向确定眼睛位置
                    if (direction === 'right') {
                        eyeX1 = snake[i].x * gridSize + gridSize - 7;
                        eyeY1 = snake[i].y * gridSize + 7;
                        eyeX2 = snake[i].x * gridSize + gridSize - 7;
                        eyeY2 = snake[i].y * gridSize + gridSize - 7;
                    } else if (direction === 'left') {
                        eyeX1 = snake[i].x * gridSize + 7;
                        eyeY1 = snake[i].y * gridSize + 7;
                        eyeX2 = snake[i].x * gridSize + 7;
                        eyeY2 = snake[i].y * gridSize + gridSize - 7;
                    } else if (direction === 'up') {
                        eyeX1 = snake[i].x * gridSize + 7;
                        eyeY1 = snake[i].y * gridSize + 7;
                        eyeX2 = snake[i].x * gridSize + gridSize - 7;
                        eyeY2 = snake[i].y * gridSize + 7;
                    } else { // down
                        eyeX1 = snake[i].x * gridSize + 7;
                        eyeY1 = snake[i].y * gridSize + gridSize - 7;
                        eyeX2 = snake[i].x * gridSize + gridSize - 7;
                        eyeY2 = snake[i].y * gridSize + gridSize - 7;
                    }
                    
                    ctx.beginPath();
                    ctx.arc(eyeX1, eyeY1, 3, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.beginPath();
                    ctx.arc(eyeX2, eyeY2, 3, 0, Math.PI * 2);
                    ctx.fill();
                } 
                // 蛇身
                else {
                    // 交替颜色
                    ctx.fillStyle = i % 2 === 0 ? '#00d4ff' : '#0099cc';
                    ctx.fillRect(
                        snake[i].x * gridSize + 1, 
                        snake[i].y * gridSize + 1, 
                        gridSize - 2, 
                        gridSize - 2
                    );
                }
            }
        }
        
        // 移动蛇
        function moveSnake() {
            // 更新方向
            direction = nextDirection;
            
            // 计算新头部位置
            const head = {x: snake[0].x, y: snake[0].y};
            
            switch (direction) {
                case 'up': head.y -= 1; break;
                case 'down': head.y += 1; break;
                case 'left': head.x -= 1; break;
                case 'right': head.x += 1; break;
            }
            
            // 检查碰撞
            if (
                head.x < 0 || 
                head.y < 0 || 
                head.x >= canvas.width / gridSize || 
                head.y >= canvas.height / gridSize
            ) {
                gameOver();
                return;
            }
            
            // 检查是否撞到自己
            for (let i = 0; i < snake.length; i++) {
                if (snake[i].x === head.x && snake[i].y === head.y) {
                    gameOver();
                    return;
                }
            }
            
            // 添加新头部
            snake.unshift(head);
            
            // 检查是否吃到食物
            if (head.x === food.x && head.y === food.y) {
                // 增加分数
                score += 10;
                scoreElement.textContent = score;
                lengthElement.textContent = snake.length;
                
                // 生成新食物
                generateFood();
                
                // 更新最高分
                if (score > highScore) {
                    highScore = score;
                    highScoreElement.textContent = highScore;
                    localStorage.setItem('snakeHighScore', highScore);
                }
            } else {
                // 如果没有吃到食物，移除尾部
                snake.pop();
            }
            
            // 重绘游戏
            drawGame();
        }
        
        // 生成食物
        function generateFood() {
            let foodOnSnake;
            
            do {
                foodOnSnake = false;
                food.x = Math.floor(Math.random() * (canvas.width / gridSize));
                food.y = Math.floor(Math.random() * (canvas.height / gridSize));
                
                // 确保食物不在蛇身上
                for (let i = 0; i < snake.length; i++) {
                    if (snake[i].x === food.x && snake[i].y === food.y) {
                        foodOnSnake = true;
                        break;
                    }
                }
            } while (foodOnSnake);
        }
        
        // 开始游戏
        function startGame() {
            if (gameRunning) return;
            
            gameRunning = true;
            startBtn.disabled = true;
            pauseBtn.disabled = false;
            
            gameLoop = setInterval(moveSnake, speed);
        }
        
        // 暂停游戏
        function pauseGame() {
            if (!gameRunning) return;
            
            gameRunning = false;
            clearInterval(gameLoop);
            startBtn.disabled = false;
            pauseBtn.disabled = true;
        }
        
        // 重新开始游戏
        function restartGame() {
            // 重置游戏状态
            gameRunning = false;
            clearInterval(gameLoop);
            
            // 重置蛇
            snake = [
                {x: 10, y: 10},
                {x: 9, y: 10},
                {x: 8, y: 10}
            ];
            
            // 重置方向
            direction = 'right';
            nextDirection = 'right';
            
            // 重置分数
            score = 0;
            scoreElement.textContent = score;
            lengthElement.textContent = snake.length;
            
            // 生成新食物
            generateFood();
            
            // 隐藏游戏结束界面
            gameOverScreen.style.display = 'none';
            
            // 更新按钮状态
            startBtn.disabled = false;
            pauseBtn.disabled = true;
            
            // 重绘游戏
            drawGame();
        }
        
        // 游戏结束
        function gameOver() {
            gameRunning = false;
            clearInterval(gameLoop);
            
            // 显示最终分数
            finalScoreElement.textContent = score;
            
            // 显示游戏结束界面
            gameOverScreen.style.display = 'flex';
            
            // 更新按钮状态
            startBtn.disabled = false;
            pauseBtn.disabled = true;
        }
        
        // 改变方向
        function changeDirection(newDirection) {
            // 防止直接反向移动
            if (
                (newDirection === 'up' && direction !== 'down') ||
                (newDirection === 'down' && direction !== 'up') ||
                (newDirection === 'left' && direction !== 'right') ||
                (newDirection === 'right' && direction !== 'left')
            ) {
                nextDirection = newDirection;
            }
        }
        
        // 设置游戏难度
        function setDifficulty(newSpeed) {
            speed = newSpeed;
            
            // 如果游戏正在进行中，重新设置游戏循环
            if (gameRunning) {
                clearInterval(gameLoop);
                gameLoop = setInterval(moveSnake, speed);
            }
        }
        
        // 初始化
        function init() {
            // 设置最高分
            highScoreElement.textContent = highScore;
            
            // 初始化画布
            initCanvas();
            
            // 添加事件监听器
            
            // 窗口大小变化时重新初始化画布
            window.addEventListener('resize', initCanvas);
            
            // 方向按钮控制
            upBtn.addEventListener('click', () => changeDirection('up'));
            downBtn.addEventListener('click', () => changeDirection('down'));
            leftBtn.addEventListener('click', () => changeDirection('left'));
            rightBtn.addEventListener('click', () => changeDirection('right'));
            
            // 动作按钮
            startBtn.addEventListener('click', startGame);
            pauseBtn.addEventListener('click', pauseGame);
            restartBtn.addEventListener('click', restartGame);
            
            // 难度按钮
            diffButtons.forEach(button => {
                button.addEventListener('click', () => {
                    // 移除所有按钮的active类
                    diffButtons.forEach(btn => btn.classList.remove('active'));
                    
                    // 给当前按钮添加active类
                    button.classList.add('active');
                    
                    // 设置难度
                    const newSpeed = parseInt(button.getAttribute('data-speed'));
                    setDifficulty(newSpeed);
                });
            });
            
            // 键盘控制（在电脑上测试用）
            document.addEventListener('keydown', (e) => {
                if (!gameRunning) return;
                
                switch (e.key) {
                    case 'ArrowUp': e.preventDefault(); changeDirection('up'); break;
                    case 'ArrowDown': e.preventDefault(); changeDirection('down'); break;
                    case 'ArrowLeft': e.preventDefault(); changeDirection('left'); break;
                    case 'ArrowRight': e.preventDefault(); changeDirection('right'); break;
                    case ' ': e.preventDefault(); pauseGame(); break;
                }
            });
            
            // 触摸滑动控制（移动设备）
            let touchStartX = 0;
            let touchStartY = 0;
            
            canvas.addEventListener('touchstart', (e) => {
                if (!gameRunning) return;
                
                touchStartX = e.touches[0].clientX;
                touchStartY = e.touches[0].clientY;
                e.preventDefault();
            }, { passive: false });
            
            canvas.addEventListener('touchmove', (e) => {
                e.preventDefault();
            }, { passive: false });
            
            canvas.addEventListener('touchend', (e) => {
                if (!gameRunning) return;
                
                const touchEndX = e.changedTouches[0].clientX;
                const touchEndY = e.changedTouches[0].clientY;
                
                const dx = touchEndX - touchStartX;
                const dy = touchEndY - touchStartY;
                
                // 确定滑动方向
                if (Math.abs(dx) > Math.abs(dy)) {
                    // 水平滑动
                    if (dx > 20) {
                        changeDirection('right');
                    } else if (dx < -20) {
                        changeDirection('left');
                    }
                } else {
                    // 垂直滑动
                    if (dy > 20) {
                        changeDirection('down');
                    } else if (dy < -20) {
                        changeDirection('up');
                    }
                }
                
                e.preventDefault();
            }, { passive: false });
            
            // 初始绘制
            drawGame();
        }
        
        // 页面加载完成后初始化游戏
        window.addEventListener('load', init);
    </script>
</body>
</html>