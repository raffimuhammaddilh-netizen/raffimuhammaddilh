# raffimuhammaddilh
web profil raffi
indek html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1.0" />
  <title>Sistem Informasi Profil</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <!-- 🔹 NAVIGATION -->
  <header class="navbar">
    <div class="logo">InfoProfil</div>
    <nav>
      <a href="#hero">Beranda</a>
      <a href="#about">Tentang</a>
      <a href="#profiles">Profil</a>
      <a href="#add">Tambah</a>
    </nav>
  </header>

  <!-- 🔹 HERO SECTION -->
  <section id="hero" class="hero">
    <div class="hero-content">
      <h1>Selamat Datang di <span>Sistem Informasi Profil</span></h1>
      <p>Kelola data profil dengan mudah, cepat, dan efisien langsung dari browser Anda.</p>
      <a href="#profiles" class="btn-primary">Lihat Profil</a>
    </div>
  </section>

  <!-- 🔹 ABOUT SECTION -->
  <section id="about" class="about">
    <h2>Tentang Sistem</h2>
    <p>
      Sistem Informasi Profil adalah aplikasi berbasis web yang memungkinkan Anda menambahkan,
      mengedit, dan menghapus data profil tanpa perlu server. Semua data tersimpan di
      <b>localStorage</b> browser.
    </p>
  </section>

  <!-- 🔹 PROFILE LIST SECTION -->
  <section id="profiles" class="profiles">
    <h2>Daftar Profil</h2>
    <input type="text" id="search" placeholder="Cari profil..." />
    <ul id="profileList" class="profile-list"></ul>
    <p id="emptyMsg">Belum ada profil ditambahkan.</p>
  </section>

  <!-- 🔹 ADD PROFILE SECTION -->
  <section id="add" class="add-profile">
    <h2>Tambah Profil Baru</h2>
    <form id="profileForm">
      <input type="hidden" id="profileId" />
      <label>Nama</label>
      <input type="text" id="name" required />
      <label>Pekerjaan</label>
      <input type="text" id="job" />
      <label>Email</label>
      <input type="email" id="email" />
      <label>Deskripsi</label>
      <textarea id="bio"></textarea>
      <label>Foto (opsional)</label>
      <input type="file" id="avatar" accept="image/*" />
      <div id="avatarPreview"></div>
      <button type="submit" class="btn-primary">Simpan</button>
    </form>
  </section>

  <!-- 🔹 FOOTER -->
  <footer>
    <p>&copy; <span id="year"></span> Sistem Informasi Profil. Dibuat dengan ❤️.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
