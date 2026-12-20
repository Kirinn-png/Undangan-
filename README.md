
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Undangan Pernikahan</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Georgia,serif;
 background:#f7f1e8;
 color:#665443;
 text-align:center;
}
.cover{
 min-height:100vh;
 display:flex;
 flex-direction:column;
 justify-content:center;
 align-items:center;
 padding:30px;
 background:linear-gradient(#0005,#0005),
 url('https://images.unsplash.com/photo-1519741497674-611481863552?w=1200');
 background-size:cover;
 background-position:center;
 color:white;
}
h1{font-size:42px;font-weight:normal}
button{
 padding:13px 25px;
 border:0;
 border-radius:25px;
 background:#b99a69;
 color:white;
 cursor:pointer;
}
section{padding:65px 20px}
h2{color:#a38659;font-size:30px}
.names{font-size:34px;color:#a38659}
.card{
 max-width:500px;
 margin:20px auto;
 padding:30px;
 background:white;
 border-radius:15px;
 box-shadow:0 5px 20px #0001;
}
.countdown{
 display:flex;
 justify-content:center;
 gap:12px;
 flex-wrap:wrap;
}
.countdown div{
 background:#b99a69;
 color:white;
 padding:15px;
 border-radius:10px;
 min-width:65px;
}
img{width:100%;border-radius:12px}
.hidden{display:none}
</style>
</head>
<body>

<div class="cover" id="cover">
<p>THE WEDDING OF</p>
<h1>Andi & Siti</h1>
<p>Kepada Yth. Bapak/Ibu/Saudara/i</p>
<button onclick="openInvitation()">
Buka Undangan
</button>
</div>

<div id="content" class="hidden">

<section>
<p>ASSALAMUALAIKUM WR. WB.</p>
<h2>Undangan Pernikahan</h2>
<p>Dengan memohon rahmat Allah SWT,</p>
<p>Kami bermaksud mengundang Anda
untuk hadir di hari bahagia kami.</p>
<div class="names">Andi & Siti</div>
</section>

<section>
<div class="card">
<h2>Save The Date</h2>
<p>Minggu, 20 Desember 2026</p>
<div class="countdown" id="timer"></div>
</div>
</section>

<section>
<div class="card">
<h2>Akad Nikah</h2>
<p>Minggu, 20 Desember 2026</p>
<p>08.00 WIB - Selesai</p>
<hr>
<h2>Resepsi</h2>
<p>Minggu, 20 Desember 2026</p>
<p>11.00 WIB - Selesai</p>
<p>Gedung Pernikahan</p>
<button onclick="window.open('https://maps.google.com')">
Lihat Lokasi
</button>
</div>
</section>

<section>
<h2>Galeri Kami</h2>
<div class="card">
<img src="https://images.unsplash.com/photo-1519741497674-611481863552?w=800">
</div>
</section>

<section>
<h2>Konfirmasi Kehadiran</h2>
<div class="card">
<p>Merupakan kebahagiaan bagi kami
atas kehadiran Anda.</p>
<button onclick="window.open('https://wa.me/6281234567890?text=Saya%20akan%20hadir')">
Konfirmasi WhatsApp
</button>
</div>
</section>

<section>
<h2>Terima Kasih</h2>
<p>Andi & Siti</p>
<p>Wassalamualaikum Wr. Wb.</p>
</section>

</div>

<script>
function openInvitation(){
 document.getElementById('cover').style.display='none';
 document.getElementById('content').classList.remove('hidden');
}

const wedding = new Date('2026-12-20T08:00:00').getTime();

setInterval(()=>{
 const now = Date.now();
 const distance = wedding-now;
 const el = document.getElementById('timer');

 if(distance<=0){
  el.innerHTML='Hari bahagia telah tiba!';
  return;
 }

 const days=Math.floor(distance/86400000);
 const hours=Math.floor(distance%86400000/3600000);
 const minutes=Math.floor(distance%3600000/60000);
 const seconds=Math.floor(distance%60000/1000);

 el.innerHTML=`
 <div>${days}<br>Hari</div>
 <div>${hours}<br>Jam</div>
 <div>${minutes}<br>Menit</div>
 <div>${seconds}<br>Detik</div>`;
},1000);
</script>

</body>
</html>
