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
  position: relative;
  margin-left: 8px;
  padding-left: 32px;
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
.timeline-item {
  position: relative;
  padding-bottom: 42px;
}

.timeline-item:last-child {
  padding-bottom: 10px;
}

/* Timeline Nodes */
.timeline-item::before {
  content: "";
  position: absolute;
  left: -38px;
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
.timeline-item.current::before {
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

/* Photo Gallery */
.gallery-timeline .photo-gallery {
  display: flex !important;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: flex-start;
  gap: 10px;
  column-count: auto;
  margin: 0;
  padding: 0;
}

/* Photo Container */
.gallery-timeline .photo-gallery a {
  display: block;
  flex: 0 0 auto;
  width: auto !important;
  height: auto !important;
  max-width: 160px;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 5px;
  text-decoration: none;
}

/* Original Photo Ratio */
.gallery-timeline .photo-gallery img {
  display: block;
  width: auto !important;
  height: auto !important;
  max-width: 160px !important;
  max-height: 180px !important;
  aspect-ratio: auto !important;
  object-fit: contain !important;
  margin: 0;
  padding: 0;
  border-radius: 5px;
  transform: none !important;
  transition: opacity 0.3s ease;
}

/* Hover Effect */
.gallery-timeline .photo-gallery a:hover img {
  transform: none !important;
  opacity: 0.8;
}

/* Mobile Layout */
@media (max-width: 600px) {

  .gallery-timeline {
    margin-left: 6px;
    padding-left: 23px;
  }

  .timeline-item {
    padding-bottom: 32px;
  }

  .timeline-item::before {
    left: -29px;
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

  .gallery-timeline .photo-gallery {
    gap: 8px;
  }

  .gallery-timeline .photo-gallery a {
    max-width: 120px;
  }

  .gallery-timeline .photo-gallery img {
    max-width: 120px !important;
    max-height: 140px !important;
  }
}

</style>
