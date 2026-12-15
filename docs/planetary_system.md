# 🪐 El Sistema Planetario y Dimensiones Estelares

En **Sci-Fi Meets Magic**, el viaje dimensional clásico mediante portales ha sido redefinido: el universo está articulado como una **galaxia multiescalar** mediante **Advanced Rocketry** (`config/advRocketry/planetDefs.xml`).

Para acceder a las dimensiones de fantasía y mundos lejanos, el jugador debe investigar satélites, construir cohetes espaciales multietapa, producir combustible y equipar trajes presurizados con soporte vital.

---

## 🌟 1. Dimensiones de Magia e Historia Mapeadas como Planetas

Uno de los mayores atractivos del modpack es la asignación de las dimensiones mágicas nativas a coordenadas planetarias reales:

| Nombre del Planeta | DIM ID | Mod de Origen | Atmósfera / Condiciones | Rol en el Juego |
| :--- | :--- | :--- | :--- | :--- |
| **Twilight Planet** | `7` | *The Twilight Forest* | Bosque crepuscular eterno. | Mazmorras, progresión de jefes y recursos de transformación mágica. |
| **Betweenworld** | `20` | *The Betweenlands* | Pantano hostil, corrosión y niebla. | Alquimia herbal, minerales sulfurosos y combate hardcore. |
| **Aether World** | `5` | *The Aether Legacy* | Islas flotantes de baja densidad. | Mazmorras celestiales (Bronce, Plata, Oro) y artefactos de valquirias. |
| **Lost Planet** | `111` | *The Lost Cities* | Metrópolis en ruinas posapocalíptica. | Alta densidad de spawners, tecnología abandonada y rascacielos infestados. |

---

## ☀️ 2. El Sistema Solaire (Sistema Solar Principal)

El sistema estelar primario cuenta con la estrella madre *Solaire* y cuerpos celestes con recursos específicos:

### Tierra y Luna
* **Earth (DIM ID 0):** Planeta de origen del jugador.
* **Luna (DIM ID 502):**
  - **Gravedad:** 5% de la gravedad terrestre.
  - **Biomas:** `advancedrocketry:moon`.
  - **Minerales:** Mineral de LibVulpes (`libvulpes:ore0`, Rutilo/Dilitio) entre capas Y=1 y Y=32.

### Planetas Interiores
* **Mercury (DIM ID 500):** Superficie de roca caliente a 628 K, atmósfera extrema. Bioma `advancedrocketry:hotdryrock`.
* **Venus (DIM ID 501):** Mundo hipercaliente (737 K), bioma volcánico y lluvia ácida.

### Marte y sus Lunas
* **Mars (DIM ID 503):** Clima desértico rojizo marciano, base ideal para minería pesada.
  * **Phobos (DIM ID 504):** Luna diminuta de baja gravedad.
  * **Deimos (DIM ID 505):** Segunda luna marciana.

### Júpiter y sus Lunas (Zona de Alto Valor)
* **Jupiter (DIM ID 515):** Gigante gaseoso de hidrógeno.
  * **Io (DIM ID 516):** Mundo de lava activo, temp 493 K, bioma `advancedrocketry:volcanic`.
  * **Europa (DIM ID 517):**
    - Temp: 344 K. Bioma `advancedrocketry:crystalchasms`.
    - **Generación exclusiva de minerales:**
      - `basemetals:starsteel_ore` (Mineral de Acero Estelar) (Y=1 a Y=32).
      - `basemetals:platinum_ore` (Mineral de Platino) (Y=1 a Y=32).
  * **Ganymede (DIM ID 518):**
    - Temp 241 K. Bioma `advancedrocketry:hotdryrock`.
    - **Rol:** Zona de anidación de dragones (*Ice and Fire*).
  * **Callisto (DIM ID 519):**
    - ⚠️ **Estado Crítico:** Presenta congelamiento recurrente al cargarse. Causa identificada: mezcla el bioma `twilightforest:twilight_clearing` junto a biomas mutados y Biomes O' Plenty dentro del generador de Advanced Rocketry.

### Saturno, Urano y Neptuno
* **Saturn (DIM ID 507):** Gigante gaseoso con 7 lunas explorables (*Mimas, Enceladus, Tethys, Dione, Rhea, Titan [513], Iapetus*).
* **Uranus (DIM ID 520):** Gigante helado con la luna *Miranda (521)*.
* **Neptune (DIM ID 522):** Con la luna gélida *Triton (523)*.
* **Pluto (DIM ID 524) y Charon (DIM ID 525):** El confín helado del sistema solar.

---

## 🚀 3. El Sistema Kerbol (Tributo a KSP)

Un sistema estelar completo modelado según el universo de *Kerbal Space Program*:

* **Kerbin (DIM ID 328):** Mundo templado similar a la Tierra.
  * **Mun (DIM ID 329):** Luna rocosa estándar.
  * **Minmus (DIM ID 330):** Pequeña luna cian de bajísima gravedad y colinas de hielo.
* **Duna (DIM ID 331)** y su luna **Ike (DIM ID 332)**.
* **Eve (DIM ID 326):** Gigante violeta con atmósfera densa y su satélite **Gilly (DIM ID 327)**.
* **Moho (DIM ID 325):** Superficie de lava abrasadora.
* **Jool (DIM ID 334):** Gigante verde con sus 5 lunas: **Laythe (335, mundo oceánico respirable)**, **Vall (336)**, **Tylo (337)**, **Bop (338)** y **Pol (339)**.
* **Eeloo (DIM ID 340):** El planeta helado más distante de Kerbol.

---

## 🌌 4. Sistemas Interestelares y Mundos Especiales

* **Sistema de Ascensión:**
  * `Ascension I, II, III (DIM IDs 420-422)`.
  * **Purpureus Scale (DIM ID 100):** Planeta con textura y atmósfera personalizada `purpureusscale` para el endgame del modpack.
* **Mundos de Ciencia Ficción y Fantasía:**
  * **Azeroth (DIM ID 225):** Mundo de fantasía ancestral.
  * **Trantor (DIM ID 226):** Ecumenópolis inspirada en la saga Fundación de Isaac Asimov.
  * **Tatooine (DIM ID 227):** Mundo desértico con soles gemelos.
* **Otros sistemas lejanos:** *Wolf 12 (IDs 228-237), Epsilon Ire (IDs 238-254), Proxima Centauri (IDs 255-264), Magnis Vulpes, Ma-Roo y Alykitt*.
