# sahabatan_bps
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes" />
    <link rel="icon" href="WhatsApp%20Image%202026-07-12%20at%2000.59.33%20(3).jpeg" type="image/jpeg" />
    <title>Persahabatan anak bps 2023</title>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet" />

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        /* === SEMBUNYIKAN DI DESKTOP, TAMPILKAN PESAN === */
        @media (min-width: 769px) {
            body::before {
                content: "📱 Buka di HP untuk pengalaman terbaik!";
                display: flex;
                justify-content: center;
                align-items: center;
                height: 100vh;
                font-size: 1.8rem;
                text-align: center;
                padding: 30px;
                background: #0f172a;
                color: white;
                font-weight: 700;
            }
            body > * {
                display: none !important;
            }
            body {
                background: #0f172a;
            }
        }

        /* === TAMPILAN HP (di bawah 769px) === */
        body {
            background: linear-gradient(135deg, #0f172a, #1e293b);
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
        }

        header {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px 20px;
        }

        header h1 {
            font-size: clamp(2rem, 10vw, 3.4rem);
            line-height: 1.2;
        }

        header p {
            margin-top: 15px;
            font-size: clamp(1rem, 4vw, 1.25rem);
            opacity: 0.85;
            max-width: 600px;
        }

        .btn-kenangan {
            padding: 16px 40px;
            margin-top: 30px;
            border: none;
            border-radius: 40px;
            background: #1c1c1d;
            color: white;
            font-size: clamp(1rem, 3vw, 1.2rem);
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.25s, box-shadow 0.25s;
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.4);
        }

        .btn-kenangan:hover {
            transform: scale(1.06);
            box-shadow: 0 8px 28px rgba(0, 255, 255, 0.25);
        }

        .gallery {
            padding: 40px 16px 60px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 16px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .gallery img,
        .gallery video {
            width: 100%;
            height: auto;
            object-fit: contain;
            border-radius: 18px;
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.5);
            background: #1e293b;
        }

        .gallery img:hover,
        .gallery video:hover {
            transform: scale(1.03);
            box-shadow: 0 12px 32px rgba(0, 255, 255, 0.25);
        }

        .music {
            padding: 30px 20px 50px;
            text-align: center;
        }

        .music h2 {
            font-size: clamp(1.4rem, 5vw, 2rem);
            margin-bottom: 20px;
        }

        .music audio {
            margin-top: 22px;
            width: 100%;
            max-width: 500px;
            border-radius: 30px;
            display: block;
            margin-left: auto;
            margin-right: auto;
        }

        footer {
            padding: 30px 16px 40px;
            text-align: center;
            opacity: 0.7;
            font-size: 0.95rem;
            border-top: 1px solid rgba(255, 255, 255, 0.06);
        }

        @media (max-width: 480px) {
            .gallery {
                grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
                gap: 10px;
                padding: 24px 10px 40px;
            }
            .gallery img,
            .gallery video {
                border-radius: 14px;
            }
            .btn-kenangan {
                padding: 14px 28px;
                font-size: 0.95rem;
            }
            header {
                min-height: 90vh;
                padding: 20px 14px;
            }
        }

        @media (min-width: 768px) and (max-width: 768px) {
            /* khusus tablet kecil biar tetap rapi */
            .gallery {
                grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
                gap: 18px;
            }
        }

        html {
            scroll-behavior: smooth;
        }
    </style>
</head>

<body>

    <header>
        <h1>🤝 Persahabatan Kita</h1>
        <p>
            Terima kasih sudah menjadi bagian dari cerita hidupku.<br />
            Semoga persahabatan ini tidak akan pernah berakhir — jika ada salah
            teman-teman, mohon dimaafkan.<br />
            Terima kasih telah menjadi teman yang baik dan selalu ada di saat suka
            maupun duka pada kita saat susah saling membantu dan saat senang saling berbagi kebahagiaan. Semoga persahabatan ini
        </p>
        <button class="btn-kenangan" onclick="document.getElementById('foto').scrollIntoView({behavior:'smooth'})">
            📸 Lihat Kenangan
        </button>
    </header>

    <section id="foto" class="gallery">
        <!-- Gambar -->
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.32.jpeg" alt="Kenangan 1" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.33%20(1).jpeg" alt="Kenangan 2" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.32%20(1).jpeg" alt="Kenangan 3" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.32%20(3).jpeg" alt="Kenangan 4" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.33%20(2).jpeg" alt="Kenangan 5" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.33%20(3).jpeg" alt="Kenangan 6" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.33.jpeg" alt="Kenangan 7" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.32%20(2).jpeg" alt="Kenangan 8" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.31.jpeg" alt="Kenangan 9" loading="lazy" />
        <img src="WhatsApp%20Image%202026-07-12%20at%2000.59.30%20(2).jpeg" alt="Kenangan 10" loading="lazy" />
        <img src="foto%20farel.jpeg" alt="Farel" loading="lazy" />
        <img src="ftot%20farel.jpeg" alt="Farel 2" loading="lazy" />
        <img src="fto%20frel.jpeg" alt="Farel 3" loading="lazy" />

        <!-- VIDEO -->
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp%20Video%202026-07-12%20at%2001.37.09.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp%20Video%202026-07-12%20at%2001.37.11.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.04.03.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.02.30.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.03.07.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.04.04.mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.04.03 (1).mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.03.34 (1).mp4" type="video/mp4" />
        </video>
        <video autoplay loop playsinline controls loading="lazy">
            <source src="WhatsApp Video 2026-07-12 at 10.02.26.mp4" type="video/mp4" />
        </video>
    </section>

    <section class="music">
        <h2>🎵 Lagu Persahabatan</h2>
        <audio id="bgMusic" controls loop>
            <source src="Sheila%20On%207%20-%20Sahabat%20Sejati%20(Official%20Audio).mp3" type="audio/mpeg" />
            Browser Anda tidak mendukung pemutar audio.
        </audio>
        <p style="font-size:0.8rem; opacity:0.6; margin-top:10px;">👆 Klik tombol play jika lagu belum berjalan otomatis</p>
    </section>

    <footer>
        <p>Dibuat oleh rizki &bull; 💙 Persahabatan sejati</p>
    </footer>

    <script>
        // === FITUR KHUSUS HP: Audio mulai main saat user pertama kali sentuh layar ===
        // (karena HP biasanya blokir autoplay audio)
        const audio = document.getElementById('bgMusic');

        function playAudio() {
            if (audio.paused) {
                audio.play().catch(() => {});
            }
            // Hapus listener setelah pertama kali dipicu
            document.removeEventListener('click', playAudio);
            document.removeEventListener('touchstart', playAudio);
        }

        // Coba autoplay langsung (mungkin berhasil di beberapa HP)
        audio.play().catch(() => {
            // Kalau gagal, tunggu user sentuh layar
            document.addEventListener('click', playAudio);
            document.addEventListener('touchstart', playAudio);
        });

        // Jika file audio error
        audio.onerror = function() {
            console.log('File audio tidak ditemukan.');
        };
    </script>
</body>
</html>
