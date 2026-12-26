<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#29272a">

<title>Our Little World</title>

<style>

@import url('https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;500;600;700&display=swap');

:root {

  --gold: #c6a96b;

  --gold-light: #e5d4ad;

  --burgundy: #511b2b;

  --dark: #29272a;

  --gray: #aaa6a5;

  --cream: #eee6d9;

}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {

  margin: 0;

  background: var(--dark);

  color: var(--cream);

  font-family: 'Cairo', sans-serif;

}

button { font: inherit; cursor: pointer; }

.hero {

  min-height: 95vh;

  display: flex;

  flex-direction: column;

  align-items: center;

  justify-content: center;

  text-align: center;

  padding: 45px 22px;

  position: relative;

  overflow: hidden;

}

.hero::before {

  content: "";

  position: absolute;

  width: 300px;

  height: 300px;

  border: 1px solid rgba(198,169,107,.12);

  border-radius: 50%;

  box-shadow: 0 0 0 35px rgba(198,169,107,.025),

              0 0 0 70px rgba(198,169,107,.02);

}

.eyebrow {

  color: var(--gold);

  letter-spacing: 4px;

  font-size: 11px;

  direction: ltr;

}

.hero h1 {

  font-family: 'Amiri', serif;

  color: var(--gold-light);

  font-size: clamp(38px, 9vw, 65px);

  font-weight: 400;

  margin: 18px 0 8px;

}

.hero p {

  color: var(--gray);

  font-size: 13px;

  margin: 0;

}

.scroll-note {

  position: absolute;

  bottom: 28px;

  color: var(--gold);

  font-size: 11px;

}

.section {

  padding: 85px 22px;

  max-width: 680px;

  margin: auto;

  text-align: center;

}

.section-number {

  color: var(--gold);

  font-size: 10px;

  letter-spacing: 3px;

  direction: ltr;

}

.section h2 {

  font-family: 'Amiri', serif;

  font-size: 35px;

  font-weight: 400;

  color: var(--gold-light);

  margin: 10px 0;

}

.section-desc {

  color: var(--gray);

  font-size: 12px;

  margin-bottom: 35px;

}

/* Envelope */

.envelope-area {

  padding: 30px 0 20px;

  perspective: 1000px;

}

.envelope {

  position: relative;

  width: min(310px, 85vw);

  height: 190px;

  margin: auto;

  background: #e8ddca;

  border-radius: 5px;

  cursor: pointer;

  box-shadow: 0 18px 45px #0005;

  transition: transform .3s;

}

.envelope:hover { transform: translateY(-5px); }

.envelope::before {

  content: "";

  position: absolute;

  inset: 0;

  background: #d5c4aa;

  clip-path: polygon(0 0, 50% 58%, 100% 0);

  z-index: 3;

  transform-origin: top;

  transition: transform .7s;

}

.envelope.open::before {

  transform: rotateX(180deg);

  z-index: 0;

}

.envelope::after {

  content: "";

  position: absolute;

  inset: 0;

  background: #f0e6d5;

  clip-path: polygon(0 100%, 50% 45%, 100% 100%);

  z-index: 2;

}

.letter-peek {

  position: absolute;

  background: #fffaf0;

  width: 85%;

  height: 145px;

  left: 7.5%;

  top: 12px;

  display: flex;

  justify-content: center;

  align-items: flex-start;

  padding-top: 18px;

  color: var(--burgundy);

  font-family: 'Amiri', serif;

  font-size: 21px;

  transition: transform .8s;

  z-index: 1;

}

.envelope.open .letter-peek {

  transform: translateY(-100px);

}

.seal {

  position: absolute;

  z-index: 4;

  top: 75px;

  left: calc(50% - 22px);

  width: 44px;

  height: 44px;

  border-radius: 50%;

  background: var(--burgundy);

  color: var(--gold-light);

  display: grid;

  place-items: center;

  font-family: serif;

  font-size: 20px;

}

.open-hint {

  color: var(--gold);

  font-size: 12px;

  margin-top: 28px;

}

/* Buttons */

.gold-button {

  background: var(--gold);

  color: var(--dark);

  border: none;

  border-radius: 3px;

  padding: 11px 27px;

  font-size: 12px;

  transition: .2s;

}

.gold-button:hover {

  background: var(--gold-light);

  transform: translateY(-2px);

}

/* Game */

.game-card {

  border: 1px solid #766343;

  padding: 30px 20px;

  max-width: 430px;

  margin: auto;

  background: #302c2d;

}

.question {

  font-family: 'Amiri', serif;

  font-size: 23px;

  color: var(--gold-light);

  margin: 5px 0 20px;

}

.choices {

  display: grid;

  gap: 10px;

}

.choice {

  padding: 13px;

  background: transparent;

  color: var(--cream);

  border: 1px solid #625b55;

  font-size: 12px;

  transition: .2s;

}

.choice:hover {

  border-color: var(--gold);

  color: var(--gold);

}

.game-result {

  color: var(--gold-light);

  font-size: 13px;

  margin-top: 20px;

  min-height: 25px;

}

/* Music */

.music-section {

  background: #242225;

  max-width: none;

}

.record {

  width: 220px;

  height: 220px;

  border-radius: 50%;

  margin: 30px auto;

  background:

    repeating-radial-gradient(

      circle,

      #171719 0px,

      #252426 2px,

      #171719 4px,

      #252426 5px

    );

  display: grid;

  place-items: center;

  box-shadow: 0 12px 35px #0008;

  animation: spin 5s linear infinite;

  animation-play-state: paused;

}

.record.playing { animation-play-state: running; }

.record-center {

  width: 75px;

  height: 75px;

  border-radius: 50%;

  background: var(--burgundy);

  border: 3px solid var(--gold);

  display: grid;

  place-items: center;

  color: var(--gold-light);

  font-family: 'Amiri', serif;

  font-size: 19px;

}

@keyframes spin {

  to { transform: rotate(360deg); }

}

.song-title {

  color: var(--gold-light);

  font-family: 'Amiri', serif;

  font-size: 22px;

}

.song-note {

  color: var(--gray);

  font-size: 11px;

  margin: 8px 0 22px;

}

/* Prayer */

.prayer-card {

  background: #eee6d9;

  color: var(--burgundy);

  padding: 40px 23px;

  max-width: 450px;

  margin: auto;

  border: 1px solid var(--gold);

  box-shadow: 0 15px 40px #0004;

}

.prayer-card .prayer-title {

  font-family: 'Amiri', serif;

  font-size: 28px;

  margin: 0 0 18px;

}

.prayer-text {

  font-family: 'Amiri', serif;

  font-size: 20px;

  line-height: 2.1;

}

.footer {

  padding: 45px 20px;

  text-align: center;

  color: var(--gold);

  font-family: 'Amiri', serif;

  font-size: 17px;

}

/* Letter window */

.modal {

  display: none;

  position: fixed;

  inset: 0;

  z-index: 20;

  background: #151416eF;

  padding: 20px;

  align-items: center;

  justify-content: center;

}

.modal.show { display: flex; }

.letter-paper {

  background: #eee6d9;

  color: #49353a;

  width: min(450px, 100%);

  max-height: 85vh;

  overflow-y: auto;

  padding: 35px 25px;

  position: relative;

  border: 1px solid var(--gold);

  text-align: center;

}

.letter-paper h3 {

  font-family: 'Amiri', serif;

  font-size: 30px;

  font-weight: 400;

  color: var(--burgundy);

}

.letter-paper p {

  white-space: pre-line;

  font-family: 'Amiri', serif;

  font-size: 19px;

  line-height: 2.1;

}

.close-button {

  background: var(--burgundy);

  color: white;

  border: none;

  padding: 9px 25px;

  margin-top: 15px;

}

hr {

  border: none;

  border-top: 1px solid #806e53;

  width: 45px;

  margin: 25px auto;

}

@media (max-width: 400px) {

  .section { padding: 65px 17px; }

  .record { width: 190px; height: 190px; }

}

</style>

</head>

<body>

<!-- INTRO -->

<header class="hero">

  <span class="eyebrow">A LITTLE GIFT FOR YOU</span>

  <h1>عالم صغير لك</h1>

  <p>بعض الأشياء لا تكفيها الكلمات وحدها</p>

  <span class="scroll-note">انزل واكتشف ما ينتظرك ↓</span>

</header>

<!-- LETTER -->

<section class="section">

  <span class="section-number">01 — THE LETTER</span>

  <h2>رسالة لك</h2>

  <p class="section-desc">هناك كلام ينتظر أن تقرأه</p>

  <div class="envelope-area">

    <div class="envelope" id="envelope" onclick="openLetter()">

      <div class="letter-peek">إليك...</div>

      <div class="seal">♥</div>

    </div>

    <p class="open-hint">اضغط على الظرف لفتح الرسالة</p>

  </div>

</section>

<!-- GAME -->

<section class="section">

  <span class="section-number">02 — A LITTLE GAME</span>

  <h2>اختبار صغير</h2>

  <p class="section-desc">خلنا نشوف اختياراتك</p>

  <div class="game-card">

    <p class="question" id="question">لو اخترت لحظة هادئة، وش تختار؟</p>

    <div class="choices" id="choices">

      <button class="choice" onclick="answer(0)">جلسة تحت النجوم</button>

      <button class="choice" onclick="answer(1)">قهوة وحديث طويل</button>

      <button class="choice" onclick="answer(2)">مكان هادئ بعيد عن العالم</button>

    </div>

    <p class="game-result" id="result"></p>

  </div>

</section>

<!-- MUSIC -->

<section class="section music-section">

  <span class="section-number">03 — OUR SONG</span>

  <h2>اضغط واستمع</h2>

  <p class="section-desc">تركت لك شيئاً لتسمعه</p>

  <div class="record" id="record">

    <div class="record-center">♥</div>

  </div>

  <div class="song-title">أغنية أهديها لك</div>

  <p class="song-note">هناك لحن اخترته ليكون جزءاً من هذه الهدية</p>

  <button class="gold-button" id="playButton" onclick="toggleMusic()">

    ▶ تشغيل

  </button>

  <audio id="music" src="audio/song.mp3" preload="none"></audio>

</section>

<!-- PRAYER -->

<section class="section">

  <span class="section-number">04 — A PRAYER</span>

  <h2>دعوة من القلب</h2>

  <p class="section-desc">وأخيراً، شيء أتمنى لك دائماً</p>

  <div class="prayer-card">

    <p class="prayer-title">اللهم إني أستودعك...</p>

    <hr>

    <p class="prayer-text">

      اللهم احفظه بعينك التي لا تنام،

      ووفقه في حياته،

      واكتب له الخير أينما كان،

      وارزقه راحة القلب وسعادة لا تنقطع،

      واجعل أيامه مليئة بالخير والبركة.

    </p>

    <hr>

    <p class="prayer-title">آمين</p>

  </div>

</section>

<footer class="footer">

  صُنعت هذه الهدية بكل عناية ♥

</footer>

<!-- LETTER POPUP -->

<div class="modal" id="letterModal">

  <div class="letter-paper">

    <span class="section-number">A LETTER FOR YOU</span>

    <h3>إلى شخص عزيز</h3>

    <hr>

    <p>

هذه مساحة رسالتك الخاصة.

هنا سنضع كلامك الحقيقي،

بالطريقة التي تحبين أن يصل بها إليه.

كل كلمة تختارينها

ستكون جزءاً من هذه الهدية.

    </p>

    <button class="close-button" onclick="closeLetter()">إغلاق الرسالة</button>

  </div>

</div>

<script>

function openLetter() {

  document.getElementById('envelope').classList.add('open');

  setTimeout(() => {

    document.getElementById('letterModal').classList.add('show');

  }, 650);

}

function closeLetter() {

  document.getElementById('letterModal').classList.remove('show');

  document.getElementById('envelope').classList.remove('open');

}

const questions = [

  {

    text: "لو اخترت لحظة هادئة، وش تختار؟",

    choices: ["جلسة تحت النجوم", "قهوة وحديث طويل", "مكان هادئ بعيد عن العالم"],

    result: "بعض اللحظات البسيطة تصير أجمل الذكريات."

  },

  {

    text: "لو وصلك شيء غير متوقع، وش تفضل؟",

    choices: ["رسالة مكتوبة", "أغنية لها معنى", "مفاجأة ما توقعتها"],

    result: "وأحياناً أجمل الهدايا هي اللي تجي من القلب."

  }

];

let currentQuestion = 0;

function answer(index) {

  document.getElementById('result').textContent =

    questions[currentQuestion].result;

  if (currentQuestion === 0) {

    currentQuestion = 1;

    setTimeout(() => {

      document.getElementById('question').textContent =

        questions[1].text;

      document.getElementById('choices').innerHTML =

        questions[1].choices.map((choice, i) =>

          `<button class="choice" onclick="answer(${i})">${choice}</button>`

        ).join('');

      document.getElementById('result').textContent = '';

    }, 1400);

  } else {

    document.getElementById('choices').innerHTML =

      '<p style="color:#c6a96b">شكراً لأنك شاركتني هذه اللحظة ♥</p>';

    document.getElementById('result').textContent =

      questions[1].result;

  }

}

async function toggleMusic() {

  const music = document.getElementById('music');

  const record = document.getElementById('record');

  const button = document.getElementById('playButton');

  if (music.paused) {

    try {

      await music.play();

      record.classList.add('playing');

      button.textContent = 'Ⅱ إيقاف';

    } catch (error) {

      alert('أضف ملف الأغنية أولاً داخل مجلد audio باسم song.mp3');

    }

  } else {

    music.pause();

    record.classList.remove('playing');

    button.textContent = '▶ تشغيل';

  }

}

document.getElementById('music').addEventListener('ended', () => {

  document.getElementById('record').classList.remove('playing');

  document.getElementById('playButton').textContent = '▶ تشغيل';

});

</script>

</body>

</html>
