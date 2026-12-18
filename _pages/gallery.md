---
layout: single
title: ""
permalink: /gallery/
author_profile: true
share: false
---

<style>

/* Hide Default Page Title */
.page__title {
  display: none;
}

/* Gallery Introduction */
.gallery-intro {
  font-size: 1em;
  font-style: italic;
  margin-bottom: 2em;
  opacity: 0.85;
}

/* Timeline Container */
.gallery-timeline {
  --indent: 32px;
  --photo-height: clamp(200px, 18vw, 280px);
  position: relative;
  margin-left: 8px;
  padding-left: var(--indent);
  min-width: 0;
  max-width: none;
}

/* Continuous Vertical Line */
.gallery-timeline::before {
  content: "";
  position: absolute;
  left: 0;
  top: 15px;
  bottom: 0;
  width: 1px;
  background-color: #B9DDF5;
}

/* Individual Timeline Section */
.gallery-timeline .timeline-item {
  position: relative;
  min-width: 0;
  max-width: none;
  padding-bottom: 42px;
}

.gallery-timeline .timeline-item:last-child {
  padding-bottom: 10px;
}

/* Timeline Nodes */
.gallery-timeline .timeline-item::before {
  content: "";
  position: absolute;
  left: calc(-1 * var(--indent) - 6px);
  top: 9px;
  width: 13px;
  height: 13px;
  box-sizing: border-box;
  background-color: var(--global-bg-color, #FFFFFF);
  border: 2px solid #87CEFA;
  border-radius: 50%;
  z-index: 1;
}

/* Current City */
.gallery-timeline .timeline-item.current::before {
  background-color: #87CEFA;
  box-shadow: 0 0 0 4px rgba(135, 206, 250, 0.2);
}

/* City Header */
.timeline-header {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  column-gap: 15px;
  row-gap: 3px;
  margin-bottom: 16px;
}

/* City Name */
.timeline-city {
  font-family: "EB Garamond", Georgia, serif !important;
  font-size: 1.3em;
  font-weight: 600;
  line-height: 1.35;
}

/* Year */
.timeline-date {
  font-size: 0.85em;
  font-style: italic;
  opacity: 0.65;
}

/* Responsive Horizontal Gallery */
.gallery-timeline .city-strip {
  display: flex;
  flex-flow: row nowrap;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  width: 100%;
  min-width: 0;
  max-width: none;
  box-sizing: border-box;
  overflow-x: auto;
  overflow-y: hidden;
  scroll-behavior: smooth;
  scroll-snap-type: x proximity;
  -webkit-overflow-scrolling: touch;
  margin: 0;
  padding: 0 0 10px;
  scrollbar-width: thin;
  scrollbar-color: #B9DDF5 #F3F9FE;
}

/* Individual Photo Container */
.gallery-timeline .city-strip a {
  display: block;
  flex: 0 0 auto;
  width: auto;
  height: auto;
  max-width: none;
  max-height: none;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 6px;
  text-decoration: none;
  scroll-snap-align: start;
}

/* Original Photo Ratio */
.gallery-timeline .city-strip img {
  display: block;
  width: auto !important;
  height: var(--photo-height) !important;
  max-width: none !important;
  max-height: none !important;
  aspect-ratio: auto !important;
  object-fit: contain !important;
  margin: 0;
  padding: 0;
  border-radius: 6px;
  transform: none !important;
  transition: opacity 0.3s ease;
}

/* Hover Effect */
@media (hover: hover) {
  .gallery-timeline .city-strip a:hover img {
    transform: none !important;
    opacity: 0.85;
  }
}

/* Keyboard Navigation */
.city-strip a:focus-visible {
  outline: 3px solid #365F80;
  outline-offset: -3px;
}

/* Scrollbar */
.gallery-timeline .city-strip::-webkit-scrollbar {
  height: 4px;
}

.gallery-timeline .city-strip::-webkit-scrollbar-track {
  background: #F3F9FE;
  border-radius: 10px;
}

.gallery-timeline .city-strip::-webkit-scrollbar-thumb {
  background: #B9DDF5;
  border-radius: 10px;
}

.gallery-timeline .city-strip::-webkit-scrollbar-thumb:hover {
  background: #87CEFA;
}

/* Mobile Layout */
@media (max-width: 600px) {

  .gallery-timeline {
    --indent: 23px;
    --photo-height: 170px;
    margin-left: 6px;
  }

  .gallery-timeline .timeline-item {
    padding-bottom: 32px;
  }

  .gallery-timeline .timeline-item::before {
    top: 7px;
  }

  .timeline-city {
    font-size: 1.15em;
  }

  .timeline-date {
    font-size: 0.82em;
  }

  .timeline-header {
    flex-direction: column;
    gap: 3px;
    margin-bottom: 12px;
  }

  .gallery-timeline .city-strip {
    gap: 8px;
  }

}

</style>

<!-- Gallery Introduction -->

<div class="gallery-intro">
  A visual record of my journey across different cities.
</div>

<!-- Timeline Start -->

<div class="gallery-timeline" markdown="0">

  <!-- ================= Montreal ================= -->

  <div class="timeline-item current">

    <div class="timeline-header">
      <span class="timeline-city">Montreal, QC, Canada</span>
      <span class="timeline-date">2026 – Present</span>
    </div>

    <div class="city-strip" id="gallery-montreal"
         role="region" aria-label="Montreal photos" tabindex="0">

      <a href="/images/montreal1.jpg">
        <img src="/images/montreal1.jpg" alt="Montreal 1">
      </a>

    </div>

  </div>

  <!-- ================= Rochester ================= -->

  <div class="timeline-item">

    <div class="timeline-header">
      <span class="timeline-city">Rochester, NY, United States</span>
      <span class="timeline-date">2024 – 2026</span>
    </div>

    <div class="city-strip" id="gallery-rochester"
         role="region" aria-label="Rochester photos" tabindex="0">

      <a href="/images/rochester1.jpg">
        <img src="/images/rochester1.jpg" alt="Rochester 1">
      </a>

      <a href="/images/rochester2.jpg">
        <img src="/images/rochester2.jpg" alt="Rochester 2">
      </a>

      <a href="/images/rochester3.jpg">
        <img src="/images/rochester3.jpg" alt="Rochester 3">
      </a>

      <a href="/images/rochester4.jpg">
        <img src="/images/rochester4.jpg" alt="Rochester 4">
      </a>

    </div>

  </div>

  <!-- ================= Macao ================= -->

  <div class="timeline-item">

    <div class="timeline-header">
      <span class="timeline-city">Macao S.A.R.</span>
      <span class="timeline-date">2019 – 2024</span>
    </div>

    <div class="city-strip" id="gallery-macao"
         role="region" aria-label="Macao photos" tabindex="0">

      <a href="/images/macao1.jpg">
        <img src="/images/macao1.jpg" alt="Macao 1">
      </a>

      <a href="/images/macao2.jpg">
        <img src="/images/macao2.jpg" alt="Macao 2">
      </a>

      <a href="/images/macao3.jpg">
        <img src="/images/macao3.jpg" alt="Macao 3">
      </a>

      <a href="/images/macao4.jpg">
        <img src="/images/macao4.jpg" alt="Macao 4">
      </a>

      <a href="/images/macao5.jpg">
        <img src="/images/macao5.jpg" alt="Macao 5">
      </a>

    </div>

  </div>

  <!-- ================= Hefei ================= -->

  <div class="timeline-item">

    <div class="timeline-header">
      <span class="timeline-city">Hefei, Anhui, China</span>
      <span class="timeline-date">Hometown</span>
    </div>

    <div class="city-strip" id="gallery-hefei"
         role="region" aria-label="Hefei photos" tabindex="0">

      <a href="/images/hefei1.jpg">
        <img src="/images/hefei1.jpg" alt="Hefei 1">
      </a>

      <a href="/images/hefei2.jpg">
        <img src="/images/hefei2.jpg" alt="Hefei 2">
      </a>

    </div>

  </div>

</div>

<!-- Timeline End -->

<!-- PhotoSwipe -->

<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.css">

<script type="module" markdown="0">

import PhotoSwipeLightbox from 'https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe-lightbox.esm.js';

const galleryLinks = document.querySelectorAll('.city-strip a');

galleryLinks.forEach(link => {

  const img = link.querySelector('img');

  if (img) {

    const setDimensions = () => {

      if (!img.naturalWidth) return;

      link.setAttribute(
        'data-pswp-width',
        img.naturalWidth
      );

      link.setAttribute(
        'data-pswp-height',
        img.naturalHeight
      );

    };

    img.addEventListener('load', setDimensions, {
      once: true
    });

    setDimensions();

  }

});

const lightbox = new PhotoSwipeLightbox({

  gallery: '.city-strip',
  children: 'a',

  pswpModule: () =>
    import('https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.esm.js')

});

lightbox.init();

</script>
