<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Vịnh Hạ Long | Kỳ quan thiên nhiên</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Google Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background: #f5f7fa;
            color: #333;
        }

        /* HERO */
        .hero {
            height: 100vh;
            background: linear-gradient(
                rgba(0,0,0,0.55),
                rgba(0,0,0,0.55)
            ),
            url("https://images.unsplash.com/photo-1507525428034-b723cf961d3e");
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero h1 {
            font-size: 60px;
            font-weight: 700;
        }

        .hero p {
            font-size: 20px;
            margin: 20px 0 30px;
        }

        .hero a {
            padding: 14px 36px;
            background: #1abc9c;
            color: white;
            text-decoration: none;
            font-size: 18px;
            border-radius: 30px;
            transition: 0.3s;
        }

        .hero a:hover {
            background: #16a085;
        }

        /* SECTION */
        section {
            padding: 80px 10%;
        }

        .title {
            text-align: center;
            margin-bottom: 50px;
        }

        .title h2 {
            font-size: 36px;
            color: #0a6ebd;
        }

        .title p {
            color: #666;
            margin-top: 10px;
        }

        /* ABOUT */
        .about {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }

        .about img {
            width: 100%;
            border-radius: 20px;
        }

        /* CARDS */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .card h3 {
            margin-bottom: 10px;
            color: #1abc9c;
        }

        /* GALLERY */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .gallery img {
            width: 100%;
            border-radius: 20px;
            transition: 0.3s;
        }

        .gallery img:hover {
            transform: scale(1.05);
        }

        /* FOOTER */
        footer {
            background: #0a6ebd;
            color: white;
            text-align: center;
            padding: 30px;
        }

        @media (max-width: 900px) {
            .about {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                font-size: 42px;
            }
        }
    </style>
</head>
<body>

<!-- HERO -->
<div class="hero">
    <div>
        <h1>Vịnh Hạ Long</h1>
        <p>Kỳ quan thiên nhiên thế giới của Việt Nam</p>
        <a href="#about">Khám phá ngay</a>
    </div>
</div>

<!-- ABOUT -->
<section id="about">
    <div class="title">
        <h2>Giới thiệu</h2>
        <p>Vẻ đẹp thiên nhiên có một không hai</p>
    </div>

    <div class="about">
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Halong_Bay.jpg">
        <p>
            Vịnh Hạ Long thuộc tỉnh Quảng Ninh, nổi tiếng với hàng nghìn đảo đá vôi,
            hang động kỳ ảo và làn nước xanh ngọc bích.
            Đây là điểm đến du lịch hàng đầu Việt Nam và được UNESCO công nhận là
            Di sản Thiên nhiên Thế giới.
        </p>
    </div>
</section>

<!-- ACTIVITIES -->
<section>
    <div class="title">
        <h2>Trải nghiệm nổi bật</h2>
        <p>Những hoạt động không thể bỏ lỡ</p>
    </div>

    <div class="cards">
        <div class="card">
            <h3>Du thuyền</h3>
            <p>Ngắm trọn vẻ đẹp vịnh từ trên biển với dịch vụ du thuyền cao cấp.</p>
        </div>
        <div class="card">
            <h3>Chèo Kayak</h3>
            <p>Khám phá hang động và đảo nhỏ theo cách gần gũi thiên nhiên nhất.</p>
        </div>
        <div class="card">
            <h3>Hang động</h3>
            <p>Tham quan Hang Sửng Sốt, Động Thiên Cung với vẻ đẹp kỳ ảo.</p>
        </div>
    </div>
</section>

<!-- GALLERY -->
<section>
    <div class="title">
        <h2>Thư viện ảnh</h2>
        <p>Những khoảnh khắc tuyệt đẹp tại Vịnh Hạ Long</p>
    </div>

    <div class="gallery">
        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e">
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee">
        <img src="https://images.unsplash.com/photo-1493558103817-58b2924bce98">
    </div>
</section>

<footer>
    <p>© 2026 | Website Vịnh Hạ Long – Thiết kế hiện đại</p>
</footer>

</body>
</html>

