---
layout: archive
title: "Selected publications"
permalink: /publications/
author_profile: true
---

<p style="margin-bottom: 2em;">My research focuses on computer vision and machine learning applied to remote sensing. More specifically, I am interested in multi-modal and multi-task deep learning for biodiversity applications.
</p>
{% if site.author.googlescholar %}The full list of publications and preprints is available on <u><a href="{{ site.author.googlescholar }}">my Google Scholar profile</a>.</u>{% endif %}

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

<div class="section-header" style="margin-top: 3em;">
  <h2>Conferences and Journals</h2>
</div>

**Towards Consistent Geospatial Representations: Aligning One Encoder to Many Foundation Models**  
{% include authors.html keys="arthur-ouaknine,david-rolnick" %}.  
*NeurIPS Workshop 2026*  
<a href="https://arxiv.org/abs/2610.28313" class="pub-link pub-link--paper">Paper</a>  

**Estimating Individual Tree Height and Species from UAV Imagery**  
{% include authors.html keys="jannik-endres,etienne-laliberte,david-rolnick,arthur-ouaknine" %}.  
*ECCV 2026*  
<a href="https://rolnicklab.github.io/DINOvTree/" class="pub-link pub-link--page">Page</a>
<a href="https://arxiv.org/abs/2603.23669" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/RolnickLab/DINOvTree" class="pub-link pub-link--code">Code</a>
<a href="https://huggingface.co/datasets/jannikend/birch-trees" class="pub-link pub-link--dataset">Dataset</a>  

**SelvaMask: Segmenting Trees in Tropical Forests and Beyond**  
{% include authors.html keys="simon-olivier-duguay,hugo-baudchon,etienne-laliberte,helene-muller-landau,gonzalo-rivas-torres,arthur-ouaknine" %}.  
*ArXiv 2026*  
<a href="https://arxiv.org/abs/2602.02426" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/hugobaudchon/CanopyRS" class="pub-link pub-link--code">Code CanopyRS</a>
<a href="https://github.com/hugobaudchon/geodataset" class="pub-link pub-link--code">Code geodataset</a>
<a href="https://huggingface.co/datasets/CanopyRS/SelvaMask" class="pub-link pub-link--dataset">Dataset</a>  

**SelvaBox: A high-resolution dataset for tropical tree crown detection**  
{% include authors.html keys="hugo-baudchon,arthur-ouaknine,martin-weiss,melisande-teng,thomas-r-walla,antoine-caron-guay,christopher-pal,etienne-laliberte" %}.  
*ICLR 2026*  
<a href="https://arxiv.org/abs/2507.00170" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/hugobaudchon/CanopyRS" class="pub-link pub-link--code">Code CanopyRS</a>
<a href="https://github.com/hugobaudchon/geodataset" class="pub-link pub-link--code">Code geodataset</a>
<a href="https://huggingface.co/datasets/CanopyRS/SelvaBox" class="pub-link pub-link--dataset">Dataset</a>  

**Bringing SAM to new heights: Leveraging elevation data for tree crown segmentation from drone imagery**  
{% include authors.html keys="melisande-teng,arthur-ouaknine,etienne-laliberte,yoshua-bengio,david-rolnick,hugo-larochelle" %}.  
*NeurIPS 2025*  
<a href="https://arxiv.org/abs/2506.04970" class="pub-link pub-link--paper">Paper</a>  

**GreenHyperSpectra: A multi-source hyperspectral dataset for global vegetation trait prediction**  
{% include authors.html keys="eya-cherif,arthur-ouaknine,luke-a-brown,phuong-d-dao,kyle-r-kovach,bing-lu,daniel-mederer,hannes-feilhauer,teja-kattenborn,david-rolnick" %}.  
*NeurIPS 2025 (Dataset & Benchmark Track)*  
<a href="https://arxiv.org/abs/2507.06806" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/echerif18/HyspectraSSL" class="pub-link pub-link--code">Code</a>
<a href="https://huggingface.co/datasets/Avatarr05/GreenHyperSpectra" class="pub-link pub-link--dataset">Dataset</a>  

**FoMo: Multi-Modal, Multi-Scale and Multi-Task Remote Sensing Foundation Models for Forest Monitoring**  
{% include authors.html keys="nikolaos-ioannis-bountos,arthur-ouaknine,ioannis-papoutsis,david-rolnick" %}.  
*AAAI 2025*  
<a href="https://arxiv.org/abs/2312.10114" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/RolnickLab/FoMo-Bench" class="pub-link pub-link--code">Code and Data</a>  

**Tree semantic segmentation from aerial image time series**  
{% include authors.html keys="venkatesh-ramesh,arthur-ouaknine,david-rolnick" %}.  
*Environmental Data Science 2025*  
<a href="https://arxiv.org/abs/2407.13102" class="pub-link pub-link--paper">Paper</a>  

**OpenForest: A data catalogue for machine learning in forest monitoring**  
{% include authors.html keys="arthur-ouaknine,teja-kattenborn,etienne-laliberte,david-rolnick" %}.  
*Environmental Data Science 2024*  
<a href="https://arxiv.org/abs/2311.00277" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/RolnickLab/OpenForest" class="pub-link pub-link--code">Code and Data</a>  


**Raw High-Definition Radar for Multi-Task Learning**  
{% include authors.html keys="julien-rebut,arthur-ouaknine,waqas-malik,patrick-perez" %}.  
*CVPR 2022*  
<a href="https://arxiv.org/abs/2112.10646" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/valeoai/radial" class="pub-link pub-link--code">Code and Data</a>  



**Multi-View Radar Semantic Segmentation**  
{% include authors.html keys="arthur-ouaknine,alasdair-newson,patrick-perez,florence-tupin,julien-rebut" %}.  
*ICCV 2021*  
<a href="https://arthurouaknine.github.io/codeanddata/mvrss" class="pub-link pub-link--page">Page</a>
<a href="https://arxiv.org/abs/2103.16214" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/valeoai/MVRSS" class="pub-link pub-link--code">Code</a>
<a href="https://arthurouaknine.github.io/files/posters/ICCV2021_poster.pdf" class="pub-link pub-link--poster">Poster</a>  


**CARRADA Dataset: Camera and Automotive Radar with Range-Angle-Doppler Annotations**  
{% include authors.html keys="arthur-ouaknine,alasdair-newson,julien-rebut,florence-tupin,patrick-perez" %}.  
*ICPR 2020*  
<a href="https://arthurouaknine.github.io/codeanddata/carrada" class="pub-link pub-link--page">Page</a>
<a href="https://arxiv.org/abs/2005.01456" class="pub-link pub-link--paper">Paper</a>
<a href="https://github.com/valeoai/carrada_dataset" class="pub-link pub-link--code">Code</a>
<a href="https://arthurouaknine.github.io/codeanddata/carrada" class="pub-link pub-link--dataset">Dataset</a>
<a href="https://arthurouaknine.github.io/files/posters/ICPR2020_poster.pdf" class="pub-link pub-link--poster">Poster</a>


---

<div class="section-header" style="margin-top: 3em;">
  <h2>PhD Thesis</h2>
</div>

**Deep learning for radar data exploitation of autonomous vehicle**  
**Arthur Ouaknine**  
*Institut Polytechnique de Paris, Télécom Paris, 2022*  
<a href="https://arxiv.org/abs/2203.08038" class="pub-link pub-link--paper">Thesis</a>  

---

<div class="section-header" style="margin-top: 3em;">
  <h2>Blog Posts</h2>
</div>

<p>Check out my <a href="/blog-posts/">blog posts</a> for more informal writings and tutorials.</p>