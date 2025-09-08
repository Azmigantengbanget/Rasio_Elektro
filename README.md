<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


    { "en": "Rasio Daya Nyata Per Daya Semu?", "id": "Faktor Daya (Power Factor)." },
    { "en": "Rasio Daya Keluaran Per Daya Masukan?", "id": "Efisiensi (Efficiency)." },
    { "en": "Rasio Waktu 'ON' Per Total Periode?", "id": "Siklus Kerja (Duty Cycle)." },
    { "en": "Rasio Penguatan Diferensial Per Penguatan Common-Mode?", "id": "CMRR (Common-Mode Rejection Ratio)." },
    { "en": "Rasio Perubahan Tegangan Catu Daya Per Perubahan Output?", "id": "PSRR (Power Supply Rejection Ratio)." },
    { "en": "Rasio Daya Sinyal Per Daya Derau?", "id": "SNR (Signal-to-Noise Ratio)." },
    { "en": "Rasio Nilai Puncak Gelombang Per Nilai RMS?", "id": "Faktor Puncak (Crest Factor)." },
    { "en": "Rasio Nilai RMS Gelombang Per Nilai Rata-Rata?", "id": "Faktor Bentuk (Form Factor)." },
    { "en": "Rasio Tegangan Maksimum Per Minimum Gelombang Berdiri?", "id": "VSWR (Voltage Standing Wave Ratio)." },
    { "en": "Rasio Jumlah Lilitan Sekunder Per Lilitan Primer?", "id": "Rasio Lilitan (Turns Ratio)." },
    { "en": "Rasio Arus Kolektor Per Arus Basis?", "id": "Beta (β) Atau hFE." },
    { "en": "Rasio Arus Kolektor Per Arus Emitor?", "id": "Alpha (α)." },
    { "en": "Rasio Frekuensi Tengah Per Bandwidth Filter?", "id": "Faktor Kualitas (Q Factor)." },
    { "en": "Rasio Bit Yang Salah Per Total Bit Terkirim?", "id": "BER (Bit Error Rate)." },
    { "en": "Rasio Sinyal Per Jumlah Derau Dan Distorsi?", "id": "SINAD (Signal-to-Noise And Distortion Ratio)." },
    { "en": "Rasio Sinyal Terkuat Per Sinyal Terlemah?", "id": "Rentang Dinamis (Dynamic Range)." },
    { "en": "Rasio Daya Harmonik Per Daya Sinyal Fundamental?", "id": "THD (Total Harmonic Distortion)." },
    { "en": "Rasio Impedansi Beban Per Impedansi Sumber?", "id": "Faktor Redaman (Damping Factor)." },
    { "en": "Rasio Deviasi Frekuensi Per Frekuensi Modulasi?", "id": "Indeks Modulasi FM." },
    { "en": "Rasio Lebar Per Tinggi Gambar Video?", "id": "Rasio Aspek (Aspect Ratio)." },
    { "en": "Rasio Tegangan Output Per Tegangan Input?", "id": "Penguatan Tegangan (Voltage Gain)." },
    { "en": "Rasio Arus Output Per Arus Input?", "id": "Penguatan Arus (Current Gain)." },
    { "en": "Rasio Daya Output Per Daya Input Dalam dB?", "id": "Penguatan Daya (Power Gain)." },
    { "en": "Rasio Daya Terpantul Per Daya Datang?", "id": "Return Loss." },
    { "en": "Rasio Perubahan Output Per Perubahan Input?", "id": "Sensitivitas (Sensitivity)." },
    { "en": "Rasio Frekuensi Osilator Per Tegangan Kontrol?", "id": "Sensitivitas VCO." },
    { "en": "Rasio Kecepatan Maksimum Perubahan Tegangan Output?", "id": "Slew Rate." },
    { "en": "Rasio Perubahan Arus Drain Per Tegangan Gerbang?", "id": "Transkonduktansi (gm)." },
    { "en": "Rasio Perubahan Arus Basis Per Tegangan Emitor?", "id": "Transkonduktansi BJT." },
    { "en": "Rasio Output Penguat Diferensial Per Input Diferensial?", "id": "Penguatan Diferensial (Ad)." },
    { "en": "Rasio Output Penguat Per Input Common-Mode?", "id": "Penguatan Common-Mode (Ac)." },
    { "en": "Rasio Selisih Per Jumlah Arus Bias Input?", "id": "Rasio Arus Offset Input." },
    { "en": "Rasio Penguatan Loop Tertutup Per Loop Terbuka?", "id": "Faktor Umpan Balik." },
    { "en": "Rasio Sinyal Palsu Terkuat Per Sinyal Utama?", "id": "SFDR (Spurious-Free Dynamic Range)." },
    { "en": "Rasio Antara Dua Frekuensi?", "id": "Interval Frekuensi." },
    { "en": "Rasio Dua Frekuensi Sebesar 2 Per 1?", "id": "Oktaf (Octave)." },
    { "en": "Rasio Dua Frekuensi Sebesar 10 Per 1?", "id": "Dekade (Decade)." },
    { "en": "Rasio Frekuensi Sampling Per Frekuensi Sinyal?", "id": "Rasio Oversampling." },
    { "en": "Rasio Laju Data Per Bandwidth?", "id": "Efisiensi Spektral." },
    { "en": "Rasio Kapasitas Kanal Per Bandwidth?", "id": "Batas Shannon." },
    { "en": "Rasio Gain Antena Per Antena Isotropik?", "id": "Gain Antena." },
    { "en": "Rasio Radiasi Maju Per Radiasi Mundur Antena?", "id": "Rasio Depan-Ke-Belakang." },
    { "en": "Rasio Polarisasi Yang Diinginkan Per Yang Tidak Diinginkan?", "id": "Rasio Polarisasi Silang." },
    { "en": "Rasio Daya Radiasi Per Daya Total Antena?", "id": "Efisiensi Antena." },
    { "en": "Rasio Bandwidth Sinyal Per Bandwidth Kanal?", "id": "Faktor Penyebaran (Spreading Factor)." },
    { "en": "Rasio Durasi Simbol Per Delay Spread?", "id": "Koherensi Waktu." },
    { "en": "Rasio Resistansi AC Per Resistansi DC?", "id": "Faktor Efek Kulit (Skin Effect)." },
    { "en": "Rasio Reaktansi Per Resistansi?", "id": "Faktor Kualitas (Q) Komponen." },
    { "en": "Rasio Bandwidth -3dB Per -60dB Filter?", "id": "Faktor Bentuk Filter." },
    { "en": "Rasio Daya Yang Ditransmisikan Per Daya Datang?", "id": "Insertion Loss." },
    { "en": "Rasio Tegangan Terpantul Per Tegangan Datang?", "id": "Koefisien Refleksi." },
    { "en": "Rasio Energi Yang Disimpan Per Energi Disipasi?", "id": "Faktor Kualitas Resonator." },
    { "en": "Rasio SNR Input Per SNR Output?", "id": "Noise Figure (NF)." },
    { "en": "Rasio Suhu Noise Sistem Per Suhu Referensi?", "id": "Suhu Derau (Noise Temperature)." },
    { "en": "Rasio Daya Puncak Per Daya Rata-Rata?", "id": "PAPR (Peak-to-Average Power Ratio)." },
    { "en": "Rasio Laju Simbol Per Laju Chip?", "id": "Faktor Proses Penguatan." },
    { "en": "Rasio Tegangan Output Per Arus Input?", "id": "Transresistansi Atau Transimpedansi." },
    { "en": "Rasio Arus Output Per Tegangan Input?", "id": "Transkonduktansi." },
    { "en": "Rasio Laju Bit Efektif Per Laju Bit Mentah?", "id": "Throughput." },
    { "en": "Rasio Pulsa Output Per Pulsa Input Counter?", "id": "Rasio Pembagian Frekuensi." },
    { "en": "Rasio Perubahan Tegangan Output Per Perubahan Beban?", "id": "Regulasi Beban." },
    { "en": "Rasio Perubahan Tegangan Output Per Perubahan Input?", "id": "Regulasi Jalur." },
    { "en": "Rasio Variasi AC Per Level DC?", "id": "Faktor Riak (Ripple Factor)." },
    { "en": "Rasio Antara Dua Level Daya?", "id": "Desibel (dB)." },
    { "en": "Rasio Antara Dua Level Tegangan?", "id": "Desibel (dB)." },
    { "en": "Rasio Kopling Magnetik Per Total Fluks?", "id": "Koefisien Kopling." },
    { "en": "Rasio Tegangan Sekunder Per Tegangan Primer?", "id": "Rasio Tegangan Trafo." },
    { "en": "Rasio Arus Primer Per Arus Sekunder?", "id": "Rasio Arus Trafo." },
    { "en": "Rasio Impedansi Primer Per Impedansi Sekunder?", "id": "Rasio Impedansi Trafo." },
    { "en": "Rasio Daya Harmonik Ketiga Per Daya Fundamental?", "id": "Distorsi Harmonik Orde Ketiga." },
    { "en": "Rasio Daya Produk Intermodulasi Per Daya Pembawa?", "id": "Distorsi Intermodulasi (IMD)." },
    { "en": "Rasio Gain Loop Terbuka Per Gain Loop Tertutup?", "id": "Faktor Desensitisasi." },
    { "en": "Rasio Bandwidth Per Frekuensi Tengah?", "id": "Bandwidth Fraksional." },
    { "en": "Rasio Perubahan Resistansi Per Perubahan Suhu?", "id": "Koefisien Suhu Resistor." },
    { "en": "Rasio Resolusi ADC Per Tegangan Referensi?", "id": "Ukuran Langkah Kuantisasi." },
    { "en": "Rasio Bit Efektif Per Bit Aktual ADC?", "id": "ENOB (Effective Number Of Bits)." },
    { "en": "Rasio Kesalahan Langkah Maksimum Per LSB?", "id": "DNL (Differential Nonlinearity)." },
    { "en": "Rasio Kesalahan Total Per LSB?", "id": "INL (Integral Nonlinearity)." },
    { "en": "Rasio Arus Output Per Arus Referensi Cermin Arus?", "id": "Rasio Cermin Arus." },
    { "en": "Rasio Kecepatan Motor Per Tegangan Input?", "id": "Konstanta Kecepatan Motor." },
    { "en": "Rasio Torsi Motor Per Arus Armature?", "id": "Konstanta Torsi Motor." },
    { "en": "Rasio GGL Balik Per Kecepatan Sudut Motor?", "id": "Konstanta GGL Balik." },
    { "en": "Rasio Kecepatan Sinkron Per Kecepatan Rotor?", "id": "Slip Motor Induksi." },
    { "en": "Rasio Output Sensor Per Kuantitas Yang Diukur?", "id": "Sensitivitas Sensor." },
    { "en": "Rasio Sinyal Output Maksimum Per Minimum?", "id": "Rentang Output." },
    { "en": "Rasio Perubahan Terkecil Yang Bisa Dideteksi?", "id": "Resolusi." },
    { "en": "Rasio Kesalahan Per Nilai Skala Penuh?", "id": "Kesalahan Skala Penuh." },
    { "en": "Rasio Waktu Mati Per Periode Pensaklaran?", "id": "Rasio Waktu Mati." },
    { "en": "Rasio Daya Yang Diserap Per Daya Datang?", "id": "Koefisien Absorpsi." },
    { "en": "Rasio Daya Yang Dipantulkan Per Daya Datang?", "id": "Koefisien Refleksi." },
    { "en": "Rasio Daya Yang Ditransmisikan Per Daya Datang?", "id": "Koefisien Transmisi." },
    { "en": "Rasio Lumen Per Watt?", "id": "Efikasi Cahaya." },
    { "en": "Rasio Candela Per Luas Permukaan?", "id": "Luminansi." },
    { "en": "Rasio Fluks Cahaya Per Fluks Radiasi?", "id": "Efisiensi Radiasi." },
    { "en": "Rasio Daya Disipasi Per Luas Permukaan?", "id": "Kepadatan Daya." },
    { "en": "Rasio Arus Per Luas Penampang Konduktor?", "id": "Kepadatan Arus." },
    { "en": "Rasio Muatan Per Kapasitansi?", "id": "Tegangan Kapasitor." },
    { "en": "Rasio Fluks Magnetik Per Luas Area?", "id": "Kepadatan Fluks Magnetik." },
    { "en": "Rasio Gaya Gerak Magnet Per Fluks Magnetik?", "id": "Reluktansi." },
    { "en": "Rasio Daya Disipasi Per Perubahan Suhu?", "id": "Resistansi Termal." },
    { "en": "Rasio Arus Bocor Per Tegangan Balik?", "id": "Resistansi Dioda Terbalik." },
    { "en": "Rasio Arus Maju Per Tegangan Maju?", "id": "Konduktansi Dioda Maju." },
    { "en": "Rasio Lebar Celah Pita Per Muatan Elektron?", "id": "Potensial Celah Pita." },
    { "en": "Rasio Mobilitas Elektron Per Mobilitas Hole?", "id": "Rasio Mobilitas." },
    { "en": "Rasio Konsentrasi Donor Per Konsentrasi Intrinsik?", "id": "Tingkat Doping." },
    { "en": "Rasio Lebar Deplesi Per Akar Tegangan?", "id": "Karakteristik Sambungan PN." },
    { "en": "Rasio Arus Saturasi Per Luas Sambungan?", "id": "Kepadatan Arus Saturasi." },
    { "en": "Rasio Kapasitansi Difusi Per Arus Dioda?", "id": "Waktu Transit." },
    { "en": "Rasio Waktu Hidup Pembawa Minoritas Per Waktu Transit?", "id": "Efisiensi Injeksi Emitor." },
    { "en": "Rasio Lebar Basis Per Panjang Difusi?", "id": "Faktor Transportasi Basis." },
    { "en": "Rasio Arus Kolektor Per Arus Emitor Saat Basis Terbuka?", "id": "Arus Bocor Kolektor." },
    { "en": "Rasio Perubahan Tegangan Kolektor Per Tegangan Early?", "id": "Resistansi Output Transistor." },
    { "en": "Rasio Gain Bandwidth Produk Per Arus Kolektor?", "id": "Angka Kebaikan (Figure Of Merit)." },
    { "en": "Rasio Frekuensi Transisi Per Frekuensi Operasi?", "id": "Batas Kecepatan Transistor." },
    { "en": "Rasio Lebar Gerbang Per Panjang Gerbang MOSFET?", "id": "Rasio Aspek (W/L)." },
    { "en": "Rasio Arus Drain Per Kuadrat Tegangan Overdrive?", "id": "Parameter Transkonduktansi Proses." },
    { "en": "Rasio Arus Sub-Threshold Per Perubahan Tegangan Gerbang?", "id": "Kemiringan Sub-Ambang." },
    { "en": "Rasio Arus 'On' Per Arus 'Off' Transistor?", "id": "Rasio On/Off." },
    { "en": "Rasio Frekuensi Osilasi Per Perubahan Tegangan?", "id": "Sensitivitas Osilator." },
    { "en": "Rasio Tegangan Puncak Per Tegangan Lembah Osilator?", "id": "Amplitudo Osilasi." },
    { "en": "Rasio Jumlah Kutub Per Jumlah Nol Fungsi Transfer?", "id": "Orde Sistem Relatif." },
    { "en": "Rasio Redaman Aktual Per Redaman Kritis?", "id": "Rasio Redaman (Damping Ratio)." },
    { "en": "Rasio Overshoot Maksimum Per Nilai Akhir?", "id": "Overshoot Persen." },
    { "en": "Rasio Frekuensi Natural Tak Teredam Per Frekuensi Teredam?", "id": "Faktor Koreksi Frekuensi." },
    { "en": "Rasio Waktu Naik Per Bandwidth Sistem?", "id": "Aturan Praktis Bandwidth." },
    { "en": "Rasio Gain DC Per Gain Frekuensi Tinggi?", "id": "Roll-Off Penguatan." },
    { "en": "Rasio Pergeseran Fasa Per Frekuensi Logaritmik?", "id": "Kemiringan Fasa." },
    { "en": "Rasio Gain Pada Frekuensi Cutoff Per Gain DC?", "id": "Atenuasi Titik -3dB." },
    { "en": "Rasio Daya Di Passband Per Daya Di Stopband?", "id": "Atenuasi Stopband." },
    { "en": "Rasio Passband Ripple Per Gain Rata-Rata?", "id": "Variasi Passband." },
    { "en": "Rasio Bandwidth Transisi Per Frekuensi Cutoff?", "id": "Ketajaman Filter." },
    { "en": "Rasio Penundaan Grup Per Perubahan Frekuensi?", "id": "Distorsi Penundaan Grup." },
    { "en": "Rasio Sinyal Output Per Sinyal Input VCA?", "id": "Penguatan Terkendali Tegangan." },
    { "en": "Rasio Arus Keluaran Per Arus Masukan OTA?", "id": "Penguatan Arus OTA." },
    { "en": "Rasio Tegangan Input Per Frekuensi Output VFC?", "id": "Konstanta Konversi V-Ke-F." },
    { "en": "Rasio Frekuensi Input Per Tegangan Output FVC?", "id": "Konstanta Konversi F-Ke-V." },
    { "en": "Rasio Output Per Perkalian Dua Input?", "id": "Konstanta Pengali Analog." },
    { "en": "Rasio Output Per Pembagian Dua Input?", "id": "Konstanta Pembagi Analog." },
    { "en": "Rasio Sinyal Input Per Tegangan Referensi Komparator?", "id": "Ambang Pemicu." },
    { "en": "Rasio Tegangan Histeresis Per Tegangan Referensi?", "id": "Lebar Histeresis." },
    { "en": "Rasio Waktu Pengisian Per Waktu Pengosongan Multivibrator?", "id": "Siklus Kerja Astable." },
    { "en": "Rasio Durasi Pulsa Per Konstanta Waktu RC?", "id": "Durasi Monostable." },
    { "en": "Rasio Langkah Tegangan Per Jumlah Bit DAC?", "id": "Resolusi DAC." },
    { "en": "Rasio Jumlah Level Kuantisasi Per Rentang Tegangan?", "id": "Resolusi ADC." },
    { "en": "Rasio Waktu Konversi Per Jumlah Bit SAR ADC?", "id": "Kecepatan Konversi." },
    { "en": "Rasio Laju Clock Per Laju Data Output?", "id": "Faktor Paralelisasi." },
    { "en": "Rasio Jumlah Tap Per Panjang Filter FIR?", "id": "Orde Filter FIR." },
    { "en": "Rasio Jumlah Sampel Per Periode Gelombang?", "id": "Sampel Per Siklus." },
    { "en": "Rasio Laju Bit Per Laju Simbol?", "id": "Bit Per Simbol." },
    { "en": "Rasio Energi Bit Per Densitas Spektral Derau?", "id": "Eb/N0." },
    { "en": "Rasio Daya Pembawa Per Daya Derau?", "id": "C/N (Carrier-to-Noise Ratio)." },
    { "en": "Rasio Daya Sinyal Per Interferensi?", "id": "SIR (Signal-to-Interference Ratio)." },
    { "en": "Rasio Daya Sinyal Per Derau Dan Interferensi?", "id": "SINR (Signal-to-Interference-plus-Noise Ratio)." },
    { "en": "Rasio Jumlah Pengguna Per Sumber Daya Kanal?", "id": "Kapasitas Sistem." },
    { "en": "Rasio Waktu Transmisi Per Total Waktu Slot?", "id": "Efisiensi TDMA." },
    { "en": "Rasio Bandwidth Yang Digunakan Per Bandwidth Total?", "id": "Efisiensi FDMA." },
    { "en": "Rasio Daya Yang Diterima Per Daya Yang Dipancarkan?", "id": "Path Loss (Kehilangan Lintasan)." },
    { "en": "Rasio Gain Pemancar Per Gain Penerima?", "id": "Keseimbangan Link (Link Budget)." },
    { "en": "Rasio Tinggi Antena Per Panjang Gelombang?", "id": "Tinggi Efektif Antena." },
    { "en": "Rasio Lebar Berkas Per Gain Antena?", "id": "Produk Apertur-Gain." },
    { "en": "Rasio Daya Side Lobe Per Daya Main Lobe?", "id": "Tingkat Side Lobe." },
    { "en": "Rasio Daya Bocor Ke Kanal Sebelah?", "id": "ACLR (Adjacent Channel Leakage Ratio)." },
    { "en": "Rasio Daya Di Dalam Kanal Per Daya Total?", "id": "Daya Kanal Terintegrasi." },
    { "en": "Rasio Deviasi Puncak Per Bandwidth Video?", "id": "Indeks Deviasi Carson." },
    { "en": "Rasio Luminansi Per Krominansi?", "id": "Keseimbangan Warna Video." },
    { "en": "Rasio Piksel Horizontal Per Piksel Vertikal?", "id": "Rasio Aspek Piksel." },
    { "en": "Rasio Frame Yang Hilang Per Total Frame?", "id": "Tingkat Kehilangan Frame." },
    { "en": "Rasio Data Terkompresi Per Data Tak Terkompresi?", "id": "Rasio Kompresi." },
    { "en": "Rasio Kontras Maksimum Per Minimum Tampilan?", "id": "Rasio Kontras." },
    { "en": "Rasio Kecerahan Per Konsumsi Daya Tampilan?", "id": "Efisiensi Luminus." },
    { "en": "Rasio Kecepatan Refresh Per Frame Rate Konten?", "id": "Sinkronisasi Tampilan." },
    { "en": "Rasio Impedansi Headphone Per Impedansi Output Penguat?", "id": "Faktor Redaman Headphone." },
    { "en": "Rasio Daya Woofer Per Daya Tweeter?", "id": "Keseimbangan Crossover." },
    { "en": "Rasio Sensitivitas Mikrofon Per Tekanan Suara?", "id": "Responsivitas Mikrofon." },
    { "en": "Rasio Sinyal Direct Per Sinyal Pantulan?", "id": "Rasio Direct-To-Reverberant." },
    { "en": "Rasio Kebisingan Latar Per Tingkat Kenyaringan?", "id": "Tingkat Kebisingan." },
    { "en": "Rasio Torsi Per Inersia Rotor Motor?", "id": "Akselerasi Sudut Motor." },
    { "en": "Rasio Torsi Beban Per Torsi Maksimum Motor?", "id": "Pemuatan Torsi." },
    { "en": "Rasio Arus Tanpa Beban Per Arus Beban Penuh?", "id": "Arus Eksitasi Motor." },
    { "en": "Rasio Daya Mekanik Output Per Daya Listrik Input?", "id": "Efisiensi Motor." },
    { "en": "Rasio Daya Aktif Per Daya Reaktif?", "id": "Tangen Faktor Daya." },
    { "en": "Rasio Daya Harmonik Per Daya Fundamental?", "id": "Konten Harmonik." },
    { "en": "Rasio Arus Hubung Singkat Per Arus Nominal?", "id": "Tingkat Arus Hubung Singkat." },
    { "en": "Rasio Reaktansi Per Resistansi Jaringan?", "id": "Rasio X/R." },
    { "en": "Rasio Tegangan Drop Per Panjang Kabel?", "id": "Gradien Tegangan." },
    { "en": "Rasio Kapasitas Terpasang Per Permintaan Puncak?", "id": "Margin Cadangan." },
    { "en": "Rasio Energi Yang Dihasilkan Per Kapasitas Terpasang?", "id": "Faktor Kapasitas." },
    { "en": "Rasio Jam Operasi Per Total Jam?", "id": "Faktor Ketersediaan." },
    { "en": "Rasio Biaya Bahan Bakar Per Energi Yang Dihasilkan?", "id": "Laju Panas (Heat Rate)." },
    { "en": "Rasio Biaya Operasi Per Pendapatan?", "id": "Rasio Operasi." },
    { "en": "Rasio Rugi-Rugi Transmisi Per Daya Yang Dikirim?", "id": "Efisiensi Transmisi." },
    { "en": "Rasio Tegangan Sekunder Per Tegangan Primer CT/PT?", "id": "Rasio Transformator Instrumen." },
    { "en": "Rasio Waktu Trip Per Arus Gangguan?", "id": "Kurva Karakteristik Sekring." },
    { "en": "Rasio Arus Penahanan Per Arus Trip?", "id": "Koefisien Sekring." },
    { "en": "Rasio Energi Leleh Per Kuadrat Arus?", "id": "Integral I²t." },
    { "en": "Rasio Resistansi Dingin Per Resistansi Panas Filamen?", "id": "Faktor Inrush Lampu." },
    { "en": "Rasio Kapasitansi Per Luas Elektroda?", "id": "Kapasitansi Spesifik." },
    { "en": "Rasio Muatan Tersimpan Per Tegangan Terpasang?", "id": "Kapasitansi." },
    { "en": "Rasio Fluks Magnetik Per Arus?", "id": "Induktansi." },
    { "en": "Rasio Medan Listrik Per Kepadatan Arus?", "id": "Resistivitas." },
    { "en": "Rasio Kepadatan Arus Per Medan Listrik?", "id": "Konduktivitas." },
    { "en": "Rasio Medan Magnet Per Kuat Medan Magnet?", "id": "Permeabilitas Magnetik." },
    { "en": "Rasio Kepadatan Fluks Listrik Per Medan Listrik?", "id": "Permitivitas Listrik." },
    { "en": "Rasio Kecepatan Cahaya Di Vakum Per Di Medium?", "id": "Indeks Bias." },
    { "en": "Rasio Impedansi Medium Per Impedansi Vakum?", "id": "Impedansi Karakteristik Relatif." },
    { "en": "Rasio Energi Kinetik Partikel Per Suhu?", "id": "Konstanta Boltzmann." },
    { "en": "Rasio Energi Foton Per Frekuensinya?", "id": "Konstanta Planck." },
    { "en": "Rasio Gaya Antar Muatan Per Perkalian Muatan?", "id": "Hukum Coulomb." },
    { "en": "Rasio Tegangan Per Arus Dalam Rangkaian?", "id": "Hukum Ohm (Resistansi)." },
    { "en": "Rasio Daya Per Perkalian Tegangan Dan Arus?", "id": "Faktor Daya (Untuk AC)." },
    { "en": "Rasio Energi Yang Hilang Per Siklus Histeresis?", "id": "Kerugian Histeresis." },
    { "en": "Rasio Daya Yang Hilang Per Frekuensi Arus Eddy?", "id": "Kerugian Arus Eddy." },
    { "en": "Rasio Arus Termionik Per Suhu Eksponensial?", "id": "Persamaan Richardson." },
    { "en": "Rasio Arus Foto Per Intensitas Cahaya?", "id": "Responsivitas Fotodetektor." },
    { "en": "Rasio Elektron Terkumpul Per Foton Masuk?", "id": "Efisiensi Kuantum." },
    { "en": "Rasio Arus Gelap Per Suhu?", "id": "Karakteristik Arus Gelap." },
    { "en": "Rasio Arus Tembus Per Tegangan Tembus Zener?", "id": "Resistansi Dinamis Zener." },
    { "en": "Rasio Perubahan Kapasitansi Per Perubahan Tegangan?", "id": "Karakteristik Dioda Varaktor." },
    { "en": "Rasio Arus Tunnel Per Tegangan Maju?", "id": "Resistansi Negatif Tunnel Diode." },
    { "en": "Rasio Efisiensi Konversi Daya Sel Surya?", "id": "Faktor Isi (Fill Factor)." },
    { "en": "Rasio Arus Hubung Singkat Per Arus Beban Penuh?", "id": "Rasio Arus Sel Surya." },
    { "en": "Rasio Tegangan Rangkaian Terbuka Per Tegangan Beban Penuh?", "id": "Rasio Tegangan Sel Surya." },
    { "en": "Rasio Daya Terdisipasi Per Luas Chip?", "id": "Kepadatan Disipasi Daya." },
    { "en": "Rasio Jumlah Transistor Per Luas Chip?", "id": "Kepadatan Transistor." },
    { "en": "Rasio Panjang Per Lebar Kanal Transistor?", "id": "Rasio Aspek Kanal." },
    { "en": "Rasio Kapasitansi Gerbang Per Luas Gerbang?", "id": "Kapasitansi Oksida." },
    { "en": "Rasio Kecepatan Drift Elektron Per Medan Listrik?", "id": "Mobilitas Elektron." },
    { "en": "Rasio Waktu Tunda Propagasi Per Gerbang Logika?", "id": "Kecepatan Gerbang." },
    { "en": "Rasio Daya Statis Per Daya Dinamis?", "id": "Profil Konsumsi Daya." },
    { "en": "Rasio Jumlah Output Yang Dapat Digerakkan Per Input?", "id": "Fan-Out." },
    { "en": "Rasio Jumlah Input Yang Terhubung Ke Gerbang?", "id": "Fan-In." },
    { "en": "Rasio Tegangan Output Tinggi Per Tegangan Input Tinggi?", "id": "Margin Derau Tinggi." },
    { "en": "Rasio Tegangan Output Rendah Per Tegangan Input Rendah?", "id": "Margin Derau Rendah." },
    { "en": "Rasio Tegangan Ambang Per Tegangan Catu Daya?", "id": "Tingkat Pemicu Relatif." },
    { "en": "Rasio Kenaikan Suhu Per Disipasi Daya?", "id": "Impedansi Termal." },
    { "en": "Rasio Suhu Sambungan Per Suhu Casing?", "id": "Gradien Suhu Internal." },
    { "en": "Rasio Waktu Setup Per Periode Clock?", "id": "Margin Waktu Setup." },
    { "en": "Rasio Waktu Hold Per Periode Clock?", "id": "Margin Waktu Hold." },
    { "en": "Rasio Penundaan Clock Per Penundaan Jalur Data?", "id": "Skew Clock." },
    { "en": "Rasio Bandwidth Diperlukan Per Laju Data?", "id": "Efisiensi Bandwidth." },
    { "en": "Rasio Kesalahan Waktu Per Interval Sinyal?", "id": "Jitter." },
    { "en": "Rasio Deviasi Fasa Per Waktu?", "id": "Derau Fasa." },
    { "en": "Rasio Waktu Pemulihan Per Durasi Kesalahan?", "id": "Resiliensi Sistem." },
    { "en": "Rasio MTBF Per (MTBF + MTTR)?", "id": "Ketersediaan (Availability)." },
    { "en": "Rasio Kegagalan Per Satuan Waktu?", "id": "Tingkat Kegagalan (Failure Rate)." },
    { "en": "Rasio Komponen Yang Lulus Uji Per Total Komponen?", "id": "Yield Produksi." },
    { "en": "Rasio Jumlah Port Input Per Port Output Multiplexer?", "id": "Rasio Multiplexing." },
    { "en": "Rasio Jumlah Jalur Alamat Per Kapasitas Memori?", "id": "Ruang Alamat." },
    { "en": "Rasio Hit Cache Per Total Akses?", "id": "Hit Rate Cache." },
    { "en": "Rasio Miss Cache Per Total Akses?", "id": "Miss Rate Cache." },
    { "en": "Rasio Jumlah Operasi Per Detik?", "id": "FLOPS/MIPS." },
    { "en": "Rasio Kinerja Per Watt?", "id": "Efisiensi Komputasi." },
    { "en": "Rasio Frekuensi CPU Per Frekuensi Bus?", "id": "Multiplier CPU." },
    { "en": "Rasio Laju Transfer Data Per Frekuensi Clock?", "id": "Data Rate." },
    { "en": "Rasio Tegangan Tembus Dielektrik Per Ketebalan?", "id": "Kekuatan Dielektrik." },
    { "en": "Rasio Tegangan Permukaan Per Jarak Celah?", "id": "Gradien Potensial." },
    { "en": "Rasio Resistansi Basah Per Resistansi Kering Isolator?", "id": "Faktor Polusi." },
    { "en": "Rasio Arus Bocor Per Panjang Isolator?", "id": "Jarak Rambat (Creepage Distance)." },
    { "en": "Rasio Arus Busur Per Arus Normal?", "id": "Tingkat Arus Busur." },
    { "en": "Rasio Energi Busur Per Waktu?", "id": "Daya Busur." },
    { "en": "Rasio Resistansi Kontak Per Arus?", "id": "Tegangan Jatuh Kontak." },
    { "en": "Rasio Jumlah Operasi Per Umur Mekanis?", "id": "Daya Tahan Listrik." },
    { "en": "Rasio Kekuatan Tarik Per Luas Penampang Konduktor?", "id": "Kekuatan Tarik." },
    { "en": "Rasio Pemanjangan Per Panjang Asli?", "id": "Elongasi." },
    { "en": "Rasio Berat Konduktor Per Panjang?", "id": "Berat Spesifik." },
    { "en": "Rasio Arus Maksimum Per Ukuran Kawat?", "id": "Ampacity." },
    { "en": "Rasio Tegangan Nyala Per Tegangan Nominal Lampu Gas?", "id": "Tegangan Pemicu." },
    { "en": "Rasio Fluks Luminus Per Sudut Ruang?", "id": "Intensitas Luminus." },
    { "en": "Rasio Cahaya Tampak Per Radiasi Total?", "id": "Indeks Rendering Warna (CRI)." },
    { "en": "Rasio Penurunan Fluks Cahaya Per Waktu?", "id": "Depresiasi Lumen." },
    { "en": "Rasio Daya Reaktif Per Perubahan Tegangan?", "id": "Kekuatan Sistem Jaringan." },
    { "en": "Rasio Inersia Generator Per Kapasitas Daya?", "id": "Konstanta Inersia (H)." },
    { "en": "Rasio Arus Magnetisasi Per Arus Beban Penuh Trafo?", "id": "Arus Eksitasi Persen." },
    { "en": "Rasio Impedansi Trafo Per Impedansi Dasar?", "id": "Impedansi Persen." },
    { "en": "Rasio Rugi Tembaga Per Rugi Besi Trafo?", "id": "Keseimbangan Rugi-Rugi." },
    { "en": "Rasio Tegangan Tanpa Beban Per Tegangan Beban Penuh?", "id": "Regulasi Tegangan Trafo." },
    { "en": "Rasio Jumlah Slot Per Kutub Per Fasa?", "id": "Distribusi Belitan Motor." },
    { "en": "Rasio Langkah Belitan Per Langkah Kutub?", "id": "Faktor Pitch." },
    { "en": "Rasio Lebar Fasa Per Jarak Slot?", "id": "Faktor Distribusi." },
    { "en": "Rasio GGL Harmonik Per GGL Fundamental?", "id": "Faktor Distorsi Harmonik GGL." },
    { "en": "Rasio Torsi Breakdown Per Torsi Beban Penuh?", "id": "Kapasitas Overload Torsi." },
    { "en": "Rasio Torsi Awal Per Torsi Beban Penuh?", "id": "Kemampuan Torsi Awal." },
    { "en": "Rasio Arus Awal Per Arus Beban Penuh?", "id": "Arus Inrush Motor." },
    { "en": "Rasio Rugi-Rugi Terukur Per Rugi-Rugi Total?", "id": "Rugi-Rugi Tambahan (Stray Losses)." },
    { "en": "Rasio Daya Output Per Volume Motor?", "id": "Kepadatan Daya Motor." },
    { "en": "Rasio Torsi Per Berat Motor?", "id": "Kepadatan Torsi Motor." },
    { "en": "Rasio Kapasitansi Baterai Per Berat?", "id": "Kepadatan Energi Spesifik." },
    { "en": "Rasio Kapasitansi Baterai Per Volume?", "id": "Kepadatan Energi Volumetrik." },
    { "en": "Rasio Arus Pengisian Per Kapasitas Baterai?", "id": "Laju-C (C-Rate)." },
    { "en": "Rasio Energi Yang Dikeluarkan Per Energi Yang Dimasukkan?", "id": "Efisiensi Coulombik." },
    { "en": "Rasio Penurunan Kapasitas Per Siklus?", "id": "Degradasi Siklus." },
    { "en": "Rasio Kedalaman Pelepasan Muatan Per Kapasitas Total?", "id": "Depth of Discharge (DoD)." },
    { "en": "Rasio Muatan Tersisa Per Kapasitas Total?", "id": "State of Charge (SoC)." },
    { "en": "Rasio Kesehatan Baterai Saat Ini Per Kapasitas Awal?", "id": "State of Health (SoH)." },
    { "en": "Rasio Resistansi Internal Per Tegangan Nominal?", "id": "Karakteristik Impedansi Baterai." },
    { "en": "Rasio Daya Puncak Per Daya Kontinu?", "id": "Kapasitas Daya Puncak." },
    { "en": "Rasio Arus Hubung Singkat Per Kapasitas?", "id": "Tingkat Arus Gangguan." },
    { "en": "Rasio Daya Sel Bahan Bakar Per Luas Aktif?", "id": "Kepadatan Daya Sel Bahan Bakar." },
    { "en": "Rasio Laju Aliran Bahan Bakar Per Daya Output?", "id": "Efisiensi Bahan Bakar." },
    { "en": "Rasio Daya Listrik Per Daya Termal (Kogenerasi)?", "id": "Rasio Panas-ke-Daya." },
    { "en": "Rasio Arus Ripple Per Arus DC Kapasitor?", "id": "Rating Arus Ripple." },
    { "en": "Rasio ESR Per Reaktansi Kapasitor?", "id": "Faktor Disipasi (Tan δ)." },
    { "en": "Rasio ESL Per Kapasitansi?", "id": "Frekuensi Resonansi Diri." },
    { "en": "Rasio Arus Bocor Per Tegangan Rating?", "id": "Resistansi Isolasi." },
    { "en": "Rasio Perubahan Kapasitansi Per Perubahan Suhu?", "id": "Koefisien Suhu Kapasitor." },
    { "en": "Rasio Tegangan Rating Per Ketebalan Dielektrik?", "id": "Stres Tegangan." },
    { "en": "Rasio Energi Tersimpan Per Volume Induktor?", "id": "Kepadatan Energi Magnetik." },
    { "en": "Rasio Arus Saturasi Per Arus Rating Induktor?", "id": "Headroom Arus." },
    { "en": "Rasio Resistansi DC Per Induktansi?", "id": "Konstanta Waktu L/R." },
    { "en": "Rasio Luas Penampang Inti Per Panjang Jalur Magnetik?", "id": "Dimensi Inti Efektif." },
    { "en": "Rasio Fluks Sisa Per Fluks Saturasi?", "id": "Retentivitas." },
    { "en": "Rasio Koersivitas Per Medan Magnet Maksimum?", "id": "Karakteristik Inti Keras/Lunak." },
    { "en": "Rasio Rugi Inti Per Frekuensi?", "id": "Koefisien Steinmetz." },
    { "en": "Rasio Kenaikan Suhu Per Daya Disipasi Resistor?", "id": "Derating Daya." },
    { "en": "Rasio Tegangan Maksimum Per Nilai Resistansi?", "id": "Rating Tegangan Resistor." },
    { "en": "Rasio Derau Termal Per Akar Bandwidth?", "id": "Kepadatan Spektral Derau Termal." },
    { "en": "Rasio Derau Shot Per Akar Arus?", "id": "Kepadatan Spektral Derau Shot." },
    { "en": "Rasio Derau Flicker Per Frekuensi?", "id": "Karakteristik Derau 1/f." },
    { "en": "Rasio Penguatan Sinyal Per Penguatan Derau?", "id": "Faktor Derau." },
    { "en": "Rasio Sinyal Terkuantisasi Per Derau Kuantisasi?", "id": "SQNR (Signal-to-Quantization-Noise Ratio)." },
    { "en": "Rasio Jumlah Bit Per Rentang Dinamis?", "id": "Aturan 6 dB Per Bit." },
    { "en": "Rasio Lebar Pita Jaga Per Lebar Pita Kanal?", "id": "Overhead Frekuensi." },
    { "en": "Rasio Waktu Jaga Per Durasi Simbol?", "id": "Overhead Waktu." },
    { "en": "Rasio Jumlah Bit Redundansi Per Bit Data?", "id": "Code Rate (Laju Kode)." },
    { "en": "Rasio Jarak Hamming Per Panjang Kode?", "id": "Kemampuan Koreksi Error." },
    { "en": "Rasio Throughput Aktual Per Throughput Teoritis?", "id": "Efisiensi Protokol." },
    { "en": "Rasio Waktu Tunggu Per Waktu Transmisi?", "id": "Latensi." },
    { "en": "Rasio Paket Yang Hilang Per Paket Yang Dikirim?", "id": "Packet Loss Rate." },
    { "en": "Rasio Paket Duplikat Per Paket Asli?", "id": "Tingkat Duplikasi." },
    { "en": "Rasio Paket Yang Dikirim Ulang Per Total Paket?", "id": "Tingkat Retransmisi." },
    { "en": "Rasio Waktu Sibuk Per Total Waktu?", "id": "Utilisasi Kanal." },
    { "en": "Rasio Pengguna Aktif Per Total Pengguna?", "id": "Tingkat Konkurensi." },
    { "en": "Rasio Ukuran Header Per Ukuran Payload?", "id": "Overhead Protokol." },
    { "en": "Rasio Lebar Jendela Per Penundaan Bolak-balik?", "id": "Produk Bandwidth-Delay." },
    { "en": "Rasio Jumlah Hop Per Jarak Geografis?", "id": "Efisiensi Rute." },
    { "en": "Rasio Kualitas Layanan Terpenuhi Per Total Permintaan?", "id": "Tingkat Pemenuhan QoS." },
    { "en": "Rasio Daya Terpancar Per Sudut Ruang?", "id": "Intensitas Radiasi." },
    { "en": "Rasio Apertur Efektif Per Apertur Fisik?", "id": "Efisiensi Apertur." },
    { "en": "Rasio Daya Lobus Utama Per Total Daya?", "id": "Direktivitas." },
    { "en": "Rasio Lebar Berkas Horisontal Per Vertikal?", "id": "Rasio Aspek Berkas." },
    { "en": "Rasio Resistansi Radiasi Per Resistansi Rugi-rugi?", "id": "Efisiensi Radiasi Antena." },
    { "en": "Rasio Reaktansi Antena Per Resistansi?", "id": "Faktor Q Antena." },
    { "en": "Rasio Bandwidth Antena Per Frekuensi Tengah?", "id": "Bandwidth Persentase." },
    { "en": "Rasio EIRP Per Daya Input Pemancar?", "id": "Gain Sistem Total." },
    { "en": "Rasio G/T Penerima?", "id": "Angka Kebaikan (Figure of Merit) Penerima." },
    { "en": "Rasio Lebar Zona Fresnel Per Jarak?", "id": "Karakteristik Lintasan." },
    { "en": "Rasio Atenuasi Per Jarak?", "id": "Koefisien Atenuasi." },
    { "en": "Rasio Hamburan Maju Per Hamburan Mundur?", "id": "Asimetri Hamburan." },
    { "en": "Rasio Penyerapan Per Hamburan?", "id": "Albedo Hamburan Tunggal." },
    { "en": "Rasio Redaman Hujan Per Laju Curah Hujan?", "id": "Atenuasi Spesifik." },
    { "en": "Rasio Penampang Lintang Radar Per Luas Fisik?", "id": "Reflektivitas Target." },
    { "en": "Rasio Pulsa Terkompresi Per Pulsa Tak Terkompresi?", "id": "Rasio Kompresi Pulsa." },
    { "en": "Rasio Waktu Pengulangan Pulsa Per Lebar Pulsa?", "id": "Siklus Kerja Radar." },
    { "en": "Rasio Kecepatan Doppler Per Frekuensi Pembawa?", "id": "Pergeseran Doppler Relatif." },
    { "en": "Rasio Resolusi Jarak Per Lebar Pulsa?", "id": "Konstanta Resolusi Radar." },
    { "en": "Rasio Resolusi Sudut Per Ukuran Antena?", "id": "Kriteria Rayleigh." },
    { "en": "Rasio Probabilitas Deteksi Per Probabilitas Alarm Palsu?", "id": "Kurva ROC (Receiver Operating Characteristic)." },
    { "en": "Rasio Daya Kepadatan Per Kenaikan Suhu?", "id": "SAR (Specific Absorption Rate)." },
    { "en": "Rasio Jumlah Sampel Per Revolusi (CT Scan)?", "id": "Resolusi Sudut." },
    { "en": "Rasio Ketebalan Irisan Per Resolusi Spasial?", "id": "Anisotropi Voxel." },
    { "en": "Rasio Kontras Gambar Per Derau?", "id": "CNR (Contrast-to-Noise Ratio)." },
    { "en": "Rasio Sinyal Jaringan Otot Per Sinyal Lemak (MRI)?", "id": "Kontras Jaringan." },
    { "en": "Rasio Amplitudo Gema Per Waktu Relaksasi?", "id": "Pembobotan T1/T2." },
    { "en": "Rasio Dosis Radiasi Pasien Per Kualitas Gambar?", "id": "Prinsip ALARA." },
    { "en": "Rasio Arus Stimulasi Per Durasi Pulsa (Neuro)?", "id": "Kurva Kekuatan-Durasi." },
    { "en": "Rasio Impedansi Jaringan Per Impedansi Elektroda?", "id": "Antarmuka Elektroda-Jaringan." },
    { "en": "Rasio Jumlah Neuron Aktif Per Total Neuron?", "id": "Kepadatan Aktivitas (Sparsity)." },
    { "en": "Rasio Bobot Sinaptik Per Aktivitas Pra-Sinaptik?", "id": "Plastisitas Sinaptik." },
    { "en": "Rasio Jumlah Piksel Per Inci?", "id": "PPI (Pixels Per Inch)." },
    { "en": "Rasio Refresh Rate Vertikal Per Horizontal?", "id": "Frekuensi Pemindaian." },
    { "en": "Rasio Waktu Nyala Piksel Per Total Waktu Frame?", "id": "Rasio Apertur Piksel." },
    { "en": "Rasio Subpiksel Merah, Hijau, Biru?", "id": "Tata Letak Subpiksel." },
    { "en": "Rasio Ukuran Titik Per Resolusi Cetak?", "id": "DPI (Dots Per Inch)." },
    { "en": "Rasio Tegangan Anoda Per Tegangan Grid (Tabung)?", "id": "Faktor Amplifikasi (μ)." },
    { "en": "Rasio Perubahan Arus Anoda Per Perubahan Tegangan Grid?", "id": "Transkonduktansi (gm) Tabung." },
    { "en": "Rasio Perubahan Tegangan Anoda Per Perubahan Arus Anoda?", "id": "Resistansi Plat." },
    { "en": "Rasio Diameter Pin Per Jarak Antar Pin?", "id": "Pitch Komponen." },
    { "en": "Rasio Lebar Jalur Per Ketebalan Tembaga?", "id": "Karakteristik Jalur PCB." },
    { "en": "Rasio Diameter Bor Per Diameter Pad?", "id": "Annular Ring." },
    { "en": "Rasio Luas Tembaga Per Luas Total Papan?", "id": "Kepadatan Tembaga." },
    { "en": "Rasio Jumlah Lapisan Per Ketebalan Papan?", "id": "Konstruksi Papan PCB." },
    { "en": "Rasio Jumlah Komponen Per Luas Papan?", "id": "Kepadatan Komponen." },
    { "en": "Rasio Jumlah Sambungan Solder Per Komponen?", "id": "Kompleksitas Perakitan." },
    { "en": "Rasio Biaya Komponen Per Biaya Total Produk?", "id": "Struktur Biaya." },
    { "en": "Rasio Waktu Pengembangan Per Waktu Pemasaran?", "id": "Siklus Desain." },
    { "en": "Rasio Upah Insinyur Per Jam?", "id": "Biaya Tenaga Kerja." },
    { "en": "Rasio Biaya Prototip Per Biaya Produksi Massal?", "id": "Skalabilitas Manufaktur." },
    { "en": "Rasio Pengembalian Investasi Per Biaya Proyek?", "id": "ROI (Return on Investment)." },
    { "en": "Rasio Manfaat Per Biaya?", "id": "Analisis Manfaat-Biaya." },
    { "en": "Rasio Tingkat Kesuksesan Per Total Proyek?", "id": "Metrik Kinerja." },
    { "en": "Rasio Jumlah Cacat Per Sejuta Peluang?", "id": "DPMO (Defects Per Million Opportunities)." },
    { "en": "Rasio Variasi Proses Per Batas Spesifikasi?", "id": "Indeks Kapabilitas Proses (Cp)." },
    { "en": "Rasio Pergeseran Rata-rata Proses Dari Target?", "id": "Indeks Kinerja Proses (Cpk)." },
    { "en": "Rasio Output Yang Sesuai Per Total Input?", "id": "First Pass Yield (FPY)." },
    { "en": "Rasio Produk Jadi Yang Baik Per Total Produk?", "id": "Final Yield." },
    { "en": "Rasio Waktu Produksi Aktual Per Waktu Tersedia?", "id": "Overall Equipment Effectiveness (OEE)." },
    { "en": "Rasio Waktu Siklus Per Waktu Takt?", "id": "Efisiensi Alur Kerja." },
    { "en": "Rasio Persediaan Dalam Proses Per Output?", "id": "Hukum Little." },
    { "en": "Rasio Arus Udara Per Penurunan Tekanan?", "id": "Impedansi Akustik." },
    { "en": "Rasio Daya Akustik Terpancar Per Daya Listrik Input?", "id": "Efisiensi Elektroakustik." },
    { "en": "Rasio Tekanan Suara Per Tegangan Input Speaker?", "id": "Sensitivitas Speaker." },
    { "en": "Rasio Gerakan Konus Per Arus Voice Coil?", "id": "Faktor Gaya (BL Product)." },
    { "en": "Rasio Massa Bergerak Per Luas Konus?", "id": "Kepadatan Permukaan Diafragma." },
    { "en": "Rasio Kekakuan Suspensi Per Massa Bergerak?", "id": "Frekuensi Resonansi Mekanis." },
    { "en": "Rasio Redaman Mekanis Per Resistansi?", "id": "Faktor Q Mekanis (Qms)." },
    { "en": "Rasio Redaman Listrik Per Resistansi?", "id": "Faktor Q Listrik (Qes)." },
    { "en": "Rasio Redaman Total Speaker?", "id": "Faktor Q Total (Qts)." },
    { "en": "Rasio Volume Udara Setara Kekakuan Suspensi?", "id": "Volume Akustik Ekuivalen (Vas)." },
    { "en": "Rasio Perpindahan Volume Maksimum Per Daya?", "id": "Kapasitas Perpindahan." },
    { "en": "Rasio Luas Permukaan Piston Per Diameter?", "id": "Area Piston Efektif." },
    { "en": "Rasio Gaya Per Perpindahan?", "id": "Kepatuhan Mekanis." },
    { "en": "Rasio Tekanan Suara Langsung Per Tekanan Suara Pantulan?", "id": "Jarak Kritis Ruangan." },
    { "en": "Rasio Energi Suara Terserap Per Energi Datang?", "id": "Koefisien Penyerapan Suara." },
    { "en": "Rasio Energi Suara Tertransmisi Per Energi Datang?", "id": "Koefisien Transmisi Suara." },
    { "en": "Rasio Penurunan Tingkat Suara Per Jarak Penggandaan?", "id": "Tingkat Redaman." },
    { "en": "Rasio Arus Anoda Per Arus Katoda (SCR)?", "id": "Penguatan Arus Gerbang." },
    { "en": "Rasio Arus Penahan Per Arus Latching?", "id": "Karakteristik Thyristor." },
    { "en": "Rasio Laju Kenaikan Tegangan Kritis?", "id": "Rating dV/dt." },
    { "en": "Rasio Laju Kenaikan Arus Kritis?", "id": "Rating dI/dt." },
    { "en": "Rasio Waktu Matikan Per Waktu Hidup?", "id": "Karakteristik Pemulihan." },
    { "en": "Rasio Tegangan Blokir Maju Per Mundur?", "id": "Simetri Tegangan." },
    { "en": "Rasio Daya Disipasi Pensaklaran Per Frekuensi?", "id": "Energi Pensaklaran." },
    { "en": "Rasio Arus Puncak Berulang Per Arus Rata-rata?", "id": "Kapasitas Arus Puncak." },
    { "en": "Rasio Muatan Pemulihan Terbalik Per Arus Maju?", "id": "Karakteristik Qrr." },
    { "en": "Rasio Kecepatan Sudut Per Frekuensi Listrik?", "id": "Kecepatan Sinkron." },
    { "en": "Rasio Jumlah Kutub Per Fasa?", "id": "Konfigurasi Mesin." },
    { "en": "Rasio Fluks Per Kutub?", "id": "Pemuatan Magnetik." },
    { "en": "Rasio Konduktor Ampere Per Panjang Keliling?", "id": "Pemuatan Listrik." },
    { "en": "Rasio Daya Output Per Berat Total?", "id": "Daya Spesifik." },
    { "en": "Rasio Diameter Rotor Per Panjang Inti?", "id": "Rasio Aspek Mesin." },
    { "en": "Rasio Celah Udara Per Diameter Rotor?", "id": "Celah Udara Relatif." },
    { "en": "Rasio GGL Terinduksi Per Fluks?", "id": "Konstanta Mesin." },
    { "en": "Rasio Rugi Tembaga Stator Per Rugi Tembaga Rotor?", "id": "Keseimbangan Rugi Tembaga." },
    { "en": "Rasio Rugi Inti Per Rugi Gesekan & Angin?", "id": "Keseimbangan Rugi Rotasi." },
    { "en": "Rasio Arus Medan Per Arus Armature (Mesin DC)?", "id": "Rasio Eksitasi." },
    { "en": "Rasio Langkah Komutator Per Jumlah Belitan?", "id": "Desain Komutator." },
    { "en": "Rasio Lebar Sikat Per Lebar Segmen?", "id": "Cakupan Sikat." },
    { "en": "Rasio GGL Reaksi Armature Per GGL Celah Udara?", "id": "Efek Reaksi Armature." },
    { "en": "Rasio Tegangan Terminal Per GGL Terinduksi?", "id": "Regulasi Tegangan Generator." },
    { "en": "Rasio Kecepatan Tanpa Beban Per Kecepatan Beban Penuh?", "id": "Regulasi Kecepatan Motor." },
    { "en": "Rasio Kepadatan Fluks Gigi Per Kepadatan Fluks Yoke?", "id": "Saturasi Sirkuit Magnetik." },
    { "en": "Rasio Panjang Belitan Ujung Per Panjang Inti?", "id": "Overhang Belitan." },
    { "en": "Rasio Jumlah Lapisan Belitan?", "id": "Tipe Belitan." },
    { "en": "Rasio Resistansi Fasa Per Reaktansi Sinkron?", "id": "Karakteristik Mesin Sinkron." },
    { "en": "Rasio Arus Hubung Singkat Tiga Fasa Per Arus Nominal?", "id": "Rasio Hubung Singkat (SCR)." },
    { "en": "Rasio Reaktansi Sumbu Langsung Per Sumbu Kuadratur?", "id": "Salient Pole Ratio." },
    { "en": "Rasio Torsi Reluktansi Per Torsi Eksitasi?", "id": "Kontribusi Reluktansi." },
    { "en": "Rasio Daya Reaktif Terkirim Per Tegangan Terminal?", "id": "Karakteristik Kurva-V." },
    { "en": "Rasio Sudut Daya Per Beban?", "id": "Stabilitas Sudut." },
    { "en": "Rasio Inersia Per Redaman?", "id": "Konstanta Redaman Sistem." },
    { "en": "Rasio Batas Stabilitas Transien Per Stabilitas Tunak?", "id": "Margin Stabilitas Transien." },
    { "en": "Rasio Tegangan Tembus Minyak Per Jarak Celah?", "id": "Kekuatan Dielektrik Minyak." },
    { "en": "Rasio Tekanan Operasi Per Tekanan Desain (SF6)?", "id": "Margin Tekanan Gas." },
    { "en": "Rasio Waktu Buka Kontak Per Waktu Padam Busur?", "id": "Waktu Pemutusan Total." },
    { "en": "Rasio Kapasitas Pemutusan Per Tegangan Sistem?", "id": "Rating Pemutus Sirkuit." },
    { "en": "Rasio Arus Tahan Jangka Pendek Per Waktu?", "id": "Rating Termal." },
    { "en": "Rasio Tegangan Impuls Tahan Per Tegangan Operasi?", "id": "Tingkat Isolasi Dasar (BIL)." },
    { "en": "Rasio Arus Pelepasan Nominal Per Arus Maksimum (Arester)?", "id": "Kelas Arester." },
    { "en": "Rasio Tegangan Sisa Per Tegangan Rating (Arester)?", "id": "Tingkat Proteksi Tegangan." },
    { "en": "Rasio Panjang Rambat Per Tegangan Sistem?", "id": "Jarak Rambat Spesifik." },
    { "en": "Rasio Jarak Bebas Udara Per Tegangan Sistem?", "id": "Jarak Isolasi." },
    { "en": "Rasio Sag Konduktor Per Rentang Jarak?", "id": "Karakteristik Sag." },
    { "en": "Rasio Tegangan Tarik Kerja Per Kekuatan Tarik Konduktor?", "id": "Faktor Keamanan." },
    { "en": "Rasio Efek Corona Per Kondisi Cuaca?", "id": "Rugi-rugi Corona." },
    { "en": "Rasio Interferensi Radio Per Kuat Medan Sinyal?", "id": "Tingkat Interferensi Radio (RIV)." },
    { "en": "Rasio Medan Listrik Di Permukaan Tanah?", "id": "Gradien Tegangan Permukaan." },
    { "en": "Rasio Medan Magnet Di Bawah Jalur Transmisi?", "id": "Kepadatan Fluks Magnetik." },
    { "en": "Rasio Induktansi Urutan Nol Per Urutan Positif?", "id": "Rasio Impedansi Urutan." },
    { "en": "Rasio Resistansi Tower Footing Per Resistivitas Tanah?", "id": "Efektivitas Pentanahan." },
    { "en": "Rasio Arus Petir Terbagi Per Jalur?", "id": "Distribusi Arus Petir." },
    { "en": "Rasio Probabilitas Sambaran Langsung Per Sambaran Balik?", "id": "Mekanisme Petir." },
    { "en": "Rasio Amplitudo Gelombang Pantul Per Gelombang Datang?", "id": "Koefisien Refleksi Jalur." },
    { "en": "Rasio Amplitudo Gelombang Diteruskan Per Gelombang Datang?", "id": "Koefisien Refraksi Jalur." },
    { "en": "Rasio Panjang Gelombang Per Ukuran Objek?", "id": "Rezim Hamburan (Rayleigh/Mie)." },
    { "en": "Rasio Frekuensi Plasma Per Frekuensi Gelombang?", "id": "Propagasi Ionosfer." },
    { "en": "Rasio Kepadatan Elektron Maksimum Per Ketinggian?", "id": "Profil Lapisan Ionosfer." },
    { "en": "Rasio Frekuensi Kritis Per Sudut Insiden?", "id": "Frekuensi Penggunaan Maksimum (MUF)." },
    { "en": "Rasio Frekuensi Operasi Per Frekuensi Kritis?", "id": "Margin Propagasi." },
    { "en": "Rasio Jumlah Lompatan Per Jarak?", "id": "Mode Propagasi Gelombang Langit." },
    { "en": "Rasio Atenuasi Gelombang Tanah Per Jarak?", "id": "Konduktivitas Tanah." },
    { "en": "Rasio Tinggi Efektif Bumi Per Jari-jari Aktual?", "id": "Faktor K Bumi." },
    { "en": "Rasio Jarak Horison Radio Per Jarak Optik?", "id": "Pembiasan Atmosfer." },
    { "en": "Rasio Daya Sinyal Per Ambang Batas Penerima?", "id": "Margin Link." },
    { "en": "Rasio Ketersediaan Link Per Total Waktu?", "id": "Keandalan Link." },
    { "en": "Rasio Fading Cepat Per Fading Lambat?", "id": "Karakteristik Kanal." },
    { "en": "Rasio Delay Spread Per Durasi Simbol?", "id": "Interferensi Antar Simbol (ISI)." },
    { "en": "Rasio Pergeseran Doppler Per Bandwidth Sinyal?", "id": "Penyebaran Doppler." },
    { "en": "Rasio Koherensi Bandwidth Per Laju Simbol?", "id": "Kanal Frekuensi Selektif." },
    { "en": "Rasio Koherensi Waktu Per Durasi Simbol?", "id": "Kanal Waktu Bervariasi." },
    { "en": "Rasio Jumlah Jalur Resolvable Per Jarak?", "id": "Kepadatan Multipath." },
    { "en": "Rasio Energi Sinyal Per Bit?", "id": "Energi Bit (Eb)." },
    { "en": "Rasio Daya Derau Per Satuan Bandwidth?", "id": "Kepadatan Spektral Derau (N0)." },
    { "en": "Rasio Bandwidth Nyquist Per Laju Simbol?", "id": "Faktor Roll-Off." },
    { "en": "Rasio Jumlah Antena Pemancar Per Penerima?", "id": "Konfigurasi MIMO." },
    { "en": "Rasio Laju Data Spasial Per Pengguna?", "id": "Throughput Pengguna." },
    { "en": "Rasio Total Laju Data Per Luas Sel?", "id": "Kapasitas Area Spektral." },
    { "en": "Rasio Jumlah Pengguna Per Sel?", "id": "Pemuatan Sel." },
    { "en": "Rasio Waktu Handoff Per Durasi Panggilan?", "id": "Frekuensi Handoff." },
    { "en": "Rasio Probabilitas Pemblokiran Panggilan Per Beban Lalu Lintas?", "id": "Kualitas Layanan (QoS)." },
    { "en": "Rasio Daya Uplink Per Daya Downlink?", "id": "Keseimbangan Link Daya." },
    { "en": "Rasio Jangkauan Sel Per Kepadatan Pengguna?", "id": "Perencanaan Sel." },
    { "en": "Rasio Penggunaan Kembali Frekuensi Per Jumlah Sel?", "id": "Faktor Penggunaan Kembali Frekuensi." },
    { "en": "Rasio Daya Interferensi Co-Channel Per Daya Sinyal?", "id": "C/I (Carrier-to-Interference Ratio)." },
    { "en": "Rasio Daya Kanal Sebelah Per Daya Kanal Utama?", "id": "ACPR (Adjacent Channel Power Ratio)." },
    { "en": "Rasio Kesalahan Vektor Magnitudo Per Magnitudo Referensi?", "id": "EVM (Error Vector Magnitude)." },
    { "en": "Rasio Amplitudo Kuadratur Per Amplitudo In-phase?", "id": "Ketidakseimbangan I/Q." },
    { "en": "Rasio Kebocoran Osilator Lokal Ke Output?", "id": "Kebocoran LO." },
    { "en": "Rasio Penekanan Sideband Yang Tidak Diinginkan?", "id": "Penekanan Sideband." },
    { "en": "Rasio Titik Potong Orde Ketiga Per Rentang Dinamis?", "id": "Linearitas Sistem." },
    { "en": "Rasio Titik Kompresi 1dB Per Daya Output Maksimum?", "id": "Headroom Linearitas." },
    { "en": "Rasio Rentang Pengaturan Gain Per Langkah Gain?", "id": "Resolusi Kontrol Gain." },
    { "en": "Rasio Ketidakcocokan Amplitudo Per Fasa (Beamforming)?", "id": "Kalibrasi Array." },
    { "en": "Rasio Kepadatan Elemen Antena Per Panjang Gelombang?", "id": "Spacing Array." },
    { "en": "Rasio Waktu Nyala Per Waktu Mati (Radar)?", "id": "PRF (Pulse Repetition Frequency)." },
    { "en": "Rasio Jarak Jelas Maksimum Per PRF?", "id": "Ambiguitas Jarak." },
    { "en": "Rasio Kecepatan Jelas Maksimum Per PRF?", "id": "Ambiguitas Doppler." },
    { "en": "Rasio Bandwidth Radar Per Durasi Pulsa?", "id": "Produk Waktu-Bandwidth." },
    { "en": "Rasio Luas Efektif Antena Per Panjang Gelombang Kuadrat?", "id": "Gain Apertur." },
    { "en": "Rasio Daya Terhambur Kembali Per Kepadatan Daya Insiden?", "id": "Penampang Lintang Radar (RCS)." },
    { "en": "Rasio SNR Terdeteksi Per SNR Ambang Batas?", "id": "Defleksi." },
    { "en": "Rasio Jumlah Pulsa Terintegrasi Per Waktu?", "id": "Waktu Integrasi." },
    { "en": "Rasio Rugi-rugi Atmosfer Per Jarak?", "id": "Atenuasi Dua Arah." },
    { "en": "Rasio Rugi-rugi Sistem Per Komponen?", "id": "Anggaran Rugi-rugi (Loss Budget)." },
    { "en": "Rasio Kepadatan Spektral Clutter Per Kepadatan Spektral Derau?", "id": "Rasio Clutter-to-Noise (CNR)." },
    { "en": "Rasio Daya Sinyal Per Daya Clutter?", "id": "Rasio Sinyal-to-Clutter (SCR)." },
    { "en": "Rasio Perbaikan SCR Per Sistem MTI?", "id": "Faktor Perbaikan MTI." },
    { "en": "Rasio Kecepatan Buta Per PRF?", "id": "Kecepatan Buta." },
    { "en": "Rasio Kepadatan Daya Diizinkan Per Jarak?", "id": "Batas Paparan Radiasi." },
    { "en": "Rasio Jumlah Elemen Array Per Sudut Pemindaian?", "id": "Agilitas Berkas." },
    { "en": "Rasio Bandwidth Doppler Per Resolusi Doppler?", "id": "Jumlah Sel Doppler." },
    { "en": "Rasio Waktu Tinggal Berkas Per Target?", "id": "Waktu Iluminasi." },
    { "en": "Rasio Daya Jamming Per Daya Sinyal?", "id": "J/S (Jammer-to-Signal Ratio)." },
    { "en": "Rasio Bandwidth Jamming Per Bandwidth Sinyal?", "id": "Faktor Burn-through." },
    { "en": "Rasio Daya Chaff Per Penampang Lintang Target?", "id": "Efektivitas Chaff." },
    { "en": "Rasio Probabilitas Intersep Per Waktu?", "id": "Kerentanan Intersep." },
    { "en": "Rasio Amplitudo Tertinggi Per Rata-rata (OFDM)?", "id": "PAPR (Peak-to-Average Power Ratio)." },
    { "en": "Rasio Jumlah Subcarrier Data Per Total Subcarrier?", "id": "Efisiensi Subcarrier." },
    { "en": "Rasio Panjang Awalan Siklik Per Durasi Simbol?", "id": "Overhead Awalan Siklik." },
    { "en": "Rasio Jendela Waktu FFT Per Waktu Simbol?", "id": "Sinkronisasi Waktu OFDM." },
    { "en": "Rasio Kesalahan Frekuensi Pembawa Per Jarak Subcarrier?", "id": "Interferensi Antar Pembawa (ICI)." },
    { "en": "Rasio Estimasi Kanal Per Waktu Koherensi?", "id": "Akurasi Estimasi Kanal." },
    { "en": "Rasio Jumlah Bit Pilot Per Bit Data?", "id": "Overhead Pilot." },
    { "en": "Rasio Daya Pilot Per Daya Data?", "id": "Peningkatan Daya Pilot." },
    { "en": "Rasio Jumlah Aliran Spasial Per Pengguna?", "id": "Multiplexing Spasial." },
    { "en": "Rasio Throughput Puncak Per Throughput Rata-rata?", "id": "Burstiness Lalu Lintas." },
    { "en": "Rasio Penundaan Propagasi Per Penundaan Pemrosesan?", "id": "Leher Botol Latensi." },
    { "en": "Rasio Ukuran Antrian Per Laju Kedatangan Paket?", "id": "Penundaan Antrian." },
    { "en": "Rasio Beban CPU Per Kapasitas CPU?", "id": "Utilisasi CPU." },
    { "en": "Rasio Penggunaan Memori Per Total Memori?", "id": "Utilisasi Memori." },
    { "en": "Rasio I/O Bandwidth Terpakai Per Total Bandwidth?", "id": "Utilisasi I/O." },
    { "en": "Rasio Konsumsi Daya Per Kinerja?", "id": "Kinerja Per Watt." },
    { "en": "Rasio Biaya Per Kinerja?", "id": "Rasio Harga-Kinerja." },
    { "en": "Rasio Waktu Aktif Per Total Waktu (Daya)?", "id": "Siklus Tugas Daya." },
    { "en": "Rasio Arus Tidur Per Arus Aktif?", "id": "Rasio Hemat Daya." },
    { "en": "Rasio Waktu Bangun Per Waktu Tidur?", "id": "Overhead Waktu Bangun." },
    { "en": "Rasio Ukuran Kode Per Memori Flash?", "id": "Jejak Kode (Code Footprint)." },
    { "en": "Rasio Penggunaan RAM Per Total RAM?", "id": "Jejak RAM (RAM Footprint)." },
    { "en": "Rasio Waktu Eksekusi Terburuk Per Rata-rata?", "id": "Variasi Waktu Eksekusi." },
    { "en": "Rasio Deadline Terlewat Per Total Tugas?", "id": "Tingkat Kegagalan Real-time." },
    { "en": "Rasio Prioritas Tugas Per Kepentingan?", "id": "Skema Prioritas." },
    { "en": "Rasio Waktu Komputasi Per Periode Tugas?", "id": "Utilisasi CPU Tugas." },
    { "en": "Rasio Waktu Tunggu Sumber Daya Per Waktu Eksekusi?", "id": "Penundaan Pemblokiran." },
    { "en": "Rasio Kecepatan Prosesor Per Kecepatan Memori?", "id": "Leher Botol Memori." },
    { "en": "Rasio Lebar Bus Data Per Lebar Register CPU?", "id": "Arsitektur Bus." },
    { "en": "Rasio Ukuran Cache L1 Per L2 Per L3?", "id": "Hirarki Cache." },
    { "en": "Rasio Penalti Miss Cache Per Waktu Akses Hit?", "id": "Overhead Miss Cache." },
    { "en": "Rasio Jumlah Stage Pipeline Per Frekuensi Clock?", "id": "Kedalaman Pipeline." },
    { "en": "Rasio Stall Pipeline Per Total Siklus?", "id": "Hazard Pipeline." },
    { "en": "Rasio Prediksi Cabang Benar Per Total Cabang?", "id": "Akurasi Prediktor Cabang." },
    { "en": "Rasio Instruksi Dijalankan Per Siklus?", "id": "IPC (Instructions Per Cycle)." },
    { "en": "Rasio Operasi Floating Point Per Detik?", "id": "FLOPS (Floating Point Operations Per Second)." },
    { "en": "Rasio Jumlah Core Per Konsumsi Daya?", "id": "Efisiensi Multi-Core." },
    { "en": "Rasio Thread Per Core?", "id": "Hyper-Threading/SMT." },
    { "en": "Rasio Kinerja Single-Thread Per Multi-Thread?", "id": "Hukum Amdahl." },
    { "en": "Rasio Peningkatan Kinerja Per Jumlah Prosesor?", "id": "Peningkatan Skalabilitas." },
    { "en": "Rasio Komunikasi Antar Prosesor Per Komputasi?", "id": "Overhead Komunikasi." },
    { "en": "Rasio Bandwidth Memori Per Core?", "id": "Intensitas Memori." },
    { "en": "Rasio Latensi Akses Memori Lokal Per Jauh?", "id": "Faktor NUMA." },
    { "en": "Rasio Penggunaan Energi Per Operasi?", "id": "Efisiensi Energi." },
    { "en": "Rasio Kebocoran Daya Per Daya Total?", "id": "Daya Statis." },
    { "en": "Rasio Daya Pensaklaran Per Daya Total?", "id": "Daya Dinamis." },
    { "en": "Rasio Tegangan Operasi Per Tegangan Ambang?", "id": "Skala Tegangan." },
    { "en": "Rasio Frekuensi Operasi Per Tegangan?", "id": "Skala Frekuensi-Tegangan Dinamis." },
    { "en": "Rasio Luas Area Per Fungsi?", "id": "Efisiensi Area Die." },
    { "en": "Rasio Biaya Mask Per Total Biaya Produksi?", "id": "Biaya NRE (Non-Recurring Engineering)." },
    { "en": "Rasio Biaya Per Wafer Per Jumlah Die?", "id": "Biaya Per Die." },
    { "en": "Rasio Waktu Desain Per Kompleksitas?", "id": "Produktivitas Desain." },
    { "en": "Rasio Waktu Verifikasi Per Waktu Desain?", "id": "Upaya Verifikasi." },
    { "en": "Rasio Bug Ditemukan Per Baris Kode?", "id": "Kepadatan Cacat." },
    { "en": "Rasio Bug Yang Lolos Per Total Bug?", "id": "Efektivitas Pengujian." },
    { "en": "Rasio Jumlah Transistor Per Gerbang Logika?", "id": "Kompleksitas Gerbang." },
    { "en": "Rasio Jumlah Metal Layer Per Teknologi Proses?", "id": "Kepadatan Interkoneksi." },
    { "en": "Rasio Pitch Interkoneksi Per Lebar Jalur?", "id": "Faktor Pengepakan." },
    { "en": "Rasio Kapasitansi Interkoneksi Per Panjang?", "id": "Kapasitansi Parasitik." },
    { "en": "Rasio Resistansi Interkoneksi Per Panjang?", "id": "Resistansi Jalur." },
    { "en": "Rasio Penundaan RC Interkoneksi Per Penundaan Gerbang?", "id": "Dominasi Interkoneksi." },
    { "en": "Rasio Arus Elektromigrasi Per Batas Arus?", "id": "Keandalan Interkoneksi." },
    { "en": "Rasio Crosstalk Per Ayunan Sinyal?", "id": "Integritas Sinyal." },
    { "en": "Rasio Ground Bounce Per Tegangan Catu Daya?", "id": "Integritas Daya." },
    { "en": "Rasio Impedansi Jaringan Distribusi Daya Per Target?", "id": "PDN (Power Distribution Network) Impedance." },
    { "en": "Rasio Kapasitansi Decoupling Per Arus Transien?", "id": "Desain Kapasitansi Decoupling." },
    { "en": "Rasio Arus Bocor Gerbang Per Arus Aktif?", "id": "Konsumsi Daya Statis." },
    { "en": "Rasio Tegangan Ambang Per Variasi Proses?", "id": "Variabilitas Proses." },
    { "en": "Rasio Kinerja Chip Cepat Per Lambat?", "id": "Sebaran Proses (Process Corner)." },
    { "en": "Rasio Chip Fungsional Per Total Chip Di Wafer?", "id": "Yield Wafer." },
    { "en": "Rasio Cacat Per Luas Area?", "id": "Kepadatan Cacat." },
    { "en": "Rasio Ukuran Die Per Ukuran Wafer?", "id": "Jumlah Die Per Wafer." },
    { "en": "Rasio Biaya Pengujian Per Total Biaya?", "id": "Overhead Pengujian." },
    { "en": "Rasio Cakupan Kesalahan Pengujian?", "id": "Cakupan Pengujian (Test Coverage)." },
    { "en": "Rasio Pola Uji Per Jumlah Vektor?", "id": "Panjang Vektor Uji." },
    { "en": "Rasio Waktu Uji Per Perangkat?", "id": "Throughput Pengujian." },
    { "en": "Rasio Perangkat Gagal Per Total Perangkat?", "id": "Tingkat Pengembalian (Return Rate)." },
    { "en": "Rasio Biaya Garansi Per Pendapatan?", "id": "Biaya Kualitas." },
    { "en": "Rasio Jumlah Jalur I/O Per Luas Die?", "id": "Kepadatan I/O." },
    { "en": "Rasio Kawat Bonding Per Pad?", "id": "Desain Bonding." },
    { "en": "Rasio Luas Die Per Luas Kemasan?", "id": "Efisiensi Kemasan." },
    { "en": "Rasio Disipasi Daya Kemasan Per Kenaikan Suhu?", "id": "Kinerja Termal Kemasan." },
    { "en": "Rasio Stres Mekanis Per Kekuatan Kemasan?", "id": "Keandalan Mekanis." },
    { "en": "Rasio Penyerapan Kelembaban Per Waktu?", "id": "Sensitivitas Kelembaban." },
    { "en": "Rasio Emisi Alpha Per Waktu?", "id": "Tingkat Soft Error." },
    { "en": "Rasio Probabilitas Latch-up Per Tegangan Pemicu?", "id": "Kekebalan Latch-up." },
    { "en": "Rasio Kekuatan ESD Per Tegangan Uji?", "id": "Rating ESD." },
    { "en": "Rasio Kecerahan LED Per Arus Maju?", "id": "Efisiensi LED." },
    { "en": "Rasio Penurunan Kecerahan Per Waktu?", "id": "Degradasi LED." },
    { "en": "Rasio Pergeseran Warna Per Suhu?", "id": "Stabilitas Warna." },
    { "en": "Rasio Lebar Spektral Per Panjang Gelombang Puncak?", "id": "Kemurnian Warna." },
    { "en": "Rasio Sudut Pandang Per Kecerahan?", "id": "Pola Radiasi LED." },
    { "en": "Rasio Responsivitas Fotodioda Per Panjang Gelombang?", "id": "Respons Spektral." },
    { "en": "Rasio Arus Sinyal Per Arus Gelap?", "id": "Rentang Dinamis Fotodioda." },
    { "en": "Rasio Waktu Naik Fotodioda Per Bandwidth?", "id": "Kecepatan Respon." },
    { "en": "Rasio Daya Laser Output Per Arus Input?", "id": "Efisiensi Slope." },
    { "en": "Rasio Arus Ambang Per Suhu?", "id": "Karakteristik Suhu Laser." },
    { "en": "Rasio Lebar Garis Spektral Laser?", "id": "Koherensi." },
    { "en": "Rasio Divergensi Berkas Laser?", "id": "Kualitas Berkas." },
    { "en": "Rasio Daya Modus Utama Per Modus Samping?", "id": "SMSR (Side-Mode Suppression Ratio)." },
    { "en": "Rasio Intensitas Derau Relatif Laser?", "id": "RIN (Relative Intensity Noise)." },
    { "en": "Rasio Atenuasi Serat Optik Per Panjang?", "id": "Koefisien Atenuasi." },
    { "en": "Rasio Dispersi Kromatik Per Panjang?", "id": "Dispersi Material." },
    { "en": "Rasio Dispersi Pemandu Gelombang Per Panjang?", "id": "Dispersi Pemandu Gelombang." },
    { "en": "Rasio Apertur Numerik Per Indeks Bias?", "id": "Sudut Penerimaan." },
    { "en": "Rasio Diameter Inti Per Diameter Cladding?", "id": "Dimensi Serat." },
    { "en": "Rasio Rugi-rugi Sambungan Per Sambungan?", "id": "Rugi-rugi Penyambungan (Splice Loss)." },
    { "en": "Rasio Rugi-rugi Konektor Per Konektor?", "id": "Rugi-rugi Konektor." },
    { "en": "Rasio Pantulan Balik Optik?", "id": "Optical Return Loss (ORL)." },
    { "en": "Rasio Daya Tersebar Per Daya Insiden?", "id": "Hamburan Rayleigh." },
    { "en": "Rasio Daya Optik Maksimum Per Batas Non-linear?", "id": "Ambang Batas Non-linear." },
    { "en": "Rasio Efek Kerr Per Panjang Serat?", "id": "Modulasi Diri Fasa (SPM)." },
    { "en": "Rasio Efek Kerr Antar Kanal?", "id": "Modulasi Silang Fasa (XPM)." },
    { "en": "Rasio Pencampuran Empat Gelombang?", "id": "Efisiensi FWM (Four-Wave Mixing)." },
    { "en": "Rasio Hamburan Brillouin Terstimulasi?", "id": "Ambang Batas SBS." },
    { "en": "Rasio Hamburan Raman Terstimulasi?", "id": "Ambang Batas SRS." },
    { "en": "Rasio OSNR (Optical Signal-to-Noise Ratio)?", "id": "Kualitas Sinyal Optik." },
    { "en": "Rasio Faktor-Q Per BER Optik?", "id": "Estimasi Kinerja." },
    { "en": "Rasio Penguatan EDFA Per Daya Pompa?", "id": "Efisiensi Konversi Daya." },
    { "en": "Rasio Noise Figure EDFA?", "id": "Karakteristik Derau Penguat Optik." },
    { "en": "Rasio Riak Penguatan Per Rentang Panjang Gelombang?", "id": "Kemerataan Penguatan." },
    { "en": "Rasio Isolasi Antar Port (WDM)?", "id": "Crosstalk Kanal." },
    { "en": "Rasio Lebar Pita Kanal Per Jarak Kanal?", "id": "Efisiensi Spektral WDM." },
    { "en": "Rasio Penalti Daya Per Dispersi?", "id": "Penalti Dispersi." },
    { "en": "Rasio Penalti Daya Per Efek Non-linear?", "id": "Penalti Non-linear." },
    { "en": "Rasio Jangkauan Per Laju Data?", "id": "Produk Laju-Jarak." },
    { "en": "Rasio Efisiensi Modulasi (Bit/Simbol)?", "id": "Format Modulasi." },
    { "en": "Rasio Redundansi FEC Per Laju Data?", "id": "Overhead FEC." },
    { "en": "Rasio Gain Pengkodean FEC?", "id": "Net Coding Gain (NCG)." },
    { "en": "Rasio Tegangan Tembus Per Jarak (Gas)?", "id": "Hukum Paschen." },
    { "en": "Rasio Arus Pelepasan Per Tekanan Gas?", "id": "Karakteristik Pelepasan Gas." },
    { "en": "Rasio Emisi Sekunder Per Ion Primer?", "id": "Koefisien Emisi Sekunder." },
    { "en": "Rasio Arus Plasma Per Kepadatan Plasma?", "id": "Frekuensi Plasma." },
    { "en": "Rasio Panjang Debye Per Ukuran Plasma?", "id": "Kriteria Plasma." },
    { "en": "Rasio Frekuensi Tumbukan Per Frekuensi Giromagnetik?", "id": "Magnetisasi Plasma." },
    { "en": "Rasio Tekanan Kinetik Per Tekanan Magnetik?", "id": "Beta Plasma." },
    { "en": "Rasio Kecepatan Aliran Per Kecepatan Alfven?", "id": "Nomor Mach Alfven." },
    { "en": "Rasio Jari-jari Larmor Per Skala Panjang?", "id": "Efek Orbit Terbatas." },
    { "en": "Rasio Konduktivitas Paralel Per Tegak Lurus?", "id": "Anisotropi Konduktivitas." },
    { "en": "Rasio Waktu Penahanan Energi Per Waktu Pemanasan?", "id": "Kriteria Lawson (Fusi)." },
    { "en": "Rasio Daya Fusi Per Daya Input?", "id": "Penguatan Energi Fusi (Q)." },
    { "en": "Rasio Tekanan Termal Per Tekanan Degenerasi?", "id": "Parameter Degenerasi." },
    { "en": "Rasio Energi Fermi Per Energi Termal?", "id": "Suhu Fermi." },
    { "en": "Rasio Konduktivitas Termal Per Konduktivitas Listrik?", "id": "Hukum Wiedemann-Franz." },
    { "en": "Rasio Tegangan Hall Per Arus Dan Medan Magnet?", "id": "Koefisien Hall." },
    { "en": "Rasio Tegangan Termoelektrik Per Perbedaan Suhu?", "id": "Koefisien Seebeck." },
    { "en": "Rasio Panas Peltier Per Arus?", "id": "Koefisien Peltier." },
    { "en": "Rasio Gradien Suhu Per Arus Dan Medan Magnet?", "id": "Efek Nernst." },
    { "en": "Rasio Perubahan Resistansi Per Medan Magnet?", "id": "Magnetoresistansi." },
    { "en": "Rasio Polarisasi Spin Per Total Elektron?", "id": "Polarisasi Spin." },
    { "en": "Rasio Torsi Transfer Spin Per Arus?", "id": "Efisiensi Transfer Spin." },
    { "en": "Rasio Magnetoresistansi Tunnel (TMR)?", "id": "Efek TMR." },
    { "en": "Rasio Magnetoresistansi Raksasa (GMR)?", "id": "Efek GMR." },
    { "en": "Rasio Konduktansi Per Kuantum Konduktansi?", "id": "Konduktansi Kuantum Hall." },
    { "en": "Rasio Suhu Superkonduktor Kritis Per Suhu Debye?", "id": "Teori BCS." },
    { "en": "Rasio Fluks Kuantum Per Medan Magnet?", "id": "Flukson." },
    { "en": "Rasio Penetrasi London Per Panjang Koherensi?", "id": "Parameter Ginzburg-Landau." },
    { "en": "Rasio Arus Kritis Josephson Per Arus Normal?", "id": "Karakteristik Sambungan Josephson." },
    { "en": "Rasio Energi Celah Superkonduktor Per Suhu Kritis?", "id": "Rasio Celah BCS." },
    { "en": "Rasio Massa Efektif Elektron Per Massa Diam?", "id": "Struktur Pita Energi." },
    { "en": "Rasio Vektor Gelombang Fermi Per Zona Brillouin?", "id": "Permukaan Fermi." },
    { "en": "Rasio Kecepatan Suara Per Kecepatan Fermi?", "id": "Interaksi Elektron-Fonon." },
    { "en": "Rasio Jumlah Fonon Per Modus Getaran?", "id": "Populasi Fonon." },
    { "en": "Rasio Kapasitas Panas Elektronik Per Total?", "id": "Kontribusi Elektronik." },
    { "en": "Rasio Tegangan Output Per Tegangan Input (Hall)?", "id": "Penguatan Hall." },
    { "en": "Rasio Resistansi Hall Per Jumlah Lapisan?", "id": "Konstanta Von Klitzing." },
    { "en": "Rasio Arus Pinggir Per Total Arus (Quantum Hall)?", "id": "Mode Pinggir." },
    { "en": "Rasio Muatan Fraksional Per Muatan Elektron?", "id": "Efek Quantum Hall Fraksional." },
    { "en": "Rasio Hamburan Balik Per Total Hamburan?", "id": "Transmisi Balistik." },
    { "en": "Rasio Panjang Lintasan Bebas Rata-rata Per Ukuran Perangkat?", "id": "Rezim Transport." },
    { "en": "Rasio Waktu Relaksasi Momentum Per Waktu Tumbukan?", "id": "Proses Hamburan." },
    { "en": "Rasio Kepadatan Keadaan Di Dekat Tepi Pita?", "id": "Singularitas Van Hove." },
    { "en": "Rasio Massa Efektif Tembus Rintangan?", "id": "Massa Tunneling." },
    { "en": "Rasio Probabilitas Transmisi Per Energi Partikel?", "id": "Koefisien Transmisi Tunneling." },
    { "en": "Rasio Arus Tunneling Per Kepadatan Keadaan?", "id": "Spektroskopi Tunneling." },
    { "en": "Rasio Waktu Hidup Keadaan Tereksitasi Per Periode Rabi?", "id": "Osilasi Rabi." },
    { "en": "Rasio Laju Dekohorensi Per Laju Operasi Kuantum?", "id": "Fidelitas Gerbang Kuantum." },
    { "en": "Rasio Waktu Komputasi Kuantum Per Klasik?", "id": "Percepatan Kuantum." },
    { "en": "Rasio Jumlah Qubit Fisik Per Qubit Logis?", "id": "Overhead Koreksi Kesalahan Kuantum." },
    { "en": "Rasio Ambang Batas Kesalahan Per Tingkat Kesalahan Fisik?", "id": "Teorema Ambang Batas." },
    { "en": "Rasio Waktu Relaksasi Energi (T1)?", "id": "Peluruhan Amplitudo." },
    { "en": "Rasio Waktu Relaksasi Fasa (T2)?", "id": "Peluruhan Fasa." },
    { "en": "Rasio Interaksi Qubit Per Frekuensi Qubit?", "id": "Rejim Kopling." },
    { "en": "Rasio Kekuatan Pengukuran Per Laju Peluruhan?", "id": "Efisiensi Pengukuran." },
    { "en": "Rasio Jumlah Simpul Per Kedalaman Sirkuit (Kuantum)?", "id": "Volume Kuantum." },
    { "en": "Rasio Keterkaitan (Entanglement) Per Keadaan Produk?", "id": "Ukuran Keterkaitan." },
    { "en": "Rasio Fidelitas Keadaan Per Keadaan Ideal?", "id": "Fidelitas Keadaan." },
    { "en": "Rasio Fidelitas Proses Per Proses Ideal?", "id": "Fidelitas Proses." },
    { "en": "Rasio Informasi Saling Per Entropi?", "id": "Korelasi Kuantum." },
    { "en": "Rasio Kekuatan Medan Listrik Per Frekuensi Kuadrat?", "id": "Parameter Ponderomotif." },
    { "en": "Rasio Ukuran Molekul Per Panjang Gelombang?", "id": "Hamburan Rayleigh." },
    { "en": "Rasio Intensitas Terhambur Per Polarisasi?", "id": "Rasio Depolarisasi." },
    { "en": "Rasio Penampang Serapan Per Penampang Hamburan?", "id": "Efisiensi Serapan." },
    { "en": "Rasio Gaya Radiasi Per Gaya Gravitasi (Bintang)?", "id": "Batas Eddington." },
    { "en": "Rasio Ukuran Bintik Bintang Per Luas Permukaan?", "id": "Cakupan Bintik Bintang." },
    { "en": "Rasio Aktivitas Magnetik Per Siklus Matahari?", "id": "Siklus Aktivitas." },
    { "en": "Rasio Kecepatan Angin Matahari Per Kecepatan Lepas?", "id": "Akselerasi Angin Matahari." },
    { "en": "Rasio Tekanan Dinamis Angin Matahari Per Tekanan Magnetik?", "id": "Lokasi Magnetopause." },
    { "en": "Rasio Frekuensi Giromagnetik Elektron Per Frekuensi Plasma?", "id": "Magnetisasi Magnetosfer." },
    { "en": "Rasio Arus Birkeland Per Kepadatan Arus Total?", "id": "Kopling Magnetosfer-Ionosfer." },
    { "en": "Rasio Energi Partikel Sabuk Radiasi?", "id": "Spektrum Energi Van Allen." },
    { "en": "Rasio Presipitasi Partikel Per Partikel Terperangkap?", "id": "Kerugian Sabuk Radiasi." },
    { "en": "Rasio Rekoneksi Magnetik Per Laju Difusi?", "id": "Nomor Lundquist." },
    { "en": "Rasio Energi Termal Per Energi Diam?", "id": "Suhu Relativistik." },
    { "en": "Rasio Jari-jari Schwarzschild Per Jari-jari Aktual?", "id": "Kompak Benda." },
    { "en": "Rasio Momentum Sudut Per Massa Kuadrat?", "id": "Parameter Spin Kerr." },
    { "en": "Rasio Energi Yang Diradiasikan Per Massa Diam?", "id": "Efisiensi Akresi." },
    { "en": "Rasio Pergeseran Merah Gravitasi Per Jarak?", "id": "Potensial Gravitasi." },
    { "en": "Rasio Penundaan Waktu Shapiro?", "id": "Pelengkungan Ruang-Waktu." },
    { "en": "Rasio Pergeseran Merah Kosmologis Per Jarak?", "id": "Konstanta Hubble." },
    { "en": "Rasio Kepadatan Aktual Per Kepadatan Kritis Semesta?", "id": "Parameter Kepadatan Omega." },
    { "en": "Rasio Kepadatan Materi Per Kepadatan Energi Gelap?", "id": "Komposisi Semesta." },
    { "en": "Rasio Kepadatan Baryon Per Kepadatan Foton?", "id": "Rasio Baryon-Foton." },
    { "en": "Rasio Fluktuasi Suhu CMB Per Suhu Rata-rata?", "id": "Anisotropi CMB." },
    { "en": "Rasio Puncak Akustik Ganjil Per Genap (CMB)?", "id": "Kandungan Baryon." },
    { "en": "Rasio Amplitudo Skalar Per Tensor (Inflasi)?", "id": "Rasio Tensor-ke-Skalar." },
    { "en": "Rasio Jumlah Galaksi Per Volume?", "id": "Fungsi Massa Halo." },
    { "en": "Rasio Kecerahan Galaksi Per Massa?", "id": "Rasio Massa-ke-Cahaya." },
    { "en": "Rasio Laju Pembentukan Bintang Per Massa Gas?", "id": "Hukum Schmidt-Kennicutt." },
    { "en": "Rasio Massa Lubang Hitam Per Massa Tonjolan Galaksi?", "id": "Relasi M-Sigma." },
    { "en": "Rasio Metalik Gas Per Usia Bintang?", "id": "Evolusi Kimia Galaksi." },
    { "en": "Rasio Lebar Garis Emisi Per Pergeseran Merah?", "id": "Efek Gunn-Peterson." },
    { "en": "Rasio Jumlah Lensa Gravitasi Per Sumber?", "id": "Optik Lensa Gravitasi." },
    { "en": "Rasio Tegangan Geser Per Laju Regangan (Fluida)?", "id": "Viskositas." },
    { "en": "Rasio Gaya Inersia Per Gaya Viskos?", "id": "Nomor Reynolds." },
    { "en": "Rasio Kecepatan Aliran Per Kecepatan Suara?", "id": "Nomor Mach." },
    { "en": "Rasio Gaya Apung Per Gaya Viskos?", "id": "Nomor Grashof." },
    { "en": "Rasio Perpindahan Panas Konveksi Per Konduksi?", "id": "Nomor Nusselt." },
    { "en": "Rasio Difusivitas Momentum Per Difusivitas Termal?", "id": "Nomor Prandtl." },
    { "en": "Rasio Adveksi Per Difusi?", "id": "Nomor Peclet." },
    { "en": "Rasio Tegangan Permukaan Per Gaya Gravitasi?", "id": "Nomor Bond." },
    { "en": "Rasio Gaya Inersia Per Tegangan Permukaan?", "id": "Nomor Weber." },
    { "en": "Rasio Tekanan Dinamis Per Tekanan Hidrostatik?", "id": "Koefisien Tekanan." },
    { "en": "Rasio Gaya Angkat Per Gaya Hambat?", "id": "Rasio Angkat-Hambat (L/D)." },
    { "en": "Rasio Luas Permukaan Per Volume?", "id": "Rasio Permukaan-Volume." },
    { "en": "Rasio Porositas (Volume Rongga Per Total Volume)?", "id": "Porositas." },
    { "en": "Rasio Laju Aliran Massa Per Luas?", "id": "Fluks Massa." },
    { "en": "Rasio Laju Aliran Panas Per Luas?", "id": "Fluks Panas." },
    { "en": "Rasio Konduktivitas Termal Per Kapasitas Panas?", "id": "Difusivitas Termal." },
    { "en": "Rasio Ekspansi Termal Per Perubahan Suhu?", "id": "Koefisien Ekspansi Termal." },
    { "en": "Rasio Regangan Per Tegangan?", "id": "Modulus Young." },
    { "en": "Rasio Regangan Lateral Per Regangan Aksial?", "id": "Rasio Poisson." },
    { "en": "Rasio Tegangan Geser Per Regangan Geser?", "id": "Modulus Geser." },
    { "en": "Rasio Tegangan Per Perubahan Volume Relatif?", "id": "Modulus Bulk." },
    { "en": "Rasio Tegangan Maksimum Sebelum Patah?", "id": "Kekuatan Tarik Ultimate." },
    { "en": "Rasio Tegangan Saat Mulai Deformasi Plastis?", "id": "Kekuatan Luluh." },
    { "en": "Rasio Energi Absorpsi Per Volume (Impak)?", "id": "Ketangguhan." },
    { "en": "Rasio Ketahanan Terhadap Goresan Dan Abrasi?", "id": "Kekerasan." },
    { "en": "Rasio Batas Kelelahan Per Kekuatan Tarik?", "id": "Rasio Daya Tahan." },
    { "en": "Rasio Perambatan Retak Per Siklus Beban?", "id": "Hukum Paris." },
    { "en": "Rasio Massa Per Volume?", "id": "Kepadatan (Densitas)." },
    { "en": "Rasio Berat Per Volume?", "id": "Berat Jenis." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
