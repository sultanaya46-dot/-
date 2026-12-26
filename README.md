<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Selling Snack - Jajanan Pepedan</title>
<meta name="description" content="Es mambo, corn dog, pisang crispy, tahu kocek. Menerima pesanan di Pepedan RT2/RW2.">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:system-ui,-apple-system,sans-serif}
body{background:#fff7ed;padding-bottom:210px;color:#292524}
.top{background:#451a03;color:#fff;text-align:center;padding:11px;font-size:13px;font-weight:700}
header{background:#fff;text-align:center;padding:24px 16px}
.logo{width:72px;height:72px;margin:0 auto 10px;background:linear-gradient(135deg,#f59e0b,#ea580c);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:38px}
header h1{font-size:29px;color:#ea580c}
header p{color:#57534e;font-size:13px;margin-top:6px;line-height:1.6}
header a{color:#db2777;font-weight:800;text-decoration:none}
.banner{margin:14px 16px;background:linear-gradient(135deg,#f59e0b,#ea580c);color:#fff;border-radius:20px;padding:20px}
.banner h2{font-size:21px}
.banner p{font-size:13px;margin-top:5px;line-height:1.5}
.cari{margin:0 16px 14px;background:#fff;border-radius:999px;padding:12px 16px;box-shadow:0 4px 14px rgba(0,0,0,.08)}
.cari input{width:100%;border:0;outline:0;font-size:14px;background:transparent}
.menu{display:flex;gap:8px;overflow-x:auto;padding:0 16px 14px;scrollbar-width:none}
.menu::-webkit-scrollbar{display:none}
.menu button{border:0;background:#fff;padding:9px 16px;border-radius:999px;font-weight:700;white-space:nowrap;box-shadow:0 2px 8px rgba(0,0,0,.08);cursor:pointer;color:#292524}
.menu button.aktif{background:#ea580c;color:#fff}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;padding:0 16px;max-width:900px;margin:0 auto}
.produk{background:#fff;border-radius:18px;overflow:hidden;box-shadow:0 4px 14px rgba(0,0,0,.07);position:relative;display:flex;flex-direction:column}
.produk img{width:100%;height:150px;object-fit:cover;display:block;background:#ffedd5}
.fallback-foto{height:150px;background:#ffedd5;display:flex;align-items:center;justify-content:center;font-size:64px}
.badge{position:absolute;top:9px;left:9px;background:#dc2626;color:#fff;font-size:10px;font-weight:900;padding:5px 8px;border-radius:999px;z-index:2}
.badge.baru{background:#16a34a}
.info{padding:12px;display:flex;flex-direction:column;flex:1}
.info h3{font-size:14px;min-height:34px;line-height:1.3}
.info small{color:#78716c;font-size:11px;display:block;min-height:28px;line-height:1.4}
.harga{color:#ea580c;font-size:17px;font-weight:900;margin:7px 0;margin-top:auto;padding-top:6px}
.beli{width:100%;border:0;background:#ea580c;color:#fff;padding:10px;border-radius:12px;font-weight:800;cursor:pointer}
.beli:active{transform:scale(.97)}
.jumlah{display:flex;justify-content:space-between;align-items:center}
.jumlah button{width:34px;height:34px;border-radius:50%;border:1px solid #fdba74;background:#fff7ed;font-size:18px;font-weight:900;cursor:pointer;color:#292524}
.kosong{grid-column:1 / -1;text-align:center;color:#78716c;padding:35px}
footer{text-align:center;color:#78716c;font-size:12px;padding:24px 16px;line-height:1.7}
.bawah{position:fixed;bottom:0;left:0;right:0;background:#fff;padding:12px 16px 16px;box-shadow:0 -5px 20px rgba(0,0,0,.14);z-index:10}
.bawah-inner{max-width:900px;margin:0 auto}
.detail-bar{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;margin-bottom:8px}
.detail{flex:1;font-size:12px;color:#57534e;max-height:64px;overflow:auto}
.detail div{display:flex;justify-content:space-between;gap:10px;padding:2px 0}
.reset-btn{border:0;background:#fee2e2;color:#b91c1c;font-size:11px;font-weight:700;padding:4px 9px;border-radius:999px;cursor:pointer;white-space:nowrap}
.reset-btn[hidden]{display:none}
.pilihan{display:flex;gap:8px;margin-bottom:10px}
.pilihan label{flex:1;text-align:center;background:#fff7ed;border:1px solid #fed7aa;padding:8px;border-radius:999px;font-size:12px;font-weight:700;cursor:pointer}
.baris{display:flex;gap:12px;align-items:center}
.baris div{flex:1}
.baris small{color:#78716c}
.baris b{display:block;font-size:17px}
.checkout{border:0;background:#16a34a;color:#fff;padding:14px 18px;border-radius:14px;font-weight:900;cursor:pointer}
.checkout:disabled{background:#d6d3d1;cursor:not-allowed}
</style>
</head>
<body>

<div class="top">✨ Menerima Pesanan &nbsp;•&nbsp; 📍 Pepedan RT2/RW2</div>

<header>
<div class="logo" aria-hidden="true">🍡</div>
<h1>Selling Snack</h1>
<p>
<a href="https://instagram.com/sselling_snack" target="_blank" rel="noopener noreferrer">@sselling_snack</a><br>
Jl. Sukarinen, Pepedan RT2/RW2<br>
WA 0895-6342-64618
</p>
</header>

<div class="banner">
<h2>Jajanan Enak Mulai 2 Ribu 😋</h2>
<p>Es mambo manis creamy, corn dog best seller, pisang crispy, dan tahu kocek menu baru.</p>
</div>

<div class="cari">
<input id="cari" type="search" aria-label="Cari menu jajanan" placeholder="🔍 Cari corn dog, es mambo, pisang, matcha...">
</div>

<div class="menu" role="tablist" aria-label="Kategori menu">
<button type="button" class="aktif" onclick="filter('Semua',this)">Semua</button>
<button type="button" onclick="filter('Corn Dog',this)">🌭 Corn Dog</button>
<button type="button" onclick="filter('Snack',this)">🍌 Snack</button>
<button type="button" onclick="filter('Es',this)">🧊 Es</button>
</div>

<div class="grid" id="grid"></div>

<footer>
<b>Selling Snack</b><br>
Jl. Sukarinen, Pepedan RT2/RW2<br>
Instagram: @sselling_snack<br>
WA: 0895-6342-64618
</footer>

<div class="bawah">
<div class="bawah-inner">
<div class="detail-bar">
<div class="detail" id="detail">Keranjang masih kosong</div>
<button type="button" class="reset-btn" id="reset-btn" hidden onclick="kosongkanKeranjang()">Kosongkan</button>
</div>

<div class="pilihan">
<label><input type="radio" name="ambil" value="Ambil sendiri" checked> Ambil sendiri</label>
<label><input type="radio" name="ambil" value="Diantar"> Diantar</label>
</div>

<div class="baris">
<div><small id="isi">0 menu di keranjang</small><b id="total">Rp 0</b></div>
<button type="button" class="checkout" id="checkout" disabled onclick="checkout()">Pesan WA 📲</button>
</div>
</div>
</div>

<script>
const WA = "62895634264618";
const STORAGE_KEY = "selling_snack_keranjang_v1";

const produk = [
{nama:"Es Mambo",kat:"Es",harga:2000,ket:"Rasanya manis dan creamy",foto:"menu1.jpg",emoji:"🧊"},
{nama:"Corn Dog Original Sosis Mini",kat:"Corn Dog",harga:3000,ket:"Ukuran mini",foto:"menu2.jpg",emoji:"🌭",badge:"BEST SELLER"},
{nama:"Corn Dog Original Sosis Sedang",kat:"Corn Dog",harga:6000,ket:"Ukuran sedang",foto:"menu2.jpg",emoji:"🌭",badge:"BEST SELLER"},
{nama:"Corn Dog Matcha Mini",kat:"Corn Dog",harga:3000,ket:"Rasa matcha, ukuran mini",foto:"menu2.jpg",emoji:"🍵"},
{nama:"Corn Dog Matcha Sedang",kat:"Corn Dog",harga:6500,ket:"Rasa matcha, ukuran sedang",foto:"menu2.jpg",emoji:"🍵"},
{nama:"Corn Dog Coklat Mini",kat:"Corn Dog",harga:3000,ket:"Rasa coklat, ukuran mini",foto:"menu2.jpg",emoji:"🍫"},
{nama:"Corn Dog Coklat Sedang",kat:"Corn Dog",harga:6500,ket:"Rasa coklat, ukuran sedang",foto:"menu2.jpg",emoji:"🍫"},
{nama:"Corn Dog Tiramisu Mini",kat:"Corn Dog",harga:3000,ket:"Rasa tiramisu, ukuran mini",foto:"menu2.jpg",emoji:"🍰"},
{nama:"Corn Dog Tiramisu Sedang",kat:"Corn Dog",harga:6500,ket:"Rasa tiramisu, ukuran sedang",foto:"menu2.jpg",emoji:"🍰"},
{nama:"Pisang Crispy Kecil",kat:"Snack",harga:5000,ket:"Pisang crispy by SS",foto:"menu3.jpg",emoji:"🍌"},
{nama:"Pisang Crispy Besar",kat:"Snack",harga:10000,ket:"Porsi besar",foto:"menu3.jpg",emoji:"🍌"},
{nama:"Tahu Kocek Kecil",kat:"Snack",harga:5000,ket:"Wajib coba",foto:"menu4.jpg",emoji:"🔥",badge:"MENU BARU"},
{nama:"Tahu Kocek Besar",kat:"Snack",harga:10000,ket:"Porsi besar",foto:"menu4.jpg",emoji:"🔥",badge:"MENU BARU"}
];

function muatKeranjang(){
  try {
    const tersimpan = JSON.parse(localStorage.getItem(STORAGE_KEY));
    if (Array.isArray(tersimpan) && tersimpan.length === produk.length) {
      return tersimpan.map(n => Math.max(0, Number.parseInt(n, 10) || 0));
    }
  } catch (e) {}
  return produk.map(() => 0);
}

function simpanKeranjang(){
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(keranjang));
  } catch (e) {}
}

let keranjang = muatKeranjang();
let kategori = "Semua";
let kata = "";
const rp = n => "Rp " + n.toLocaleString("id-ID");

function tampil(){
  let html = "";
  const query = kata.trim().toLowerCase();

  produk.forEach((p, i) => {
    if (kategori !== "Semua" && p.kat !== kategori) return;
    const cocok =
      p.nama.toLowerCase().includes(query) ||
      p.kat.toLowerCase().includes(query) ||
      p.ket.toLowerCase().includes(query);
    if (!cocok) return;

    html += `
    <div class="produk">
      ${p.badge ? `<span class="badge ${p.badge === "MENU BARU" ? "baru" : ""}">${p.badge}</span>` : ""}
      <img src="${p.foto}" alt="${p.nama}"
        onerror="this.outerHTML='<div class=&quot;fallback-foto&quot; aria-hidden=&quot;true&quot;>${p.emoji}</div>'">
      <div class="info">
        <h3>${p.nama}</h3>
        <small>${p.ket}</small>
        <div class="harga">${rp(p.harga)}</div>
        ${keranjang[i] === 0
          ? `<button type="button" class="beli" onclick="ubah(${i},1)">+ Keranjang</button>`
          : `<div class="jumlah">
               <button type="button" aria-label="Kurangi ${p.nama}" onclick="ubah(${i},-1)">−</button>
               <b>${keranjang[i]}</b>
               <button type="button" aria-label="Tambah ${p.nama}" onclick="ubah(${i},1)">+</button>
             </div>`}
      </div>
    </div>`;
  });

  document.getElementById("grid").innerHTML =
    html || `<div class="kosong">Menu tidak ditemukan 😢</div>`;

  let total = 0, isi = 0, detail = "";
  produk.forEach((p, i) => {
    if (keranjang[i] > 0) {
      total += p.harga * keranjang[i];
      isi += keranjang[i];
      detail += `<div><span>${keranjang[i]}x ${p.nama}</span><b>${rp(p.harga * keranjang[i])}</b></div>`;
    }
  });

  document.getElementById("detail").innerHTML = detail || "Keranjang masih kosong";
  document.getElementById("reset-btn").hidden = isi === 0;
  document.getElementById("total").textContent = rp(total);
  document.getElementById("isi").textContent = isi + " menu di keranjang";
  document.getElementById("checkout").disabled = isi === 0;
}

function ubah(i, n){
  keranjang[i] = Math.max(0, keranjang[i] + n);
  simpanKeranjang();
  tampil();
}

function kosongkanKeranjang(){
  keranjang = produk.map(() => 0);
  simpanKeranjang();
  tampil();
}

function filter(k, btn){
  kategori = k;
  document.querySelectorAll(".menu button").forEach(b => b.classList.remove("aktif"));
  btn.classList.add("aktif");
  tampil();
}

document.getElementById("cari").addEventListener("input", e => {
  kata = e.target.value;
  tampil();
});

function checkout(){
  const cara = document.querySelector('input[name="ambil"]:checked').value;
  let total = 0;
  let pesan = "Halo Selling Snack, saya mau pesan:\n\n";

  produk.forEach((p, i) => {
    if (keranjang[i] > 0) {
      total += p.harga * keranjang[i];
      pesan += `${keranjang[i]}x ${p.nama} - ${rp(p.harga * keranjang[i])}\n`;
    }
  });

  pesan += `\nTotal: ${rp(total)}`;
  pesan += `\nCara ambil: ${cara}`;
  pesan += cara === "Diantar"
    ? "\n\nNama:\nAlamat lengkap (wajib diisi untuk diantar):\nCatatan:"
    : "\n\nNama:\nAlamat:\nCatatan:";

  const url = `https://wa.me/${WA}?text=${encodeURIComponent(pesan)}`;

  const popup = window.open(url, "_blank", "noopener,noreferrer");
  if (!popup || popup.closed || typeof popup.closed === "undefined") {
    window.location.href = url;
  }
}

tampil();
</script>
</body>
</html>
