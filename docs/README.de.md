<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="README.tr.md">Türkçe</a> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=de"><img src="cover.de.png" width="100%" alt="AMD Radeon RX 7800 XT · Interaktive 3D-Demontage"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=de">3D-Modell öffnen</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">HTML herunterladen</a> · <a href="#controls">Steuerung</a> · <a href="#sources">Quellen</a>
</p>

## Was steckt unter den Lüftern?

Nimm die Abdeckung und den Kühlkörper ab. Rund um die Navi-32-GPU liegen acht Speicherchips. Drehe die Platine um und zoome an die winzigen Kondensatoren direkt hinter der GPU heran.

Du kannst jedes der **2.133 Bauteile** auswählen, abnehmen und drehen. Zu jedem gibt es eine kurze Erklärung und technische Details unter „So funktioniert es“.

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=de&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="Explosionsansicht, GPU und Bauteile auf der Rückseite der Platine"></picture></a>

### In einer Minute ausprobieren

1. Wähle **Tour starten**. Die Tour dauert 2 Minuten und 17 Sekunden und kommt ohne Ton aus.
2. Pausiere bei etwa [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=de&t=42), wenn sich der Kühlkörper hebt.
3. Öffne **Bauteile** und suche nach [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=de&t=42&part=0408). Wähle den Keramikkondensator aus, um ihn zu vergrößern.
4. Klicke auf **Abnehmen**. Eine gestrichelte Linie zeigt den Einbauort. Mit **Einzeln** kannst du die Kontakte genau betrachten.
5. Wähle **Fortsetzen**. Der Kondensator kehrt an seinen Platz zurück und der Kühlkörper bewegt sich nahtlos weiter.

<a id="controls"></a>
## Steuerung

| Aktion | Smartphone | Computer |
| --- | --- | --- |
| Drehen | Mit einem Finger ziehen | Mit linker Maustaste ziehen oder Pfeiltasten drücken |
| Zoomen | Zwei Finger auseinander- oder zusammenziehen | Mausrad über der gewünschten Stelle drehen |
| Verschieben | Mit zwei Fingern ziehen | Mit rechter oder mittlerer Maustaste ziehen |
| Um die Blickachse drehen | Zwei Finger drehen | Umschalttaste beim Ziehen halten oder Q / E drücken |
| Bauteil vergrößern | Doppeltippen | Doppelklick oder F |
| Karte umdrehen | Taste zum Umdrehen | B |
| Gesamtansicht | Rahmensymbol | Pos1 |

### Erste Schritte

Öffne das Modell auf dem Smartphone oder Computer in einem Browser mit WebGL. Über das Globussymbol wechselst du die Sprache. Am Computer kannst du auch `index.html` herunterladen und offline öffnen.

Eine einzige HTML-Datei enthält die Szene, die Geometrie, Erklärungen in 11 Sprachen, [Three.js](https://threejs.org/) und [Manrope](https://github.com/sharanda/manrope) samt Lizenzen. Ein Build oder Server ist nicht erforderlich.

<a id="sources"></a>
## Genauigkeit des Modells

Vorlage ist das Referenzdesign der **Radeon RX 7800 XT Made by AMD**. Beide Seiten der Platine, der Kühler und die Befestigungen wurden anhand von Fotos rekonstruiert. Abmessungen, verdeckte Flächen, Leiterbahnen und einige Kleinteile sind angenähert. Die Beschreibungen weisen auf unbestätigte Werte und Schaltungsfunktionen hin.

Im Lernmodell lassen sich auch verlötete Teile abnehmen. Für eine Reparatur benötigst du die Unterlagen der jeweiligen Platine.

- Daten der Referenzkarte — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- Platine und Stromversorgung — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- Kühlsystem — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- Fotos der zerlegten Karte — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- Gehäuse, Anschlüsse und Abmessungen — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
