# brokenwing
Broken Wing Novel Website
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="الموقع الرسمي لرواية صاحبة الجناح المكسور للكاتبة لافانيا جرجس">
    <title>صاحبة الجناح المكسور | لافانيا جرجس</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header class="header">
    <a href="#home" class="logo">صاحبة الجناح المكسور</a>

    <button class="menu-toggle" id="menuToggle">☰</button>

    <nav class="nav" id="mainNav">
        <a href="#home">الرئيسية</a>
        <a href="#about">عن الرواية</a>
        <a href="#characters">الشخصيات</a>
        <a href="#quotes">اقتباسات</a>
        <a href="#news">الأخبار</a>
        <a href="#contact">تواصل معنا</a>
    </nav>
</header>

<main>

    <!-- HOME -->
    <section class="hero" id="home">

        <div class="hero-content">
            <p class="eyebrow">A STORY OF LOVE, PAIN & HOPE</p>

            <h1>صاحبة الجناح<br>المكسور</h1>

            <div class="gold-line"></div>

            <p class="hero-description">
                بعض الجروح لا تظهر على الجسد...
                وبعض الأجنحة تحاول التحليق رغم انكسارها.
            </p>

            <a href="#about" class="main-button">اكتشفي الحكاية</a>

            <p class="author-name">رواية للكاتبة لاڤانيا جرجس</p>
        </div>

        <div class="hero-image">
            <img src="/IMG_20261223_105453.jpg" alt="غلاف الرواية">
        </div>

    </section>

    <!-- ABOUT -->
    <section class="section about" id="about">

        <p class="eyebrow">THE STORY</p>
        <h2>عن الرواية</h2>
        <div class="gold-line"></div>

        <p class="about-text">
            صاحبة الجناح المكسور...
            حكاية عن الألم والحب والأمل،
            وعن معارك قد لا يراها أحد،
            وأجنحة تحاول أن تجد طريقها إلى النور.
        </p>

        <p class="about-note">
            لكل حكاية جانب لا يعرفه أحد...
        </p>

    </section>

    <!-- CHARACTERS -->
    <section class="section characters" id="characters">

        <p class="eyebrow">THE PEOPLE BEHIND THE STORY</p>

        <h2>وجوه من الحكاية</h2>

        <div class="gold-line"></div>

        <p class="characters-intro">
            لكل شخص حكاية... لكن ليس كل ما نراه هو الحقيقة.
            اضغطي على الشخصية لتكتشفي المزيد.
        </p>

        <div class="characters-grid">

            <button class="character-card"
                data-name="ليندا"
                data-description="هي صاحبة الحكاية... تحمل داخلها عالمًا لا يعرفه الكثيرون. خلف هدوئها تفاصيل لم تُحكَ بعد، وجناح يحاول أن يجد طريقه من جديد."
                data-image="assets/linda.jpg">

                <img src="/file_000000006854820ab6b10e1b4c1a8a6e.png" alt="ليندا"
                     onerror="this.style.display='none'">
                <span class="character-number">01</span>
                <h3>ليندا</h3>
                <p>الحكاية تبدأ من هنا...</p>
                <span class="discover">اكتشفي شخصيتها ←</span>
            </button>

            <button class="character-card"
                data-name="جيسون"
                data-description="هناك أشخاص لا يحتاجون إلى الكثير من الكلمات ليُثبتوا وجودهم. لكن ماذا يحدث حين يصبح القرب اختبارًا لا يستطيع الجميع تحمله؟"
                data-image="assets/jason.jpg">

                <img src="/file_00000000a03c82108715e9210cf7b2db.png" alt="جيسون"
                     onerror="this.style.display='none'">
                <span class="character-number">02</span>
                <h3>جيسون</h3>
                <p>بعض الروابط لا تُفسَّر...</p>
                <span class="discover">اكتشفي شخصيته ←</span>
            </button>

            <button class="character-card"
                data-name="كيندا"
                data-description="في عالم الكبار المليء بالتفاصيل، هناك قلب صغير يرى الأشياء بطريقته الخاصة. فهل تكون البراءة قادرة على فهم ما لا يفهمه الآخرون؟"
                data-image="assets/kinda.jpg">

                <img src="/file_00000000e5ec8210a5d7a7b8e9d06483.png" alt="كيندا"
                     onerror="this.style.display='none'">
                <span class="character-number">03</span>
                <h3>كيندا</h3>
                <p>قلب صغير وسط حكاية كبيرة...</p>
                <span class="discover">اكتشفي شخصيتها ←</span>
            </button>

            <button class="character-card"
                data-name="فريد"
                data-description="ليس كل من يقف بجانبك يتحدث كثيرًا. أحيانًا يكون الوجود وحده كافيًا ليكشف معدن صاحبه."
                data-image="assets/farid.jpg">

                <img src="/file_00000000da24821087149b7e25cb6267.png" alt="فريد"
                     onerror="this.style.display='none'">
                <span class="character-number">04</span>
                <h3>فريد</h3>
                <p>الصديق الذي يظهر وقت الحاجة...</p>
                <span class="discover">اكتشفي شخصيته ←</span>
            </button>

            <button class="character-card"
                data-name="ملك"
                data-description="صديقة من أقرب الدوائر... لكن خلف كل علاقة تفاصيل لا تظهر من النظرة الأولى."
                data-image="assets/malak.jpg">

                <img src="/file_00000000f74081f59715ba7ddd865f0b.png" alt="ملك"
                     onerror="this.style.display='none'">
                <span class="character-number">05</span>
                <h3>ملك</h3>
                <p>بعض الأسرار تسكن بين الأصدقاء...</p>
                <span class="discover">اكتشفي شخصيتها ←</span>
            </button>

            <button class="character-card"
                data-name="نغم"
                data-description="قد لا تكون الأكثر كلامًا، لكنها تلاحظ ما يمر دون أن ينتبه إليه أحد. للصمت أحيانًا حكاية أخرى."
                data-image="assets/nagham.jpg">

                <img src="/file_000000009c7881f5ae324a83158b6029.png" alt="نغم"
                     onerror="this.style.display='none'">
                <span class="character-number">06</span>
                <h3>نغم</h3>
                <p>الصمت لا يعني الغياب...</p>
                <span class="discover">اكتشفي شخصيتها ←</span>
            </button>

            <button class="character-card"
                data-name="جاستن"
                data-description="بعض الوجوه تعود من الماضي، ومعها أسئلة ظن الجميع أنها انتهت. لكن هل يعود كل شيء كما كان؟"
                data-image="assets/justin.jpg">

                <img src="/file_00000000274081f5a3c4dbdfdabb013c.png" alt="جاستن"
                     onerror="this.style.display='none'">
                <span class="character-number">07</span>
                <h3>جاستن</h3>
                <p>للماضي طرقته الخاصة...</p>
                <span class="discover">اكتشفي شخصيته ←</span>
            </button>

            <button class="character-card"
                data-name="الأب والأم"
                data-description="داخل كل بيت حكايات لا يعرفها من يقف خارجه. وبين وجهين مختلفين، تتشكل تفاصيل كثيرة من عالم هذه الأسرة."
                data-image="assets/parents.jpg">

                <img src="/Screenshot_2026-12-23-11-56-01-572_com.miui.gallery.jpg" alt="الأب والأم"
                     onerror="this.style.display='none'">
                <span class="character-number">08</span>
                <h3>الأب والأم</h3>
                <p>كل حكاية لها جذور...</p>
                <span class="discover">اكتشفي حكايتهما ←</span>
            </button>

        </div>

    </section>

    <!-- CHARACTER POPUP -->
    <div class="character-modal" id="characterModal">

        <div class="modal-content">

            <button class="modal-close" id="modalClose">✕</button>

            <img id="modalImage" src="" alt="صورة الشخصية">

            <p class="eyebrow">A FACE IN THE STORY</p>

            <h2 id="modalName"></h2>

            <div class="gold-line"></div>

            <p id="modalDescription"></p>

        </div>

    </div>

    <!-- QUOTES -->
    <section class="section quotes" id="quotes">

        <p class="eyebrow">WORDS FROM THE STORY</p>
        <h2>من عالم الرواية</h2>
        <div class="gold-line"></div>

        <div class="quote-box">
            <span class="quote-mark">“</span>
            <p>قريبًا... نشارككم كلمات من بين صفحات الرواية.</p>
            <span class="quote-mark">”</span>
        </div>

    </section>

    <!-- NEWS -->
    <section class="section news" id="news">

        <p class="eyebrow">LATEST UPDATES</p>
        <h2>أخبار الرواية</h2>
        <div class="gold-line"></div>

        <div class="news-card">
            <span class="news-label">COMING SOON</span>
            <h3>معرض القاهرة الدولي للكتاب 2027</h3>
            <p>
                تابعوا آخر أخبار الرواية وتفاصيل تواجدها
                وكل جديد من خلال صفحاتنا الرسمية.
            </p>
        </div>

    </section>

    <!-- CONTACT -->
    <section class="section contact" id="contact">

        <p class="eyebrow">STAY CONNECTED</p>
        <h2>كونوا جزءًا من الحكاية</h2>
        <div class="gold-line"></div>

        <p>تابعوا أخبار صاحبة الجناح المكسور.</p>

        <div class="social-links">

            <a href="https://www.instagram.com/brokenwing.novel/"
               target="_blank" rel="noopener noreferrer">
                Instagram
            </a>

            <a href="#" class="facebook-link">
                Facebook - قريبًا
            </a>

        </div>

        <p class="instagram-name">@brokenwing.novel</p>

    </section>

</main>

<footer class="footer">

    <p>صاحبة الجناح المكسور 🦋</p>
    <p>رواية للكاتبة لافانيا جرجس</p>
    <p>© <span id="currentYear"></span> جميع الحقوق محفوظة</p>

</footer>

<script src="script.js"></script>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    background: #0b0b0b;
    color: #eee8dc;
    font-family: Tahoma, Arial, sans-serif;
    line-height: 1.9;
    overflow-x: hidden;
}

a {
    text-decoration: none;
}

button {
    font-family: inherit;
}

/* HEADER */

.header {
    min-height: 75px;
    padding: 15px 7%;
    background: #080808;
    border-bottom: 1px solid #403522;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 1000;
    gap: 20px;
}

.logo {
    color: #d4b77d;
    font-size: 18px;
    font-weight: bold;
}

.nav {
    display: flex;
    gap: 22px;
}

.nav a {
    color: #d8d0c2;
    font-size: 13px;
    transition: .3s;
}

.nav a:hover {
    color: #d4b77d;
}

.menu-toggle {
    display: none;
    color: #d4b77d;
    background: transparent;
    border: 1px solid #806b46;
    padding: 5px 12px;
    font-size: 23px;
}

/* COMMON */

section {
    padding: 90px 8%;
    text-align: center;
}

.eyebrow {
    color: #b99a60;
    font-size: 11px;
    letter-spacing: 4px;
    margin-bottom: 15px;
    direction: ltr;
}

h2 {
    color: #e8d7b6;
    font-size: 32px;
}

.gold-line {
    width: 65px;
    height: 1px;
    background: #b99a60;
    margin: 22px auto 30px;
}

/* HERO */

.hero {
    min-height: 650px;
    padding: 75px 9%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 85px;
    background: radial-gradient(
        ellipse at 75% 50%,
        #30271b,
        #17130f 40%,
        #090909 80%
    );
}

.hero-content {
    max-width: 520px;
    text-align: right;
}

.hero h1 {
    color: #f0e5d0;
    font-size: clamp(38px, 6vw, 65px);
    line-height: 1.5;
}

.hero .gold-line {
    margin: 20px 0;
}

.hero-description {
    color: #c5bbaa;
    font-size: 17px;
    margin-bottom: 30px;
}

.main-button {
    display: inline-block;
    color: #e3c991;
    border: 1px solid #b99a60;
    padding: 10px 30px;
    transition: .3s;
}

.main-button:hover {
    background: #b99a60;
    color: #111;
}

.author-name {
    color: #8d806b;
    font-size: 13px;
    margin-top: 25px;
}

.hero-image {
    width: 280px;
    flex-shrink: 0;
}

.hero-image img {
    width: 100%;
    display: block;
    border: 1px solid #9b7d4d;
    box-shadow: 0 20px 60px #000;
}

/* ABOUT */

.about,
.news {
    background: #11100e;
}

.about-text {
    max-width: 700px;
    margin: auto;
    color: #d0c6b7;
    font-size: 19px;
    line-height: 2.3;
}

.about-note {
    color: #b99a60;
    margin-top: 30px;
}

/* CHARACTERS */

.characters {
    background: #0c0c0c;
}

.characters-intro {
    max-width: 650px;
    margin: 0 auto 35px;
    color: #bdb2a1;
}

.characters-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 20px;
    max-width: 1100px;
    margin: auto;
}

.character-card {
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    min-width: 0;
    padding: 0 0 22px;
    background: linear-gradient(145deg, #211e19, #101010);
    border: 1px solid #51432d;
    color: #eee8dc;
    cursor: pointer;
    transition: .4s;
}

.character-card:hover {
    transform: translateY(-7px);
    border-color: #c5a66b;
    box-shadow: 0 12px 30px #000;
}

.character-card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    object-position: center top;
    display: block;
    background: linear-gradient(145deg, #30271b, #090909);
    border-bottom: 1px solid #51432d;
    transition: .4s;
}

.character-card:hover img {
    transform: scale(1.03);
}

.character-number {
    color: #9a8052;
    font-size: 12px;
    letter-spacing: 3px;
    margin-top: 15px;
    direction: ltr;
}

.character-card h3 {
    color: #d6b879;
    font-size: 23px;
    margin: 5px 0;
}

.character-card p {
    color: #c4bdb1;
    font-size: 13px;
    padding: 0 8px;
}

.discover {
    color: #b99a60;
    font-size: 12px;
    margin-top: 12px;
}

/* CHARACTER MODAL */

.character-modal {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 2000;
    background: rgba(0, 0, 0, .88);
    padding: 20px;
    justify-content: center;
    align-items: center;
    overflow-y: auto;
}

.character-modal.show {
    display: flex;
}

.modal-content {
    width: 100%;
    max-width: 430px;
    max-height: 90vh;
    overflow-y: auto;
    position: relative;
    padding: 25px;
    text-align: center;
    background: linear-gradient(145deg, #211c15, #0d0d0d);
    border: 1px solid #a98a55;
    box-shadow: 0 15px 60px #000;
    animation: modalAppear .35s ease;
}

.modal-content img {
    width: 190px;
    height: 220px;
    object-fit: cover;
    object-position: center top;
    border: 1px solid #a98a55;
    margin: 15px auto 20px;
    display: block;
}

.modal-content h2 {
    color: #d6b879;
    margin-bottom: 10px;
}

.modal-content #modalDescription {
    color: #d0c6b7;
    font-size: 15px;
    line-height: 2.2;
}

.modal-close {
    position: absolute;
    top: 10px;
    left: 12px;
    background: transparent;
    border: none;
    color: #d6b879;
    font-size: 25px;
    cursor: pointer;
}

@keyframes modalAppear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* QUOTES */

.quotes {
    background: radial-gradient(ellipse at center, #211c14, #0b0b0b 75%);
}

.quote-box {
    max-width: 700px;
    margin: 35px auto;
    padding: 35px;
    border-top: 1px solid #76603c;
    border-bottom: 1px solid #76603c;
}

.quote-box p {
    color: #e0d4bf;
    font-size: 21px;
}

.quote-mark {
    color: #b99a60;
    font-size: 35px;
}

/* NEWS */

.news-card {
    max-width: 650px;
    margin: 35px auto 0;
    padding: 35px 25px;
    border: 1px solid #655235;
    background: linear-gradient(145deg, #201b14, #101010);
}

.news-label {
    color: #c4a66c;
    font-size: 11px;
    letter-spacing: 3px;
}

.news-card h3 {
    color: #e8d7b6;
    font-size: 22px;
    margin: 15px 0;
}

.news-card p {
    color: #c4bdb1;
}

/* CONTACT */

.contact {
    background: #0b0b0b;
}

.contact > p:not(.eyebrow):not(.instagram-name) {
    color: #c4bdb1;
}

.social-links {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-top: 30px;
}

.social-links a {
    padding: 10px 25px;
    border: 1px solid #a98a55;
    color: #d6b879;
    transition: .3s;
}

.social-links a:hover {
    background: #b99a60;
    color: #111;
}

.instagram-name {
    color: #9e8964;
    margin-top: 22px;
    direction: ltr;
}

/* FOOTER */

.footer {
    padding: 30px 15px;
    text-align: center;
    background: #060606;
    border-top: 1px solid #302719;
    color: #c3b69f;
}

.footer p {
    margin: 5px 0;
}

/* ANIMATIONS */

.reveal {
    opacity: 0;
    transform: translateY(25px);
    transition: .8s;
}

.reveal.visible {
    opacity: 1;
    transform: translateY(0);
}

/* MOBILE */

@media (max-width: 900px) {

    .characters-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .hero {
        gap: 35px;
    }
}

@media (max-width: 700px) {

    .header {
        padding: 13px 5%;
    }

    .logo {
        font-size: 14px;
    }

    .menu-toggle {
        display: block;
    }

    .nav {
        display: none;
        position: absolute;
        top: 100%;
        right: 0;
        width: 100%;
        padding: 20px;
        background: #0b0b0b;
        flex-direction: column;
        gap: 15px;
    }

    .nav.open {
        display: flex;
    }

    .hero {
        flex-direction: column-reverse;
        padding: 60px 7%;
        gap: 35px;
    }

    .hero-content {
        text-align: center;
    }

    .hero .gold-line {
        margin: 20px auto;
    }

    .hero-image {
        width: 195px;
    }

    .hero h1 {
        font-size: 38px;
    }

    section {
        padding: 65px 6%;
    }

    h2 {
        font-size: 27px;
    }

    .character-card img {
        height: 210px;
    }

    .about-text {
        font-size: 16px;
    }
}

@media (max-width: 380px) {

    .characters-grid {
        grid-template-columns: 1fr;
    }

    .character-card img {
        height: 270px;
    }
}

/* Fix character modal images */
.modal-content img {
    display: block;
    width: 100%;
    max-width: 350px;
    height: auto;
    max-height: 65vh;
    object-fit: contain;
    margin: 15px auto;
}

.modal {
    overflow-y: auto;
}

.modal-content {
    max-height: 90vh;
    overflow-y: auto;
}

/* Make parents image bigger */
.character-card img {
    width: 100%;
    height: 320px;
    object-fit: cover;
}

.character-card:last-child img {
    object-position: center;
    
// ==============================

const menuToggle = document.getElementById("menuToggle");
const mainNav = document.getElementById("mainNav");

if (menuToggle && mainNav) {

    menuToggle.addEventListener("click", () => {

        mainNav.classList.toggle("open");

        menuToggle.textContent =
            mainNav.classList.contains("open") ? "✕" : "☰";

    });

    mainNav.querySelectorAll("a").forEach(link => {

        link.addEventListener("click", () => {

            mainNav.classList.remove("open");
            menuToggle.textContent = "☰";

        });

    });

}


// ==============================
// CHARACTER POPUP
// ==============================

const characterCards = document.querySelectorAll(".character-card");

const characterModal = document.getElementById("characterModal");
const modalClose = document.getElementById("modalClose");

const modalImage = document.getElementById("modalImage");
const modalName = document.getElementById("modalName");
const modalDescription = document.getElementById("modalDescription");


function openCharacter(card) {

    if (!characterModal || !modalImage ||
        !modalName || !modalDescription) {
        return;
    }

    const name = card.dataset.name || "";
    const description = card.dataset.description || "";

    // Get the same image displayed in the character card
    const cardImage = card.querySelector("img");

    modalName.textContent = name;
    modalDescription.textContent = description;

    if (cardImage) {

        modalImage.src = cardImage.src;
        modalImage.alt = name;

    }

    characterModal.classList.add("show");

    document.body.style.overflow = "hidden";

}


// CLOSE POPUP

function closeCharacter() {

    if (!characterModal) return;

    characterModal.classList.remove("show");

    document.body.style.overflow = "";

}


// OPEN WHEN CLICKING A CHARACTER

characterCards.forEach(card => {

    card.addEventListener("click", () => {

        openCharacter(card);

    });

});


// CLOSE BUTTON

if (modalClose) {

    modalClose.addEventListener("click", closeCharacter);

}


// CLOSE WHEN CLICKING OUTSIDE

if (characterModal) {

    characterModal.addEventListener("click", event => {

        if (event.target === characterModal) {

            closeCharacter();

        }

    });

}


// CLOSE WITH ESCAPE

document.addEventListener("keydown", event => {

    if (event.key === "Escape") {

        closeCharacter();

    }

});


// ==============================
// REVEAL ANIMATION
// ==============================

const revealElements = document.querySelectorAll(
    ".section, .character-card, .news-card, .quote-box"
);

if ("IntersectionObserver" in window) {

    const observer = new IntersectionObserver(entries => {

        entries.forEach(entry => {

            if (entry.isIntersecting) {

                entry.target.classList.add("visible");

                observer.unobserve(entry.target);

            }

        });

    }, {
        threshold: 0.12
    });

    revealElements.forEach(element => {

        element.classList.add("reveal");

        observer.observe(element);

    });

} else {

    revealElements.forEach(element => {

        element.classList.add("visible");

    });

}


// ==============================
// CURRENT YEAR
// ==============================

const yearElement = document.getElementById("currentYear");

if (yearElement) {

    yearElement.textContent = new Date().getFullYear();

}
