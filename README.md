# khushtalwar.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Valentine Question</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: pink;
            font-family: Arial, sans-serif;
        }

        h1 {
            margin-bottom: 30px;
            color: #b30059;
        }

        .buttons {
            position: relative;
            width: 300px;
            height: 150px;
        }

        button {
            padding: 12px 25px;
            font-size: 18px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        #yes {
            background-color: #ff4d88;
            color: white;
            margin-right: 20px;
        }

        #no {
            background-color: #999;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

    <h1>Drishuuuu will you be my Valentine? 💖</h1>

    <div class="buttons">
        <button id="yes" onclick="yesClick()">Yes 💕</button>
        <button id="no" onmouseover="moveNo()">No 😜</button>
    </div>

    <script>
        function yesClick() {
            document.body.innerHTML = "<h1>Yayyy!! ❤️🥰 Love you!!</h1>";
        }

        function moveNo() {
            const noBtn = document.getElementById("no");
            const container = document.querySelector(".buttons");

            const maxX = container.clientWidth - noBtn.offsetWidth;
            const maxY = container.clientHeight - noBtn.offsetHeight;

            const randomX = Math.random() * maxX;
            const randomY = Math.random() * maxY;

            noBtn.style.left = randomX + "px";
            noBtn.style.top = randomY + "px";
        }
    </script>

</body>
</html>
