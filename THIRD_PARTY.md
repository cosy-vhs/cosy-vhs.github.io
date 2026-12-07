# Composants tiers

Cosy n'embarque que du code et des polices sous licences libres. Les fichiers vendorisés sont gardés à l'identique
(leurs empreintes SHA-256 sont vérifiées par `tools/vendor_three.py --check` et `tools/vendor_fonts.py --check`).

## Bibliothèque JavaScript

| Composant | Version | Licence | Source | Dans le dépôt |
|---|---|---|---|---|
| three.js | 0.187.0 (r187) | MIT — © 2010-2026 three.js authors | paquet npm `three` (`https://registry.npmjs.org/three/-/three-0.187.0.tgz`, intégrité sha512 vérifiée) | `web/vendor/three-0.187.0/` (avec `LICENSE`, `SHA256SUMS`, `SOURCE.json`) |

Seuls les fichiers utilisés sont vendorisés : `build/three.module.js`, `build/three.core.js` et quelques addons de
`examples/jsm/` (post-traitement, shaders associés, `RoundedBoxGeometry`, `BufferGeometryUtils`,
`RectAreaLight*Lib`, `RoomEnvironment`, `GLTFLoader` avec `SkeletonUtils`).

## Polices (SIL Open Font License 1.1)

Chaque dossier de `web/vendor/fonts/` contient le texte intégral de sa licence (`OFL.txt`), reproduit tel quel,
avec les mentions de droits d'auteur que l'OFL impose de conserver. Sources épinglées dans
`web/vendor/fonts/FONTS.lock.json` : dépôt `github.com/google/fonts` au commit
`6ebe737e44fd64ee736bbc6feed6136a6dbfd222`, et la version v0.46 de DSEG.

| Famille | Fichiers | Titulaire des droits | Source |
|---|---|---|---|
| Anton | Regular | The Anton Project Authors | `google/fonts` `ofl/anton` |
| Righteous | Regular | Brian J. Bonislawsky DBA Astigmatic (AOETI) | `google/fonts` `ofl/righteous` |
| Cinzel | variable (400–900) | The Cinzel Project Authors | `google/fonts` `ofl/cinzel` |
| Monoton | Regular | Vernon Adams | `google/fonts` `ofl/monoton` |
| Archivo Narrow | variable (400–700) | The Archivo Narrow Project Authors | `google/fonts` `ofl/archivonarrow` |
| Barlow Condensed | Regular, SemiBold, Bold | The Barlow Project Authors | `google/fonts` `ofl/barlowcondensed` |
| Kalam | Regular, Bold | Indian Type Foundry | `google/fonts` `ofl/kalam` |
| VT323 | Regular | The VT323 Project Authors | `google/fonts` `ofl/vt323` |
| Atkinson Hyperlegible | Regular, Bold | Braille Institute of America, Inc. | `google/fonts` `ofl/atkinsonhyperlegible` |
| DSEG7 Classic, DSEG14 Classic | Regular, Bold | keshikan (nom de police réservé « DSEG ») | `github.com/keshikan/DSEG`, version v0.46 (`fonts-DSEG_v046.zip`) |

Les variantes variables de Cinzel et d'Archivo Narrow sont renommées `*-Variable.ttf` (sans crochets) ; leur
contenu est inchangé.

## ffmpeg (non redistribué)

ffmpeg et ffprobe (LGPL/GPL selon la compilation) ne sont **pas** dans le dépôt. Cosy utilise l'ffmpeg déjà installé
(réglage `ffmpeg.dir`, `PATH`, Homebrew…) ou, sous Windows, le lanceur propose de télécharger l'archive décrite dans
`tools/ffmpeg.lock.json` (SHA-256 épinglé) vers `tools/ffmpeg/`, dossier ignoré par git. C'est FFmpeg 9.1 compilé
par [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) en version « lgpl » « shared » (`ffmpeg.exe`,
`ffprobe.exe` et les DLL des bibliothèques d'FFmpeg, ni libx264 ni aucune bibliothèque GPL), sous **LGPL 3 ou
ultérieure** (`--enable-version3`, avec une soixantaine de bibliothèques liées dedans). L'archive vient directement de
BtbN, Cosy ne la redistribue pas, et sa licence (`LICENSE.txt`) accompagne les fichiers extraits. Cosy pour Windows
n'embarque pas ce build mais le sien (plus bas).

## Contenus récupérés à l'exécution (jamais dans le dépôt)

- **Textes de Wikipédia** (résumés) : licence Creative Commons Attribution - Partage dans les mêmes conditions 4.0
  (CC BY-SA 4.0). Ils sont mis en cache dans le dossier de données de l'utilisateur et crédités sur les jaquettes et
  dans la carte de gros plan (« Wikipédia — CC BY-SA 4.0 »).
- **Données de Wikidata** : CC0.
- **Affiches** (Wikimedia Commons, Wikipédia) : licences variées, parfois non libres. Elles sont téléchargées pour
  un usage privé, gardées dans le cache local de l'utilisateur, jamais commitées ni redistribuées.
- Seuls des titres nettoyés sont envoyés à Wikimédia, avec un User-Agent anonyme (`Cosy/<version> (vidéothèque
  locale) Python-urllib/<x.y>`).

## Textures photographiées (redistribuées)

Elles proviennent de [Poly Haven](https://polyhaven.com) et sont placées sous **CC0 1.0** (domaine public, sans
attribution obligatoire). Elles sont rangées dans `web/assets/tex/<nom>/` (`diff`, `nor`, `arm`, `rough`). On les
récupère avec `tools/fetch_textures.py`, qui vérifie leurs empreintes md5.

| Texture Poly Haven | Résolution | Usage |
|---|---|---|
| herringbone_parquet | 2k | parquet à bâtons rompus |
| dark_wood | 2k (diffuse), 1k | meubles, bibliothèques, coffre de la télé |
| velour_velvet | 1k (relief, rugosité) | velours du canapé |
| ceiling_interior | 1k | plafond |
| plaster_grey_04 | 1k (relief, rugosité) | grain de la peinture des boiseries |
| dirty_carpet | 1k (relief, rugosité) | fibres du tapis |
| rough_linen | 1k (relief, rugosité) | rideaux, abat-jour |
| wool_boucle | 1k (relief) | laine du plaid |
| book_pattern | 1k (relief) | toile des livres |

## Meubles scannés (redistribués)

Ce sont des modèles glTF de [Poly Haven](https://polyhaven.com), sous **CC0 1.0**, avec des textures 1k. Ils sont
rangés dans `web/assets/models/<nom>/` (`.gltf`, `.bin`, `textures/`). On les récupère avec `tools/fetch_models.py`,
qui vérifie leurs empreintes md5.

| Modèle Poly Haven | Place dans la pièce |
|---|---|
| sofa_03 | le canapé (remplace le canapé procédural une fois chargé) |
| throw_pillows_01 | coussins sur le canapé |
| mid_century_lounge_chair | fauteuil en cuir, tourné vers la télé |
| vintage_cabinet_01 | buffet en bois foncé contre le mur de droite |
| hanging_picture_frame_02 | tableau au-dessus du canapé |
| mantel_clock_01 | pendule sur le rebord de la fenêtre |
| ceramic_vase_02 | vase dans le coin, côté fenêtre |
| wicker_basket_02 | panier en osier au bout du canapé |

## Sons enregistrés par l'utilisateur (non redistribués)

Le dossier `sons/` du dossier de données accueille les enregistrements personnels de pluie et de tonnerre. Ils ne
sont jamais commités : `*.mp3` est ignoré par git, et leur licence regarde l'utilisateur.

## Outils de développement (hors exécution, non redistribués)

| Outil | Version | Licence | Emplacement |
|---|---|---|---|
| puppeteer-core | 25.17.0 | Apache-2.0 | installé dans `build/devtools` (ignoré par git), voir `tests/e2e/package.json` |

Les images factices de `web/mock/` sont générées par `tools/make_mock_data.py` avec les sources de test intégrées
d'ffmpeg (motifs, fractales, dégradés) : aucune œuvre protégée. Les marques d'appareils (« Veillée », MV-12, DV-3)
et les éditeurs vidéo (« Comète Vidéo », « Ciné-Lune », « Vidéo Grenier », « Nébuleuse ») sont fictifs.

## Appli iPhone : FFmpeg (LGPL 2.1 ou ultérieure)

Sans ordinateur, l'appli lit les formats qu'AVFoundation ne lit pas (MKV, AVI, WMV, VOB…) avec
[FFmpeg](https://ffmpeg.org) 9.1, compilé par `tools/build_ffmpeg_ios.sh` (source officielle, somme de contrôle
vérifiée) en bibliothèques statiques limitées aux démultiplexeurs et décodeurs, sans composant GPL. Le résultat
(`apple/Vendor/FFmpeg.xcframework`) n'est pas dans le dépôt. Conformément à la LGPL, le script permet de le
refaire, et donc de relier l'appli à une autre version de la bibliothèque.

## Application Mac (Cosy.app) : Python et FFmpeg livrés

`tools/build_mac_app.sh` fabrique Cosy.app, qui contient (rien de tout cela n'est dans le dépôt) :

- **CPython 3.12** (licence PSF), dans la compilation relocalisable de
  [python-build-standalone](https://github.com/astral-sh/python-build-standalone) (licence MPL 2.0 pour les
  scripts de compilation), version épinglée par `tools/fetch_python_mac.py` (SHA-256 du fichier `SHA256SUMS`
  officiel). Elle embarque aussi les bibliothèques de la bibliothèque standard (OpenSSL : Apache 2.0, SQLite :
  domaine public, zlib, bzip2, xz, libffi, expat… sous leurs licences libres). Leurs textes sont dans
  `python/lib/python3.12/` et dans les notes de la compilation ; les éléments inutiles au serveur (tests, IDLE,
  Tk) sont retirés.
- **FFmpeg 9.1** (LGPL 2.1 ou ultérieure), compilé par `tools/build_ffmpeg_mac.sh` depuis la source officielle
  (somme de contrôle vérifiée), **sans composant GPL** ni libx264 : l'encodage H.264 passe par VideoToolbox, le
  codeur matériel du Mac. La licence accompagne les binaires (`tools/ffmpeg/LICENSE.txt` dans l'appli) ; le
  script permet de les refaire et de les remplacer, conformément à la LGPL.

## Application Windows (Cosy pour Windows) : Python, FFmpeg, .NET et WebView2 livrés

`tools/build_windows_app.ps1` fabrique l'appli et son paquet MSIX, qui contiennent (rien de tout cela n'est dans le
dépôt) :

- **CPython 3.12** (licence PSF), dans la compilation de python-build-standalone pour Windows (mêmes licences que
  pour le Mac, ci-dessus), version épinglée par `tools/fetch_python_win.py` ; sa licence est `python/LICENSE.txt`.
- **FFmpeg 9.1** (LGPL 2.1 ou ultérieure), compilé par `tools/build_ffmpeg_win.sh` depuis la même source officielle
  que pour le Mac (somme de contrôle vérifiée), avec le compilateur de MSYS2 (`tools/fetch_msys2_win.py`).
  - Il est **sans composant GPL**, sans libx264 et sans version 3 : l'encodage H.264 passe par le codeur de la carte
    graphique (NVENC, AMF) ou par Media Foundation (Windows).
  - Seuls trois éléments viennent d'ailleurs : **zlib** (licence zlib) et les en-têtes de **NVENC** (nv-codec-headers,
    MIT) et d'**AMF** (MIT), tels que MSYS2 les fournit.
  - La licence accompagne les binaires (`app/tools/ffmpeg/LICENSE.txt`), et celles des trois autres sont dans
    `app/tools/ffmpeg/licenses/`.
  - Conformément à la LGPL, la source d'FFmpeg, celles de zlib et des en-têtes (paquets source de MSYS2 ; pour AMF,
    les en-têtes eux-mêmes, son paquet source portant tout le kit d'AMD) et les deux scripts sont publiés avec chaque
    version de l'appli, dans la version `windows-v<version>` du dépôt public du site, que nomme
    `app/tools/ffmpeg/SOURCE.txt`.
- **.NET 10** (runtime et Windows Forms, licence MIT, © .NET Foundation et contributeurs), embarqué dans l'appli ;
  ses licences et les notices de ses propres composants sont dans `licenses/dotnet/` et `licenses/windowsdesktop/`.
- **Microsoft Edge WebView2 SDK** (`Microsoft.Web.WebView2`, licence de type BSD, © Microsoft) : la bibliothèque qui
  affiche le panneau dans le moteur WebView2 de Windows (le moteur lui-même vient de Windows et n'est pas livré) ;
  licence et notice dans `licenses/webview2/`.

## Outils de développement (non livrés)

- **XcodeGen** (MIT) fabrique le projet Xcode de `apple/` à partir de `apple/project.yml`. Il n'est pas dans le
  dépôt.
- Les modèles USDZ de `apple/Cosy/Resources/Models/` sont produits par notre propre code (three.js
  `USDZExporter`, MIT, déjà vendorisé), puis compressés par `usdcrush` (outil de macOS). Ils contiennent les
  textures et le canapé scanné de Poly Haven listés plus haut (CC0), réduits à 1024 px. La texture du bois des
  étagères de l'appli est `dark_wood` (CC0), copiée depuis `web/assets/tex/`.

## Films de la démonstration (applis iPhone et Android, téléchargés à la demande, jamais livrés avec l'appli)

« Télécharger des films libres » récupère en 480p des films libres partout : d'abord depuis une copie identique,
publiée avec ses crédits dans la version `demo-films` du dépôt public du site
(https://github.com/cosy-vhs/cosy-vhs.github.io/releases/tag/demo-films), sinon sur Wikimedia Commons, d'où elle vient.
Leurs crédits sont affichés dans l'appli (Réglages › Les vidéos › Télécharger des films libres) :

| Film | Auteur | Licence |
|---|---|---|
| Elephants Dream (2006) | Blender Foundation | CC BY 2.5 |
| Big Buck Bunny (2008) | Blender Foundation | CC BY 3.0 |
| Sintel (2010) | Blender Foundation | CC BY 3.0 |
| Tears of Steel (2012) | Blender Foundation | CC BY 3.0 |
| Cosmos Laundromat (2015) | Blender Institute | CC BY-SA 3.0 |
| Spring (2019) | Blender Animation Studio | CC BY 4.0 |
| Sprite Fright (2021) | Blender Studio | CC BY 4.0 |

Les affiches officielles des sept films Blender viennent aussi de Wikimedia Commons, sous la même licence que leur film .

Les quatre vidéos livrées avec l'appli (`apple/Cosy/Resources/Demo`) sont dessinées par ffmpeg lui-même
(`tools/make_demo_videos.sh`) : aucun droit.

## Appli Android (`android/`) : bibliothèques livrées dans l'APK

Toutes sont récupérées par Gradle (Google Maven, Maven Central) aux versions de `android/gradle/libs.versions.toml`.

| Composant | Version | Licence |
|---|---|---|
| Filament, gltfio, filament-utils (Google) | 1.81.0 | Apache 2.0 |
| AndroidX : Compose, Material 3, Activity, Core, Lifecycle, WebKit, Window, CameraX, SplashScreen | voir le catalogue | Apache 2.0 |
| Media3 ExoPlayer (HLS, OkHttp, Decoder) | 1.11.1 | Apache 2.0 |
| Extension FFmpeg de Media3 (`android/app/src/main/java/androidx/media3/decoder/ffmpeg`, `src/main/cpp/media3`, copiée de la version 1.11.1, licence jointe) | 1.11.1 | Apache 2.0 |
| OkHttp (Square) | 5.5.1 | Apache 2.0 |
| ZXing core (lecture des codes QR) | 3.5.4 | Apache 2.0 |
| kotlinx.coroutines, kotlinx.serialization (JetBrains) | 1.11.0, 1.13.0 | Apache 2.0 |

**FFmpeg 9.1** (LGPL 2.1 ou ultérieure) : le son qu'Android ne décode pas (AC3, E-AC3, DTS, TrueHD…, par l'extension
de Media3) et les vidéos qu'il ne lit pas du tout (WMV, Theora, RealVideo…, par `src/main/cpp/film.c`). Compilé par
`tools/build_ffmpeg_android.sh` depuis la source officielle (somme de contrôle vérifiée), limité aux démultiplexeurs et
décodeurs, sans composant GPL, en **bibliothèques partagées** (`libavformat.so`, `libavcodec.so`…) livrées telles quelles
dans l'APK : conformément à la LGPL, on peut les remplacer par une autre version compilée de la même façon. Le résultat
(`android/vendor/ffmpeg`) n'est pas dans le dépôt. La source de FFmpeg et le script accompagnent chaque version publiée.

Les modèles 3D de l'appli (`android/app/src/main/assets/models/*.glb`) sont exportés de la pièce web par
`tools/export_glb.mjs` : ils contiennent les textures CC0 et les meubles scannés CC0 listés plus haut.

Outils de développement (non livrés) : les outils de Filament pour Mac (`matc`, `cmgen`, version 1.81.0, Apache 2.0),
dans `build/devtools/filament`, téléchargés depuis les versions publiées de Filament sur GitHub.
