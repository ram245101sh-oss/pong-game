<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pong Game</title>
    <style>
        body { background: black; }
        canvas { display: block; margin: auto; background: black; }
        #scoreboard { color: white; font-size: 20px; text-align: center; }
    </style>
</head>
<body>
    <canvas id="pong" width="800" height="400"></canvas>
    <div id="scoreboard">
        <span id="playerScore">0</span> : <span id="computerScore">0</span>
    </div>
    <script>
        const canvas = document.getElementById('pong');
        const context = canvas.getContext('2d');

        let playerScore = 0;
        let computerScore = 0;
        const ballSize = 10;

        const paddleWidth = 10;
        const paddleHeight = 100;
        const player = { x: 0, y: (canvas.height - paddleHeight) / 2, width: paddleWidth, height: paddleHeight, speed: 20 }; 
        const computer = { x: canvas.width - paddleWidth, y: (canvas.height - paddleHeight) / 2, width: paddleWidth, height: paddleHeight, speed: 4 };
        const ball = { x: canvas.width / 2, y: canvas.height / 2, radius: ballSize, speed: 5, directionX: 1, directionY: 1 };

        function draw() {
            context.clearRect(0, 0, canvas.width, canvas.height);
            context.fillStyle = 'white';
            // Draw paddles
            context.fillRect(player.x, player.y, player.width, player.height);
            context.fillRect(computer.x, computer.y, computer.width, computer.height);
            // Draw ball
            context.beginPath();
            context.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
            context.fill();
        }

        function update() {
            ball.x += ball.speed * ball.directionX;
            ball.y += ball.speed * ball.directionY;

            // Ball collision with top/bottom walls
            if (ball.y + ball.radius >= canvas.height || ball.y - ball.radius <= 0) {
                ball.directionY *= -1;
            }

            // Ball collision with paddles
            if ((ball.x - ball.radius <= player.x + player.width && ball.y >= player.y && ball.y <= player.y + player.height) || 
                (ball.x + ball.radius >= computer.x && ball.y >= computer.y && ball.y <= computer.y + computer.height)) {
                ball.directionX *= -1;
            }

            // Scoring
            if (ball.x + ball.radius < 0) {
                computerScore++;
                resetBall();
            } else if (ball.x - ball.radius > canvas.width) {
                playerScore++;
                resetBall();
            }

            // Computer AI
            computer.y += (ball.y - (computer.y + computer.height / 2)) * 0.09;

            // Update scoreboard
            document.getElementById('playerScore').innerText = playerScore;
            document.getElementById('computerScore').innerText = computerScore;
        }

        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.directionX *= -1;
        }

        function gameLoop() {
            draw();
            update();
            requestAnimationFrame(gameLoop);
        }

        document.addEventListener('mousemove', (event) => {
            const rect = canvas.getBoundingClientRect();
            const mouseY = event.clientY - rect.top;
            player.y = mouseY - player.height / 2;
            if (player.y < 0) player.y = 0;
            if (player.y + player.height > canvas.height) player.y = canvas.height - player.height;
        });

        document.addEventListener('keydown', (event) => {
            if (event.key === 'ArrowUp' && player.y > 0) {
                player.y -= player.speed;
            } else if (event.key === 'ArrowDown' && player.y + player.height < canvas.height) {
                player.y += player.speed;
            }
        });

        gameLoop();
    </script>
</body>
</html>
