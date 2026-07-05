<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Sumi!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body, html {
            background: #000;
            color: white;
            overflow: hidden;
            width: 100%;
            height: 100%;
        }

        .slide {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 40px;
            background: radial-gradient(circle, #250047 0%, #000000 100%);
        }

        .slide.active {
            display: flex;
        }

        /* Large Screen Navigation Buttons */
        button {
            background: linear-gradient(45deg, #ff4081, #ff80ab);
            color: white;
            border: none;
            padding: 20px 50px;
            font-size: 1.8rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 8px 25px rgba(255, 64, 129, 0.6);
            transition: all 0.3s ease;
            z-index: 10;
            margin-top: 40px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        button:hover {
            transform: scale(1.1) translateY(-3px);
            box-shadow: 0 12px 30px rgba(255, 64, 129, 0.8);
            background: linear-gradient(45deg, #e91e63, #ff4081);
        }

        /* Slide 1: Massive Dramatic Curtains */
        .curtain-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 5;
            pointer-events: none;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: #7a0000;
            background-image: repeating-linear-gradient(90deg, #600000, #7a0000 30px, #990000 60px);
            box-shadow: inset 0 0 50px rgba(0,0,0,0.8);
            transition: transform 2s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .curtain.left { transform-origin: left; }
        .curtain.right { transform-origin: right; }

        .open .curtain.left { transform: scaleX(0); }
        .open .curtain.right { transform: scaleX(0); }

        .slide-title {
            font-size: 4rem;
            z-index: 4;
            margin-bottom: 20px;
            text-shadow: 0 0 20px rgba(255,255,255,0.3);
            font-weight: 800;
        }

        /* Slide 2: Giant Rotating 3D Wishes */
        .rotating-wish {
            font-size: 6rem;
            color: #ffd700;
            font-weight: 900;
            margin-bottom: 30px;
            animation: rotateWish 5s linear infinite;
            text-shadow: 0 0 25px rgba(255,215,0,0.7);
            letter-spacing: 2px;
        }

        .sub-wish {
            font-size: 2.2rem;
            color: #e0e0e0;
            max-width: 800px;
            line-height: 1.5;
        }

        @keyframes rotateWish {
            0% { transform: rotateY(0deg); }
            100% { transform: rotateY(360deg); }
        }

        /* Slide 3: Full Page Crackers & Giant Gift Box */
        .surprise-title {
            color: #ffeb3b;
            font-size: 6rem;
            font-weight: 900;
            margin-bottom: 20px;
            text-shadow: 0 0 30px rgba(255, 235, 59, 0.6);
        }

        .gift-box {
            font-size: 12rem;
            margin: 20px 0;
            animation: rotateGift 3s linear infinite;
            filter: drop-shadow(0 0 30px rgba(255,255,255,0.4));
        }

        @keyframes rotateGift {
            0% { transform: rotate(0deg) scale(1); }
            50% { transform: rotate(180deg) scale(1.1); }
            100% { transform: rotate(360deg) scale(1); }
        }

        /* Full Screen Crackers Setup */
        .cracker {
            position: absolute;
            width: 15px;
            height: 15px;
            border-radius: 50%;
            opacity: 0;
            top: 50%;
            left: 50%;
        }

        .active .cracker {
            animation: explodeFullPage 2.5s ease-out infinite;
        }

        @keyframes explodeFullPage {
            0% { transform: translate(-50%, -50%) scale(1); opacity: 1; background: #fff; }
            30% { background: #ffeb3b; }
            60% { background: #ff4081; }
            100% { transform: translate(var(--x), var(--y)) scale(0); opacity: 0; background: #00e5ff; }
        }

        /* Slide 4: Full Page Elegant Telugu Blessings */
        .blessing-container {
            max-width: 90%;
            display: flex;
            flex-direction: column;
            gap: 30px;
            align-items: center;
        }

        .blessing-headline {
            font-size: 5.5rem;
            color: #ffd700;
            font-weight: bold;
            text-shadow: 0 0 30px rgba(255,215,0,0.6);
            animation: pulse 2s infinite alternate;
        }

        .blessing-body {
            font-size: 3.2rem;
            color: #ffffff;
            line-height: 1.8;
            text-shadow: 0 0 20px rgba(255, 64, 129, 0.5);
            animation: fadeInUp 2s ease-out;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.03); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <!-- Audio Element for Birthday Track -->
    <audio id="birthday-music" src="https://actions.google.com/sounds/v1/celebrations/horns_hooray.ogg" preload="auto" loop></audio>

    <!-- SLIDE 1: FULL SCREEN CURTAIN -->
    <div id="slide1" class="slide active">
        <div class="curtain-container" id="curtain-wrapper">
            <div class="curtain left"></div>
            <div class="curtain right"></div>
        </div>
        <h1 class="slide-title">A Special Surprise Awaits...</h1>
        <button onclick="openCurtains()">Open Curtains 🎭</button>
    </div>

    <!-- SLIDE 2: FULL SCREEN ROTATING WISHES -->
    <div id="slide2" class="slide">
        <div class="rotating-wish">✨ Happy Birthday Sumi! ✨</div>
        <p class="sub-wish">Wishing you a magnificent year ahead, loaded with immense happiness, beautiful memories, and shining success!</p>
        <button onclick="goToSlide(3)">Press for Surprise 🎁</button>
    </div>

    <!-- SLIDE 3: FULL SCREEN CELEBRATION & MUSIC -->
    <div id="slide3" class="slide">
        <!-- Giant Crackers scattering across the whole viewport width and height -->
        <div class="cracker" style="--x: -40vw; --y: -35vh; animation-delay: 0s;"></div>
        <div class="cracker" style="--x: 35vw; --y: -40vh; animation-delay: 0.2s;"></div>
        <div class="cracker" style="--x: -30vw; --y: 30vh; animation-delay: 0.4s;"></div>
        <div class="cracker" style="--x: 40vw; --y: 25vh; animation-delay: 0.6s;"></div>
        <div class="cracker" style="--x: -10vw; --y: -45vh; animation-delay: 0.8s;"></div>
        <div class="cracker" style="--x: 15vw; --y: 40vh; animation-delay: 1s;"></div>
        <div class="cracker" style="--x: 0vw; --y: -25vh; animation-delay: 1.2s;"></div>

        <h1 class="surprise-title">Surprise!! 🎉</h1>
        <div class="gift-box">🎁</div>
        
        <button onclick="goToSlide(4)">Press for Blessings 🙏</button>
    </div>

    <!-- SLIDE 4: FULL SCREEN TELUGU BLESSINGS -->
    <div id="slide4" class="slide">
        <div class="blessing-container">
            <div class="blessing-headline">పుట్టినరోజు శుభాకాంక్షలు సుమి!</div>
            <div class="blessing-body">
                నువ్వు ఎల్లప్పుడూ ఆయురారోగ్యాలతో, అష్టైశ్వర్యాలతో సంతోషంగా ఉండాలని మనస్ఫూర్తిగా కోరుకుంటున్నాను.
            </div>
        </div>
    </div>

    <script>
        function openCurtains() {
            document.getElementById('curtain-wrapper').classList.add('open');
            setTimeout(() => {
                goToSlide(2);
            }, 2000); // Gives full time to curtain animation sweep
        }

        function goToSlide(slideNumber) {
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
            });
            document.getElementById('slide' + slideNumber).classList.add('active');

            // Fire up the music stream on slide 3
            if (slideNumber === 3) {
                const music = document.getElementById('birthday-music');
                music.play().catch(e => console.log("Audio waiting for user click interaction."));
            }
        }
    </script>
</body>
</html>
