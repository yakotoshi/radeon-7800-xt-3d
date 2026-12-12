<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ru.md">Русский</a> · <strong>Français</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=fr"><img src="cover.fr.png" width="100%" alt="AMD Radeon RX 7800 XT · Démontage 3D interactif"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=fr">Ouvrir le modèle 3D</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">Télécharger le HTML</a> · <a href="#controls">Commandes</a> · <a href="#sources">Sources</a>
</p>

## Que cachent les ventilateurs ?

Retirez le carénage et le dissipateur pour découvrir le GPU Navi 32 entouré de huit puces mémoire. Retournez la carte et zoomez sur les minuscules condensateurs juste derrière le GPU.

Sélectionnez, retirez et faites pivoter chacune des **2 133 pièces**. Une explication courte présente son rôle et « Fonctionnement » donne plus de détails.

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=fr&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="Vue éclatée, GPU et composants au dos du circuit imprimé"></picture></a>

### À essayer en une minute

1. Sélectionnez **Lancer la visite**. La visite silencieuse dure 2 minutes et 17 secondes.
2. Faites une pause vers [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=fr&t=42) pendant que le dissipateur se soulève.
3. Ouvrez **Pièces** et cherchez [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=fr&t=42&part=0408). Sélectionnez le condensateur céramique pour zoomer.
4. Choisissez **Retirer**. Une ligne pointillée indique l’emplacement initial. Utilisez **Isoler** pour examiner les contacts de près.
5. Sélectionnez **Reprendre**. Le condensateur revient à sa place et le dissipateur poursuit son mouvement au point où il s’était arrêté.

<a id="controls"></a>
## Commandes

| Action | Téléphone | Ordinateur |
| --- | --- | --- |
| Tourner | Glisser un doigt | Glisser avec le bouton gauche ou utiliser les flèches |
| Zoom | Pincer ou écarter deux doigts | Utiliser la molette sur la zone |
| Déplacer | Glisser deux doigts | Glisser avec le bouton droit ou central |
| Roulis | Faire pivoter deux doigts | Maj + glisser ou Q / E |
| Centrer une pièce | Toucher deux fois | Double-clic ou F |
| Retourner la carte | Bouton Retourner | B |
| Recadrer | Bouton de cadrage | Début |

### Premiers pas

Ouvrez le modèle sur téléphone ou ordinateur dans un navigateur compatible WebGL. Utilisez le globe pour changer de langue. Sur ordinateur, vous pouvez également télécharger et ouvrir `index.html` hors connexion.

Un seul fichier HTML regroupe la scène, la géométrie, les explications, les 11 langues, [Three.js](https://threejs.org/) et [Manrope](https://github.com/sharanda/manrope), ainsi que les licences de la bibliothèque et de la police. Aucune compilation ni aucun serveur ne sont nécessaires.

<a id="sources"></a>
## Précision du modèle

Le modèle reprend la conception de référence **Radeon RX 7800 XT Made by AMD**. Les deux faces du circuit, le refroidisseur et les fixations ont été reconstitués d’après des photos. Les dimensions, les surfaces cachées, les pistes et certains petits composants sont approximatifs. Les notes des pièces signalent les valeurs nominales et les fonctions qui restent à confirmer.

Même les pièces soudées peuvent se détacher virtuellement. Ce modèle pédagogique explique le fonctionnement de la carte. Pour les réparations, consultez la documentation de votre modèle exact.

- Caractéristiques de la carte de référence — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- Circuit imprimé et alimentation — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- Refroidissement — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- Photos du démontage — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- Extérieur, ports et dimensions — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
