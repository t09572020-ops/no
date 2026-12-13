<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>玄牝古美術｜藏品導覽</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-paper: #F6F4EF;
      --ink-dark: #22201E;
      --ink-muted: #66615B;
      --accent-bronze: #8C6D46;
      --border-line: #DCD6CA;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background-color: var(--bg-paper);
      color: var(--ink-dark);
      font-family: 'Noto Serif TC', serif;
      line-height: 1.8;
      padding: 20px 16px 60px;
    }
    .container {
      max-width: 640px;
      margin: 0 auto;
    }
    header {
      text-align: center;
      padding: 12px 0 24px;
      border-bottom: 1px solid var(--border-line);
      margin-bottom: 24px;
    }
    .brand-title {
      font-size: 1.35rem;
      letter-spacing: 0.25em;
      font-weight: 700;
    }
    .brand-sub {
      font-size: 0.75rem;
      color: var(--ink-muted);
      letter-spacing: 0.15em;
      margin-top: 4px;
    }
    .gallery-main {
      width: 100%;
      aspect-ratio: 4 / 3;
      object-fit: cover;
      border-radius: 2px;
      background: #EAE6DF;
      display: block;
    }
    .thumbs {
      display: flex;
      gap: 8px;
      margin-top: 10px;
      overflow-x: auto;
    }
    .thumbs img {
      width: 68px;
      height: 68px;
      object-fit: cover;
      cursor: pointer;
      opacity: 0.6;
      border: 1px solid transparent;
      transition: 0.2s;
    }
    .thumbs img.active {
      opacity: 1;
      border-color: var(--accent-bronze);
    }
    .item-header {
      margin-top: 24px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border-line);
    }
    .item-code {
      font-size: 0.8rem;
      color: var(--accent-bronze);
      letter-spacing: 0.1em;
    }
    .item-name {
      font-size: 1.5rem;
      font-weight: 700;
      margin: 4px 0 12px;
      line-height: 1.4;
    }
    .item-price {
      font-size: 1.25rem;
      font-weight: 600;
      color: var(--ink-dark);
    }
    .specs {
      display: grid;
      grid-template-columns: 90px 1fr;
      gap: 8px 12px;
      padding: 18px 0;
      border-bottom: 1px solid var(--border-line);
      font-size: 0.92rem;
    }
    .specs dt { color: var(--ink-muted); }
    .description {
      padding: 20px 0 32px;
      font-size: 0.98rem;
      text-align: justify;
      white-space: pre-line;
    }
    .cta-box {
      border: 1px solid var(--border-line);
      padding: 18px;
      text-align: center;
      background: rgba(255, 255, 255, 0.45);
    }
    .cta-box p {
      font-size: 0.88rem;
      color: var(--ink-muted);
      margin-bottom: 12px;
    }
    .btn {
      display: inline-block;
      padding: 10px 24px;
      background-color: var(--ink-dark);
      color: #F6F4EF;
      text-decoration: none;
      font-size: 0.9rem;
      letter-spacing: 0.12em;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand-title">玄牝古美術</div>
      <div class="brand-sub">XUANPIN ANTIQUES & FINE ART</div>
    </header>

    <main id="app">
      <img id="mainImg" class="gallery-main" src="" alt="藏品主圖">
      <div id="thumbList" class="thumbs"></div>

      <div class="item-header">
        <div id="itemCode" class="item-code"></div>
        <h1 id="itemName" class="item-name"></h1>
        <div id="itemPrice" class="item-price"></div>
      </div>

      <dl class="specs" id="itemSpecs"></dl>
      <div id="itemDesc" class="description"></div>

      <div class="cta-box">
        <p>欲上手鑑賞細節或洽詢藏品狀況，歡迎隨時向現場人員示意</p>
        <a class="btn" href="https://www.google.com/maps/search/?api=1&query=玄牝古美術" target="_blank">關於玄牝古美術</a>
      </div>
    </main>
  </div>

  <script>
    // 商品資料庫：新增商品時只需複製一個區塊並修改編號 (如 A01, A02)
    const itemsData = {
      "A01": {
        code: "藏品編號｜XP-2026-A01",
        name: "清中期 青花纏枝蓮紋賞瓶",
        price: "NT$ 36,000",
        specs: {
          "年代": "清代中期（約十八世紀）",
          "材質": "景德鎮窯青花瓷",
          "尺寸": "高 24.5 cm × 口徑 7.2 cm × 足徑 8.5 cm",
          "品相": "全品無沖線，釉面溫潤自然"
        },
        images: [
          "https://placehold.co/800x600/EAE6DF/22201E?text=主圖：器型全貌",
          "https://placehold.co/800x600/EAE6DF/22201E?text=細節：青花發色",
          "https://placehold.co/800x600/EAE6DF/22201E?text=細節：圈足胎底"
        ],
        desc: "此件賞瓶撇口、長頸、圓腹、圈足，器型端莊秀雅。通體以青花繪纏枝蓮紋，筆觸流暢自然，青料發色沉穩典雅，白釉微泛青灰，展現清代中期官民窯器的典型風貌。\n\n底足修胎規整，露胎處可見細膩火石紅與歲月包漿，適宜書齋清供或插花陳設。"
      },
      "A02": {
        code: "藏品編號｜XP-2026-A02",
        name: "日本明治時期 銅胎掐絲琺瑯花鳥紋小壺",
        price: "NT$ 18,500",
        specs: {
          "年代": "明治時期（1868–1912）",
          "材質": "銅胎、礦物琺瑯釉",
          "尺寸": "高 11.8 cm × 腹徑 8.0 cm",
          "品相": "保存完整，局部銅胎自然氧化"
        },
        images: [
          "https://placehold.co/800x600/EAE6DF/22201E?text=主圖：七寶燒小壺"
        ],
        desc: "器身以細銅絲掐出四季花卉與雀鳥紋飾，填以深邃藍地與多色礦物釉料，經多次燒製磨光而成。紋樣構圖疏密有致，色澤內斂華貴，展現明治工藝的精湛水準。"
      }
    };

    // 讀取網址參數 ?id=A01
    const params = new URLSearchParams(window.location.search);
    const id = params.get("id") || "A01";
    const item = itemsData[id];

    if (item) {
      document.title = `${item.name}｜玄牝古美術`;
      document.getElementById("itemCode").textContent = item.code;
      document.getElementById("itemName").textContent = item.name;
      document.getElementById("itemPrice").textContent = item.price;
      document.getElementById("itemDesc").textContent = item.desc;

      // 渲染規格
      const specsEl = document.getElementById("itemSpecs");
      for (const [key, val] of Object.entries(item.specs)) {
        specsEl.innerHTML += `<dt>${key}</dt><dd>${val}</dd>`;
      }

      // 渲染圖片與縮圖切換
      const mainImg = document.getElementById("mainImg");
      const thumbList = document.getElementById("thumbList");
      mainImg.src = item.images[0];

      if (item.images.length > 1) {
        item.images.forEach((src, idx) => {
          const img = document.createElement("img");
          img.src = src;
          if (idx === 0) img.classList.add("active");
          img.onclick = () => {
            mainImg.src = src;
            document.querySelectorAll(".thumbs img").forEach(el => el.classList.remove("active"));
            img.classList.add("active");
          };
          thumbList.appendChild(img);
        });
      }
    } else {
      document.getElementById("app").innerHTML = "<p style='text-align:center;padding:40px 0;'>查無此藏品資料，請洽現場服務人員。</p>";
    }
  </script>
</body>
</html>
