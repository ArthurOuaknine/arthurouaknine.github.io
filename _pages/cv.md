---
layout: archive
title: "CV & Bio"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p style="margin-bottom: 2em;">You can download my CV in two formats:</p>

<div style="display: flex; gap: 2em; flex-wrap: wrap;">
  <a href="{{ base_path }}/files/academic_cv_ouaknine.pdf" class="btn btn--primary" target="_blank">
    <i class="fas fa-file-pdf"></i> Academic CV (PDF)
  </a>
  <a href="{{ base_path }}/files/cv_ouaknine.pdf" class="btn btn--primary" target="_blank">
    <i class="fas fa-file-pdf"></i> Long CV (PDF)
  </a>
  <span class="btn btn--inverse" style="cursor: default; opacity: 0.6;">
    <i class="fas fa-file-pdf"></i> Short CV — TBA
  </span>
</div>

<div class="section-header" style="margin-top: 3em;">
  <h2>Bio</h2>
</div>

<p style="margin-bottom: 1.5em;">Short biographies ready to copy.</p>

<div class="bio-snippet">
  <div class="bio-snippet__head">
    <h3 class="bio-snippet__lang">English</h3>
    <button type="button" class="btn btn--inverse btn--small" onclick="copyBio(this, 'bio-en')">
      <i class="fas fa-copy" aria-hidden="true"></i> Copy
    </button>
  </div>
  <div id="bio-en" class="bio-snippet__text">
    <p>Arthur Ouaknine is a postdoctoral research fellow at McGill University and Mila – Quebec AI Institute, where he works on multimodal and multitask deep learning for remote sensing and biodiversity monitoring. He holds the IVADO Postdoc Entrepreneur Fellowship, which supports his work in forest monitoring.</p>
    <p>He received his PhD in computer science from Institut Polytechnique de Paris. He previously co-founded and served as CTO of Rubisco AI, a startup focused on monitoring forest restoration projects. He was also a core team member of Climate Change AI, where he co-organized the Climate Change AI workshops at ICLR 2024 and NeurIPS 2024.</p>
  </div>
</div>

<div class="bio-snippet">
  <div class="bio-snippet__head">
    <h3 class="bio-snippet__lang">Français</h3>
    <button type="button" class="btn btn--inverse btn--small" onclick="copyBio(this, 'bio-fr')">
      <i class="fas fa-copy" aria-hidden="true"></i> Copier
    </button>
  </div>
  <div id="bio-fr" class="bio-snippet__text">
    <p>Arthur Ouaknine est chercheur postdoctorant à l'Université McGill et au Mila – Institut québécois d'intelligence artificielle, où il travaille sur l'apprentissage profond multimodal et multi-tâches pour la télédétection et le suivi de la biodiversité. Il est titulaire de la bourse postdoctorale Entrepreneur d'IVADO, qui soutient ses travaux en surveillance forestière.</p>
    <p>Il a obtenu son doctorat en informatique de l'Institut Polytechnique de Paris. Il a précédemment cofondé et occupé le poste de directeur technique (CTO) de Rubisco AI, une startup spécialisée dans la surveillance de projets de restauration forestière. Il a également été membre de l'équipe de Climate Change AI, où il a co-organisé les ateliers Climate Change AI aux conférences internationales ICLR 2024 et NeurIPS 2024.</p>
  </div>
</div>

<script>
function copyBio(btn, id) {
  var el = document.getElementById(id);
  if (!el) return;
  // Join paragraphs with a blank line, collapse extra whitespace.
  var paragraphs = Array.prototype.map.call(el.querySelectorAll('p'), function (p) {
    return p.innerText.trim();
  });
  var text = paragraphs.join('\n\n');
  var original = btn.innerHTML;
  var done = function () {
    btn.innerHTML = '<i class="fas fa-check" aria-hidden="true"></i> ' +
      (id === 'bio-fr' ? 'Copié' : 'Copied');
    setTimeout(function () { btn.innerHTML = original; }, 2000);
  };
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(done).catch(function () { fallbackCopy(text); done(); });
  } else {
    fallbackCopy(text);
    done();
  }
}
function fallbackCopy(text) {
  var ta = document.createElement('textarea');
  ta.value = text;
  ta.setAttribute('readonly', '');
  ta.style.position = 'absolute';
  ta.style.left = '-9999px';
  document.body.appendChild(ta);
  ta.select();
  try { document.execCommand('copy'); } catch (e) {}
  document.body.removeChild(ta);
}
</script>
