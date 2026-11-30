<p align="center">
  <img src="assets/header.svg" alt="Kotaro Omote (表 紘太朗), out-of-distribution detection, Keio University SFC" width="100%">
</p>

I'm a third-year undergraduate working on **out-of-distribution (OOD) detection**: how a model can tell that an input lies outside what it has learned. Lately I read the answer from what a frozen diffusion model already knows, without training anything new.

### Research

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/omotes24/BURST"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omotes24/BURST/main/assets/burst-logo-dark.svg">
        <img src="https://raw.githubusercontent.com/omotes24/BURST/main/assets/burst-logo.svg" alt="BURST" height="34">
      </picture></a>
      <p>OOD detection with a frozen diffusion model. A training image and its transpose set the unit of length for nearest-neighbour distances in the denoiser's features.</p>
      <p><b>96.5%</b> mean AUROC&ensp;·&ensp;<b>1</b> forward pass, stopped part-way&ensp;·&ensp;<b>0</b> trained parameters</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/maf-logo.svg" alt="MAF" height="34">
      <p>Ultra-near OOD detection for wildlife images. The Mahalanobis geometry of the feature space flags unknown species that look almost like known ones.</p>
      <p><b>MIRU 2026 Interactive Presentation Award</b>&ensp;·&ensp;15 of 932 presentations (<a href="https://www.keio.ac.jp/ja/sfc-pem/news/20261109/">news</a>)</p>
    </td>
  </tr>
</table>

### Projects

**Wildlife detector in Tsuruoka**&ensp;<sub>team project</sub><br>
An on-device detector on NVIDIA Jetson, installed on municipal land in Tsuruoka, Yamagata, to detect and track wild animals coming near town.

### Activity

<img src="https://raw.githubusercontent.com/omotes24/omotes24/output/profile-graph.svg" alt="Contributions, activity and languages over the past year" width="100%">
