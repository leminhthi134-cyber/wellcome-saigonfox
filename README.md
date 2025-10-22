<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slideshow Thông Tin</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        .container {
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .slide {
            display: none;
            padding: 20px;
        }
        .slide.active {
            display: block;
        }
        h1 {
            color: #333;
        }
        p {
            font-size: 18px;
            line-height: 1.6;
        }
        button {
            padding: 10px 20px;
            margin: 10px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #0056b3;
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="slide1" class="slide active">
            <h1>Slide 1: Wellcome!</h1>
            <p>🌿 Chào mừng bạn đến với SaiGonFox – server Minecraft chill và vui nhất!
Nơi mọi người hòa đồng, thân thiện, vui vẻ và cùng nhau xây dựng một thế giới đầy màu sắc ✨
Server có hệ thống claim đất bảo vệ công trình, shop mua bán tiện lợi, cùng nhiều tính năng thú vị khác như sethome, event và v.v 🏡💰
Dù bạn muốn chill, xây nhà hay giao lưu cùng bạn bè, SaiGonFox luôn là nơi lý tưởng để thư giãn và tận hưởng Minecraft theo cách của riêng bạn 🌈</p>
        </div>
        <div id="slide2" class="slide">
            <h1>Slide 2: ip server</h1>
            <p>ip của server nha > //saigonfox.id.vn:25602//</p>
        </div>
        <div id="slide3" class="slide">
            <h1>Slide 3: luật server 🤲</h1>
            <p>
❌Không đùng TẤT CẢ các mod hỗ trợ, client hỗ trợ, mod hack, client hack,... Cấm dupe đồ
              
✅CHỈ SỬ DỤNG CÁC LOẠI HỖ TRỢ CHO PHÉP: Nightvision, các loại shaders, các loại resourcespack, texturepack (Trừ Xray, Quặng phát sáng ).

🔥Bị phát hiện sẽ bị nhắc nhở và phải xoá ngay sau đó nếu mod hỗ trợ nhẹ ( Anti-AFK, Autoclicker,... ), sẽ bị BAN-IP ngay lập tức nếu mod mạnh (Flight, XRAY, HITBOX,...)

🤝THÁI ĐỘ:
TUYỆT ĐỐI TÔN TRỌNG ADMIN, tôn trọng tất cả mọi người trong server, TUYỆT ĐỐI không gây war trong game, trên box, sảy ra xung đột ngay lập tức báo admin giải quyết, không gửi những nội dung 16+, hình ảnh gợi cảm, những hành động TOXIC, KHIÊU KHÍCH, WAR sẽ bị KICK ngay lập tức !

❤️Chúc các bạn chơi game vui vẻ !</p>
        </div>
        <div id="slide4" class="slide">
            <h1>Slide 4: discord server 🎮 </h1>
            <p>//https://discord.com/invite/5uba2WPr// ❤️❤️</p>
        </div>
        <div id="slide5" class="slide">
            <h1>Slide 5: link vô box chính chúc bạn chơi vui vẻ 🤩</h1>
            <p>https://m.me/j/Aba50PX8h7tBfI_N/?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExRmNqUFltVWR0VUtCM21mdQEeREAr95xH7rPbFsaCw0czk1-hyVxVRdTtG5cjd6yhYwHZvulcUnwikY53yDw_aem_7qJojM6tTagTsZD-GVjx5w</p>
        </div>
        <button id="prevBtn">Trước</button>
        <button id="nextBtn">Tiếp</button>
    </div>

    <script>
        let currentSlide = 1;
        const totalSlides = 5;

        function showSlide(slideNum) {
            // Ẩn tất cả slide
            for (let i = 1; i <= totalSlides; i++) {
                document.getElementById('slide' + i).classList.remove('active');
            }
            // Hiển thị slide hiện tại
            document.getElementById('slide' + slideNum).classList.add('active');
        }

        document.getElementById('nextBtn').addEventListener('click', () => {
            if (currentSlide < totalSlides) {
                currentSlide++;
                showSlide(currentSlide);
            }
        });

        document.getElementById('prevBtn').addEventListener('click', () => {
            if (currentSlide > 1) {
                currentSlide--;
                showSlide(currentSlide);
            }
        });

        // Khởi tạo slide đầu tiên
        showSlide(currentSlide);
    </script>
</body>
</html>
