---
layout: default
---

<p class="lede">I study how the most massive galaxies in the Universe formed, and why they stopped forming stars so early.</p>

I'm a PhD student at the Institute for Astronomy, University of Edinburgh (2024–2028), supervised by Dr. Adam Carnall. My work uses deep imaging and spectroscopy from the *James Webb Space Telescope* and the *Atacama Large Millimeter/submillimeter Array* (ALMA) to find and characterise massive quiescent galaxies in the first few billion years of cosmic history.

Alongside the science, I write open-source tools for modelling galaxy light profiles; see [Software](/software/).

<figure class="fields">
  <div class="tiles">
    <div class="tile"><img src="/images/uds.jpg" width="720" height="720" loading="lazy" alt="JWST close-up of the UDS field"><span>UDS</span></div>
    <div class="tile"><img src="/images/cosmos.jpg" width="720" height="720" loading="lazy" alt="JWST close-up of the COSMOS field"><span>COSMOS</span></div>
    <div class="tile"><img src="/images/goods-s.jpg" width="720" height="720" loading="lazy" alt="JWST close-up of the JADES GOODS-South field"><span>GOODS-S</span></div>
  </div>
  <figcaption>Close-ups of JWST imaging in the UDS, COSMOS and JADES GOODS-South fields. Almost every point of light is a distant galaxy.</figcaption>
</figure>

<script>
// Magnifying-glass lens over each field tile (mouse/pen only).
document.querySelectorAll('.tile').forEach(function (tile) {
  if (!window.matchMedia('(hover: hover)').matches) return;
  var img = tile.querySelector('img'), lens = document.createElement('div'), zoom = 5;
  lens.className = 'lens';
  lens.style.backgroundImage = 'url(' + img.src + ')';
  tile.appendChild(lens);
  tile.classList.add('has-lens');
  tile.addEventListener('mousemove', function (e) {
    var r = tile.getBoundingClientRect(), x = e.clientX - r.left, y = e.clientY - r.top;
    lens.style.left = x + 'px';
    lens.style.top = y + 'px';
    lens.style.backgroundSize = (r.width * zoom) + 'px ' + (r.height * zoom) + 'px';
    lens.style.backgroundPosition = (lens.offsetWidth / 2 - x * zoom) + 'px ' + (lens.offsetHeight / 2 - y * zoom) + 'px';
  });
});
</script>
