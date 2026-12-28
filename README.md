<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AOSB İtfaiye Dijital Komuta</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        /* TÜM SİTEYİ KAPSAYAN ANA TASARIM */
        html, body {
            margin: 0; padding: 0; min-height: 100vh;
            background: #0a0a0a; /* Koyu metalik temel */
            font-family: 'Orbitron', 'Segoe UI', sans-serif; /* Teknolojik font */
        }

        /* DİNAMİK ARKA PLAN: İtfaiye Dokusu ve Görsel */
        body {
            background: 
                linear-gradient(rgba(0, 0, 0, 0.85), rgba(180, 0, 0, 0.4)),
                url('https://images.unsplash.com/photo-1516567727245-ad8c68f3ec93?auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            justify-content: center;
        }

        /* KOMUTA PANELİ ÇERÇEVESİ */
        .master-panel {
            width: 100%;
            max-width: 800px;
            min-height: 100vh;
            background: rgba(20, 20, 20, 0.8);
            border-left: 4px solid #d32f2f;
            border-right: 4px solid #d32f2f;
            box-shadow: 0 0 50px rgba(211, 47, 47, 0.4);
            backdrop-filter: blur(10px); /* Arkayı bulanıklaştırır, premium his verir */
            display: flex;
            flex-direction: column;
        }

        /* BANNER - ÜST KISIM */
        .commander-header {
            padding: 40px 20px;
            text-align: center;
            border-bottom: 2px dashed rgba(211, 47, 47, 0.5);
            background: rgba(211, 47, 47, 0.1);
        }

        .commander-header i.fa-fire-extinguisher {
            font-size: 50px;
            color: #ff3333;
            text-shadow: 0 0 15px #ff0000;
            margin-bottom: 15px;
        }

        .commander-header h1 {
            color: #fff;
            margin: 0;
            font-size: 26px;
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        .status-bar {
            background: #d32f2f;
            color: white;
            padding: 5px;
            font-size: 12px;
            text-align: center;
            font-weight: bold;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.6; }
            100% { opacity: 1; }
        }

        /* ARAMA MOTORU KISMI */
        .search-container {
            padding: 30px;
            position: sticky;
            top: 0;
            z-index: 100;
            background: rgba(10, 10, 10, 0.9);
        }

        .search-box {
            position: relative;
            display: flex;
            align-items: center;
        }

        .search-box i {
            position: absolute;
            left: 20px;
            color: #ff3333;
            font-size: 20px;
        }

        #arama {
            width: 100%;
            padding: 18px 18px 18px 60px;
            background: #1a1a1a;
            border: 2px solid #333;
            border-radius: 5px;
            color: #fff;
            font-size: 18px;
            outline: none;
            transition: 0.3s;
        }

        #arama:focus {
            border-color: #ff3333;
            box-shadow: 0 0 15px rgba(255, 51, 51, 0.4);
        }

        /* LİSTE TASARIMI */
        .results-area {
            padding: 20px;
            flex-grow: 1;
        }

        .firma-card {
            background: linear-gradient(145deg, #1e1e1e, #141414);
            border: 1px solid #333;
            margin-bottom: 20px;
            padding: 20px;
            border-radius: 5px;
            position: relative;
            overflow: hidden;
        }

        .firma-card::after {
            content: "";
            position: absolute;
            top: 0; left: 0; width: 5px; height: 100%;
            background: #ff3333;
        }

        .firma-name {
            color: #fff;
            font-size: 18px;
            font-weight: bold;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        .firma-info {
            color: #aaa;
            font-size: 14px;
            margin-bottom: 5px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .firma-info i { color: #ff3333; width: 20px; }

        /* BUTONLAR */
        .action-row {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .btn {
            flex: 1;
            padding: 15px;
            border: none;
            border-radius: 3px;
            color: white;
            font-weight: bold;
            text-decoration: none;
            text-align: center;
            font-size: 14px;
            text-transform: uppercase;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: 0.3s;
        }

        .btn-call { background: #2e7d32; border-bottom: 4px solid #1b5e20; }
        .btn-map { background: #1976d2; border-bottom: 4px solid #0d47a1; }
        .btn:active { transform: translateY(2px); border-bottom-width: 1px; }

        #loading { color: #ff3333; text-align: center; padding: 50px; font-weight: bold; }
    </style>
</head>
<body>

<div class="master-panel">
    <div class="status-bar"><i class="fas fa-satellite"></i> AOSB ACİL DURUM İHBAR HATTI AKTİF - 0322 3943946 - VARDİYA AMİRİ: MURAT ORTAÇ</div>
    
    <div class="commander-header">
        <i class="fas fa-fire-extinguisher"></i>
        <h1>AOSB FİRMALAR EKRANI</h1>
    </div>

    <div class="search-container">
        <div class="search-box">
            <i class="fas fa-crosshairs"></i>
            <input type="text" id="arama" onkeyup="aramaYap()" placeholder="HEDEF FİRMA VEYA BÖLGE ARA...">
        }</div>
    </div>

    <div id="loading"><i class="fas fa-sync fa-spin"></i> VERİLER SENKRONİZE EDİLİYOR...</div>
    <div id="liste" class="results-area"></div>
</div>

<script>
    let firmaVerileri = [];
    
    // Google Sheets ve Entegre Veri Kimlikleri
    const SHEET_ID = '02456ea6-629b-4b2a-8835-9bd8d8db3846'; 
    const URL = `https://docs.google.com/spreadsheets/d/1CZGkxTCLT3Cu4qGBKLNpfm5BSvFK3Ds-8KY7XvLE7g0/gviz/tq?tqx=out:json`;

    // Türkçe karakterleri arama optimizasyonu için standartlaştırma fonksiyonu
    function karakterDuzelt(metin) {
        return metin.toLocaleLowerCase('tr').replace(/ç/g, 'c').replace(/ğ/g, 'g').replace(/ı/g, 'i').replace(/ö/g, 'o').replace(/ş/g, 's').replace(/ü/g, 'u').trim();
    }

    // Google tablosundan güncel verileri çeken asenkron fonksiyon
    async function verileriGetir() {
        try {
            const response = await fetch(URL);
            const text = await response.text();
            
            // Google vizyon API yanıt formatını (JSON) temizleme ve parse etme işlemi
            const data = JSON.parse(text.substring(47, text.length - 2));
            
            firmaVerileri = data.table.rows.map(row => {
                const v = (i) => (row.c[i] && row.c[i].v) ? String(row.c[i].v) : '';
                return { 
                    ad: v(0),   /* Kolon A: Firma Adı */
                    adr: v(1),  /* Kolon B: Adres / Cadde Bilgisi */
                    tel: v(2),  /* Kolon C: Telefon Numarası */
                    loc: v(4)   /* Kolon E: Google Harita Konum Linki */
                };
            }).filter(f => f.ad !== ""); // İsmi boş olan satırları filtrele
            
            document.getElementById('loading').style.display = 'none';
            listeyiGoster(firmaVerileri);
        } catch (e) {
            document.getElementById('loading').innerText = "BAĞLANTI HATASI! GÜNCEL VERİ TABANINA ERİŞİLEMEDİ.";
            console.error("Veri çekme hatası:", e);
        }
    }

    // Listeyi dinamik olarak ekrana basan fonksiyon
    function listeyiGoster(veriler) {
        const liste = document.getElementById("liste");
        liste.innerHTML = "";
        
        if (veriler.length === 0) {
            liste.innerHTML = `<div style="color: #aaa; text-align: center; padding: 20px;">KAYITLI FİRMA BULUNAMADI.</div>`;
            return;
        }

        veriler.forEach(f => {
            const card = document.createElement("div");
            card.className = "firma-card";
            card.innerHTML = `
                <div class="firma-name">${f.ad}</div>
                <div class="firma-info"><i class="fas fa-map-marker-alt"></i> ${f.adr || 'Adres Belirtilmemiş'}</div>
                <div class="action-row">
                    ${f.tel ? `<a href="tel:${f.tel}" class="btn btn-call"><i class="fas fa-phone"></i> ARA</a>` : ''}
                    <a href="https://www.google.com/maps?q=${f.loc}"
target="_blank"
class="btn btn-map">
<i class="fas fa-location-arrow"></i> KONUM
</a>
                </div>
            `;
            liste.appendChild(card);
        });
    }

    // Arama filtreleme fonksiyonu
    function aramaYap() {
        const t = karakterDuzelt(document.getElementById("arama").value);
        const s = firmaVerileri.filter(f => karakterDuzelt(f.ad).includes(t) || karakterDuzelt(f.adr).includes(t));
        listeyiGoster(s);
    }

    // Sayfa yüklendiğinde sistemi tetikle
    verileriGetir();
</script>
</body>
</html>
