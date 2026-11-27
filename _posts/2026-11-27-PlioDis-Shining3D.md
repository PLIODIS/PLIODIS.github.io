---
title: "PLIODIS starts a collaboration with Shining 3D"
date: 2026-11-27
layout: single
classes: wide
news_category: "Collaboration"
header:
  overlay_image: /assets/images/news/Shining3D/S1.jpeg
  overlay_filter: 0.3
excerpt: "PLIODIS and Shining 3D begin a collaboration: AMGC PhD student Eliott Sabourin scanned extant mammalian specimens at the Royal Museum for Central Africa (Tervuren) with the EinScan Rigil 3D scanner."
---

We are pleased to announce the beginning of a collaboration between the ERC-funded project PLIODIS and **[Shining 3D](https://www.shining3d.com/)**. 🤝

Last week, PLIODIS and AMGC PhD student **Eliott Sabourin** visited the **[Royal Museum for Central Africa](https://www.africamuseum.be/)** in Tervuren 🇧🇪 to scan mammalian bones. Thanks to the resolution and ergonomics of the **[EinScan Rigil](https://www.shining3d.com/professional-solutions/all-in-one-laser-3d-scanner/einscan-rigil)** scanner, we were able to acquire 3D surfaces of extant mammalian specimens quickly and precisely. 🦴

These surfaces will form a reference database to investigate the dietary and locomotor behaviours of African Plio-Pleistocene fossil mammals.

<style>
  .news-slideshow { max-width: 700px; margin: 1.5rem auto; background: #1f2a28; }
  .news-slideshow .outreach-slide img { object-fit: contain; }
</style>

<div class="outreach-slideshow news-slideshow" aria-label="Scanning session at the Royal Museum for Central Africa">
  <figure class="outreach-slide is-active">
    <img src="/assets/images/news/Shining3D/S1.jpeg" alt="Scanning session with the EinScan Rigil, photo 1">
  </figure>
  <figure class="outreach-slide">
    <img src="/assets/images/news/Shining3D/S2.jpeg" alt="Scanning session with the EinScan Rigil, photo 2">
  </figure>
  <figure class="outreach-slide">
    <img src="/assets/images/news/Shining3D/S3.jpeg" alt="Scanning session with the EinScan Rigil, photo 3">
  </figure>
  <figure class="outreach-slide">
    <img src="/assets/images/news/Shining3D/S4.jpeg" alt="Scanning session with the EinScan Rigil, photo 4">
  </figure>
  <button class="outreach-nav outreach-prev" aria-label="Previous photo">&#8249;</button>
  <button class="outreach-nav outreach-next" aria-label="Next photo">&#8250;</button>
  <div class="outreach-dots"></div>
</div>

Click on the Logo for Shining3d website
<p style="text-align: center; margin-top: 2.5rem;">
  <a href="https://www.shining3d.com/">
    <img src="/assets/images/news/Shining3D/Logo.png" alt="Shining 3D logo" style="max-width: 280px;">
  </a>
</p>

<script>
(function () {
  document.querySelectorAll('.news-slideshow').forEach(function (show) {
    var slides = show.querySelectorAll('.outreach-slide');
    var dotsWrap = show.querySelector('.outreach-dots');
    var i = 0, timer, dots = [];
    slides.forEach(function (s, idx) {
      var d = document.createElement('button');
      d.className = 'outreach-dot' + (idx === 0 ? ' is-active' : '');
      d.setAttribute('aria-label', 'Go to photo ' + (idx + 1));
      d.addEventListener('click', function () { go(idx); reset(); });
      dotsWrap.appendChild(d);
    });
    dots = dotsWrap.querySelectorAll('.outreach-dot');
    function go(n) {
      slides[i].classList.remove('is-active'); dots[i].classList.remove('is-active');
      i = (n + slides.length) % slides.length;
      slides[i].classList.add('is-active'); dots[i].classList.add('is-active');
    }
    function start() { timer = setInterval(function () { go(i + 1); }, 4500); }
    function reset() { clearInterval(timer); start(); }
    show.querySelector('.outreach-next').addEventListener('click', function () { go(i + 1); reset(); });
    show.querySelector('.outreach-prev').addEventListener('click', function () { go(i - 1); reset(); });
    start();
  });
})();
</script>
