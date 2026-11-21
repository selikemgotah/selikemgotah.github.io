---
layout: archive
title: "Gallery"
permalink: /gallery/
author_profile: true
---

<p class="gallery-intro">
  A collection of photographs documenting military service, academic life,
  travel, music, and personal experiences.
</p>

<div class="album-grid">

  <a class="album-card" href="/gallery/military/">
    <img src="/images/gallery/Airman%202.jpg" alt="Military and aviation">
    <div class="album-info">
      <h2>Military &amp; Aviation</h2>
      <p>Military service, aircraft, and aviation.</p>
    </div>
  </a>

  <a class="album-card" href="/gallery/academic/">
    <img src="/images/gallery/NYU%20Grad.JPG" alt="Academic life">
    <div class="album-info">
      <h2>Academic Life</h2>
      <p>Universities, graduations, and conferences.</p>
    </div>
  </a>

  <a class="album-card" href="/gallery/travel/">
    <img src="/images/gallery/Space.jpg" alt="National Air and Space Museum">
    <div class="album-info">
      <h2>Travel &amp; Places</h2>
      <p>Places, museums, and memorable experiences.</p>
    </div>
  </a>

  <a class="album-card" href="/gallery/music/">
    <img src="/images/gallery/Music.jpg" alt="Music">
    <div class="album-info">
      <h2>Music &amp; Culture</h2>
      <p>Music, performances, and cultural experiences.</p>
    </div>
  </a>

  <a class="album-card" href="/gallery/personal/">
    <div class="album-placeholder">Personal</div>
    <div class="album-info">
      <h2>Personal</h2>
      <p>Selected personal photographs and milestones.</p>
    </div>
  </a>

</div>

<style>
.gallery-intro {
  margin-bottom: 30px;
  font-size: 1.05em;
}

.album-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.album-card {
  display: block;
  color: inherit;
  text-decoration: none;
  border-radius: 8px;
  overflow: hidden;
  background: #f5f5f5;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.album-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 5px 18px rgba(0, 0, 0, 0.12);
  text-decoration: none;
}

.album-card img {
  display: block;
  width: 100%;
  height: 230px;
  object-fit: cover;
}

.album-info {
  padding: 15px 18px;
}

.album-info h2 {
  margin: 0 0 8px;
  font-size: 1.15em;
}

.album-info p {
  margin: 0;
  font-size: 0.9em;
  color: #666;
}

.album-placeholder {
  height: 230px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #e5e5e5;
  color: #555;
  font-size: 1.5em;
  letter-spacing: 2px;
}

@media (max-width: 600px) {
  .album-grid {
    grid-template-columns: 1fr;
  }
}
</style>
