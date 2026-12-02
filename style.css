
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --night: #070718;
    --deep: #11102d;
    --purple: #8b5cf6;
    --violet: #c084fc;
    --gold: #f5d77a;
}

body {
    min-height: 100vh;
    overflow: hidden;

    font-family:
        Georgia,
        "Times New Roman",
        serif;

    color: white;

    background:
        radial-gradient(
            circle at 50% 20%,
            #292052 0%,
            transparent 35%
        ),
        linear-gradient(
            180deg,
            #09091d 0%,
            #11102d 55%,
            #05050d 100%
        );
}


/* =========================
   SKY
========================= */

.sky {
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden;
}


/* =========================
   STARS
========================= */

.stars {
    position: absolute;
    inset: 0;

    background-image:
        radial-gradient(circle, white 1px, transparent 1px),
        radial-gradient(circle, rgba(255,255,255,.8) 1px, transparent 1px),
        radial-gradient(circle, rgba(192,132,252,.7) 1px, transparent 1px);

    background-size:
        90px 90px,
        140px 140px,
        210px 210px;

    background-position:
        10px 20px,
        40px 80px,
        100px 40px;

    opacity: .7;

    animation: starsMove 18s linear infinite;
}

@keyframes starsMove {
    from {
        transform: translateY(0);
    }

    to {
        transform: translateY(90px);
    }
}


/* =========================
   MOON
========================= */

.moon {
    position: absolute;
    top: 10%;
    right: 13%;

    width: 145px;
    height: 145px;

    border-radius: 50%;

    background:
        radial-gradient(
            circle at 35% 35%,
            #fffde8,
            #f5d77a 70%
        );

    box-shadow:
        0 0 30px rgba(245,215,122,.45),
        0 0 90px rgba(245,215,122,.2);
}

.moon::before,
.moon::after {
    content: "";
    position: absolute;
    border-radius: 50%;
    background: rgba(150,120,50,.12);
}

.moon::before {
    width: 25px;
    height: 25px;
    left: 30px;
    top: 35px;
}

.moon::after {
    width: 18px;
    height: 18px;
    right: 30px;
    bottom: 35px;
}


/* =========================
   MAGIC PARTICLES
========================= */

.magic {
    position: absolute;

    width: 6px;
    height: 6px;

    border-radius: 50%;

    background: var(--violet);

    box-shadow: 0 0 15px var(--violet);

    animation: float 5s ease-in-out infinite;
}

.magic-1 {
    left: 15%;
    top: 35%;
}

.magic-2 {
    left: 25%;
    top: 62%;
    animation-delay: 1s;
}

.magic-3 {
    right: 25%;
    top: 42%;
    animation-delay: 2s;
}

.magic-4 {
    right: 15%;
    top: 68%;
    animation-delay: 3s;
}

@keyframes float {
    0%, 100% {
        transform: translateY(0) scale(1);
        opacity: .3;
    }

    50% {
        transform: translateY(-30px) scale(1.7);
        opacity: 1;
    }
}


/* =========================
   CONTENT
========================= */

.content {
    position: relative;
    z-index: 5;

    height: 100%;

    display: flex;
    align-items: center;
    justify-content: center;

    text-align: center;

    padding-bottom: 100px;
}

.panel {
    width: min(700px, 90%);
}


/* =========================
   RUNE
========================= */

.rune {
    margin-bottom: 15px;
    font-size: 18px;
    letter-spacing: 8px;
    color: var(--gold);
    opacity: .8;
}


/* =========================
   404
========================= */

.error {
    font-size: clamp(110px, 20vw, 220px);
    line-height: .8;
    font-weight: 900;
    letter-spacing: -15px;

    color: transparent;

    background:
        linear-gradient(
            180deg,
            #fff7c2,
            #f5d77a 35%,
            #a66cff 75%,
            #5b21b6
        );

    -webkit-background-clip: text;
    background-clip: text;

    text-shadow: 0 0 25px rgba(192,132,252,.3);

    animation: glow 3s ease-in-out infinite;
}

@keyframes glow {
    0%, 100% {
        filter: drop-shadow(0 0 5px rgba(192,132,252,.2));
    }

    50% {
        filter: drop-shadow(0 0 25px rgba(192,132,252,.55));
    }
}


/* =========================
   TEXT
========================= */

h1 {
    margin-top: 35px;

    font-size: clamp(26px, 5vw, 46px);

    color: #fff9dc;
}

.description {
    max-width: 570px;

    margin: 18px auto 30px;
    padding: 0 10px;

    line-height: 1.8;

    color: #c9c4dd;
    font-size: 17px;
}


/* =========================
   BUTTON
========================= */

.portal {
    display: inline-flex;
    align-items: center;
    gap: 10px;

    padding: 14px 27px;

    border: 1px solid rgba(245,215,122,.5);
    border-radius: 50px;

    color: #fff7d0;
    background: rgba(255,255,255,.06);

    backdrop-filter: blur(8px);

    font-family: inherit;
    font-size: 16px;

    cursor: pointer;
    transition: .3s ease;
}

.portal:hover {
    transform: translateY(-4px);

    background: rgba(245,215,122,.12);

    box-shadow: 0 0 30px rgba(245,215,122,.18);
}


/* =========================
   CASTLE
========================= */

.castle {
    position: absolute;
    z-index: 2;

    bottom: 0;
    left: 50%;

    transform: translateX(-50%);

    width: 430px;
    height: 230px;

    background: #090914;

    clip-path:
        polygon(
            0 100%,
            0 50%,
            12% 50%,
            12% 30%,
            22% 30%,
            22% 48%,
            31% 48%,
            31% 18%,
            43% 18%,
            43% 42%,
            57% 42%,
            57% 18%,
            69% 18%,
            69% 48%,
            78% 48%,
            78% 30%,
            88% 30%,
            88% 50%,
            100% 50%,
            100% 100%
        );

    filter: drop-shadow(0 -5px 20px rgba(139,92,246,.15));
}

.castle::after {
    content: "";

    position: absolute;

    left: 46%;
    bottom: 0;

    width: 8%;
    height: 28%;

    background: #020207;

    border-radius: 50% 50% 0 0;
}


/* =========================
   FOG
========================= */

.fog {
    position: absolute;

    z-index: 3;

    bottom: -30px;
    left: -10%;

    width: 120%;
    height: 160px;

    background:
        radial-gradient(
            ellipse at center,
            rgba(150,130,190,.25),
            transparent 65%
        );

    filter: blur(15px);

    animation: fogMove 8s ease-in-out infinite alternate;
}

@keyframes fogMove {
    from {
        transform: translateX(-3%);
    }

    to {
        transform: translateX(3%);
    }
}


/* =========================
   FOOTER HINT
========================= */

.hint {
    position: absolute;

    bottom: 72px;
    left: 50%;

    transform: translateX(-50%);

    z-index: 10;

    color: rgba(255,255,255,.45);

    font-size: 12px;
    letter-spacing: 2px;

    white-space: nowrap;
}


/* =========================
   REALM FOOTER
========================= */

.realm-footer {
    position: absolute;

    bottom: 0;
    left: 0;

    width: 100%;

    z-index: 15;

    padding: 16px 5%;

    background: rgba(5, 5, 17, 0.65);

    border-top: 1px solid rgba(245, 215, 122, 0.2);

    display: flex;
    justify-content: space-between;
    align-items: center;

    gap: 15px;

    font-family: Arial, sans-serif;
    font-size: 10px;
    letter-spacing: 1px;
}

.realm-footer .footer-copy {
    color: rgba(201, 196, 221, 0.55);
}

.realm-footer .footer-credit {
    color: #a99b78;
}

.realm-footer .footer-credit span {
    color: #f5d77a;
    font-weight: bold;
}

.realm-footer a {
    color: #c8b6ed;

    text-decoration: none;
    letter-spacing: 1px;

    transition: color .3s ease;
}

.realm-footer a:hover {
    color: #ffffff;
}

.realm-footer .footer-brands {
    display: flex;
    align-items: center;
    gap: 10px;
}

.realm-footer .footer-brands span {
    color: #f5d77a;
}

.realm-footer .footer-brands a:first-child {
    color: #f5d77a;
    font-weight: bold;
}


/* =========================
   RESPONSIVE
========================= */

@media (max-width: 650px) {

    .realm-footer {
        flex-wrap: wrap;
        justify-content: center;
        text-align: center;

        padding: 13px 8px;
        gap: 10px 16px;
    }

    .footer-copy {
        width: 100%;
    }

    .hint {
        bottom: 100px;
        font-size: 9px;
        letter-spacing: 1px;
    }

}

@media (max-width: 600px) {

    .moon {
        width: 90px;
        height: 90px;
        right: 8%;
    }

    .castle {
        width: 300px;
        height: 170px;
    }

    .description {
        font-size: 15px;
    }

}
