<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>CLB Ngoại Khóa</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <div class="banner">
    <h2>CLB Ngoại Khóa Trường THPT Nguyễn Bỉnh Khiêm</h2>
  </div>

  <section class="slogan">
    <div class="row">
        <div class="block_3" onclick="showIntro('active')">
            <div class="icon-box">⚡</div>
            <h3>Năng động</h3>
            <p>Hoạt động năng nổ và hiệu quả</p>
            <div id="intro-active" class="intro-text">
                Chúng mình luôn đi đầu trong các phong trào, giúp bạn rèn luyện sự tự tin và khả năng thích nghi nhanh chóng!
            </div>
        </div>

        <div class="block_3" onclick="showIntro('passion')">
            <div class="icon-box">🔥</div>
            <h3>Đam mê</h3>
            <p>Cháy hết mình trong các cuộc chơi</p>
            <div id="intro-passion" class="intro-text">
                Nơi hội tụ những trái tim nhiệt huyết, cùng nhau theo đuổi sở thích và biến ước mơ thành hiện thực.
            </div>
        </div>

        <div class="block_3" onclick="showIntro('shine')">
            <div class="icon-box">🌟</div>
            <h3>Toả sáng</h3>
            <p>Giành những giải thưởng cao nhất</p>
            <div id="intro-shine" class="intro-text">
                Khám phá tài năng tiềm ẩn của bản thân và cùng nhau gặt hái những thành tích rực rỡ nhất!
            </div>
        </div>
    </div>
</section>
    </div>
</div>
</header>
<div class="content">
  <div class="content-row">
    <div class="content-item">
      <img src="hinh-nen-vo-tri-1.jpg" alt="CLB thể thao" style="width:100%; border-radius: 8px;">
      <p>CLB Thể thao</p>
    </div>
    <div class="content-item">
      <img src="hinh-nen-vo-tri-1.jpg" alt="CLB nghệ thuật" style="width:100%; border-radius: 8px;">
      <p>CLB Nghệ thuật</p>
    </div>
  </div>
</div>
<section class="content">
    <div class="row">
        <div class="block_2">
            <a href="the-thao.html" class="club-card">
                <div class="club-icon">⚽</div>
                <h3>CLB Thể thao</h3>
                <p>Bóng đá, cầu lông, bóng rổ... nơi rèn luyện sức khỏe và ý chí.</p>
            </a>
        </div>

        <div class="block_2">
            <a href="nghe-thuat.html" class="club-card">
                <div class="club-icon">🎨</div>
                <h3>CLB Nghệ thuật</h3>
                <p>Âm nhạc, hội họa, nhảy hiện đại... nơi khơi nguồn những sáng tạo.</p>
            </a>
        </div>
    </div>
</section>

<footer>
  <a href="index.html">Trang chủ</a>
  <a href="thethao.html">Thể thao</a>
  <a href="nghethuat.html">Nghệ thuật</a>
</footer>
</body>
</html>
<script>
    function showIntro(type) { 
        const allIntros = document.querySelectorAll('.intro-text');
        allIntros.forEach(intro => {
            if (intro.id !== 'intro-' + type) {
                intro.classList.remove('show');
            }
        });
        const selectedIntro = document.getElementById('intro-' + type);
        selectedIntro.classList.toggle('show');
    }
</script>
<div class="theme-switch-wrapper">
    <button id="theme-toggle" onclick="toggleTheme()">🌙 Chế độ tối</button>
</div>
<script>
    function toggleTheme() {
        const body = document.documentElement;
        const btn = document.getElementById('theme-toggle');
        
        if (body.getAttribute('data-theme') === 'dark') {
            body.removeAttribute('data-theme');
            btn.innerHTML = "🌙 Chế độ tối";
        } else {
            body.setAttribute('data-theme', 'dark');
            btn.innerHTML = "☀️ Chế độ sáng";
        }
    }
</script>

