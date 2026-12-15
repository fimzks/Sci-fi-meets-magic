# 🔮 Análisis de Posibles Adiciones y Backlog de Ideas (`marcador_14_12_26.html`)

Este documento analiza los **más de 130 enlaces y recursos** extraídos de tu archivo de marcadores (`marcador_14_12_26.html`), clasificándolos según su viabilidad técnica, su compatibilidad con **Minecraft 1.12.2 Forge** y su coherencia con la filosofía de **Sci-Fi Meets Magic**.

---

## 🏆 Nivel 1: Imprescindibles / Oro Puro (Alta Prioridad)

Mods que encajan de manera natural con el proyecto, resuelven problemas de calidad de vida (QoL), optimización o expanden los pilares centrales sin causar solapamientos negativos.

### 1. Calidad de Vida e Integración (QoL)
* **Akashic Tome & Morph-o-Tool:**
  - *¿Por qué?:* Con 140 mods, el inventario se satura de manuales (Thaumonomicon, IE Manual, etc.) y de llaves inglesas (Wrench de IC2, Hammer de IE, Wrench de EnderIO). Akashic Tome une todos los libros en 1 solo ítem, y Morph-o-Tool combina todas las herramientas de rotación/configuración en 1 sola. **Obligatorios para un modpack de este calibre.**
* **Building Gadgets & Engineer's Decor:**
  - Varitas de construcción tecnológica y bloques industriales (pasarelas metálicas, escaleras de seguridad, carteles de peligro). Ideales para construir bases espaciales y fábricas de Immersive Engineering.
* **Just Enough Calculation & Tinker's JEI:**
  - Calculadora de crafteos compleja integrada en JEI y visualizador de estadísticas para herramientas de Tinkers' Construct.
* **No Recipe Book:**
  - Oculta el libro verde de recetas vanilla que genera lag en el inventario cuando hay miles de recetas de CraftTweaker activas.

### 2. Expansión Mágica de Vanguardia
* **Thaumic Augmentation:**
  - La mejor expansión existente para Thaumcraft 6. Añade la dimensión del **Vacío (The Void)**, gauntlets arcanos personalizables, colisionadores de essentia y estabilización de grietas espaciales (Rifts). Es el puente perfecto entre magia oscura y física dimensional.
* **Thaumcraft Research Patcher / Thaumic Speedup:**
  - Soluciona bugs del sistema de investigación y optimiza el consumo de memoria del Thaumonomicon.

### 3. Computación y Automatización (OpenComputers)
* **OpenSecurity & OpenGlasses2:**
  - Puertas de escaneo biométrico, tarjetas de acceso y gafas de realidad aumentada holográfica programadas en Lua para controlar bases y hangares espaciales.
* **ActuallyComputers & OC Ender IO Driver:**
  - Permite a los ordenadores de OpenComputers monitorear y controlar en tiempo real máquinas de Actually Additions y redes de Ender IO.

### 4. Estabilidad, Rendimiento y Control del Mundo
* **In Control!:**
  - **Crítico para el modpack:** Permite definir reglas matemáticas sobre dónde y cuándo spawnean las criaturas. Con esto puedes forzar que los dragones de *Ice and Fire* solo aparezcan en *Ganymede* (DIMID 518) o que ciertos mobs mutantes solo aparezcan en planetas alienígenas.
* **Chunk-Pregenerator:**
  - Evita el freezing al volar en cohetes espaciales o explorar nuevos planetas pregenerando los chunks en segundo plano.
* **Phosphor (Forge 1.12.2):**
  - Reemplaza el motor de cálculo de luz de Minecraft, reduciendo radicalmente los tirones de FPS al cargar chunks.
* **YARCF (Yet Another Recipe Conflict Fixer):**
  - Permite elegir mediante una flecha en la mesa de crafteo qué resultado obtener si dos mods tienen crafteos idénticos.
* **Lost Souls:**
  - Hace que los rascacielos de *The Lost Cities* (mapeado en tu modpack como el *Lost Planet*, DIMID 111) se conviertan en "edificios embrujados" con jefes y oleadas de mobs para lootear tecnología avanzada.

---

## ⚖️ Nivel 2: En "Veríamos" / Evaluación Condicional

Mods con un potencial gigantesco, pero que requieren decisiones de diseño o un trabajo intensivo de balance y CraftTweaker.

### 1. Gran Dilema Espacial: Galacticraft vs. Advanced Rocketry
* En tus marcadores hay múltiples addons de Galacticraft (*Amun-Ra, More Planets, ExtraPlanets, Galactic Research, Zollern Galaxy*).
* **Diagnóstico:** Tu modpack ya tiene configurado un sistema solar completo en **Advanced Rocketry** (`planetDefs.xml`).
  - *Opción A (Recomendada):* Quedarse con Advanced Rocketry por su nivel de personalización de cohetes multbloque y mapeo dimensional nativo (Aether, Twilight, Betweenlands).
  - *Opción B:* Si decides añadir Galacticraft, debe integrarse mediante `Galacticraft Tweaker` para que sus cohetes no devalúen los de Advanced Rocketry (o usar Galacticraft solo para planetas tier 1 y AR para el espacio interestelar profundo).

### 2. Magia Avanzada Adicional
* **Astral Sorcery & Botania:**
  - Ambos son obras maestras para 1.12.2.
  - *Consideración:* Requieren mucho tiempo de juego. Si se añaden, deben integrarse fuertemente con la tecnología (por ejemplo, con `PackagedAstral` para automatizar infusión estelar en redes de AE2 o `Botanic Additions`).

### 3. Físicas y Vehículos Pesados
* **Valkyrien Skies (1.12.2) & Immersive Vehicles (MTS):**
  - Te permiten construir naves espaciales bloque por bloque que vuelan con físicas reales o vehículos terrestres para explorar superficies planetarias.
  - *Riesgo:* Son mods extremadamente pesados en física; en servidores o PCs medianas pueden causar desync si no se configuran bien.
* **Techguns / Open Modular Turrets:**
  - Armas de fuego de ciencia ficción, servoarmaduras y torretas láser para defender colonias espaciales frente a hordas alienígenas. Encaja 100% con la estética, pero hay que calibrar el daño frente a los dragones de *Ice and Fire*.

### 4. Energía Nuclear Realista
* **NuclearCraft: Overhauled & QMD:**
  - Mucho más complejo y realista que Extreme Reactors e IC2 (reactores de sales fundidas, aceleradores de partículas). Si te gusta la ingeniería dura, es una opción premium.

### 5. Temáticas de Mazmorras Alienígenas (SCP / AvP)
* **SCP: Lockdown / Aliens vs Predator / Arachnids:**
  - Podrías colocar instalaciones secretas de contención SCP o nidos de xenomorfos en planetas específicos (como *Malice* o *Fallout* en el sistema Voidglow).

---

## 🧊 Nivel 3: Poco Probables / Descartables

Mods que por incompatibilidad de versión, saturación redundante o choque frontal con el diseño del modpack se recomienda **no incluir**.

1. **Incompatibilidad de Versión (Depurados y eliminados de `marcador_14_12_26.html`):**
   - *Deeper and Darker* (Creado para 1.19+ enfocado en el Warden).
   - *AE2 Things [Forge]* (Originalmente para 1.18+ / 1.19+).
   - *SwordCraftOnline 1.19.2* (Mod para 1.19.2).
   - *OptiForge* (Exclusivo de 1.15.2 - 1.16.5; en 1.12.2 no es necesario).
   - *Doggy Talents Next* (Reescritura para 1.18+ / 1.20+; se mantiene la versión clásica de 1.12.2).
   - *From Another World* (Exclusivo de 1.19.4 / 1.20.1).
   - *Beasts and Bots* (Exclusivo de 1.16.5).
   - *Berserk Mod* (Exclusivo de 1.16.5 / 1.18.2).
   - *Haywire Robots, Bandits and Guns* (Exclusivo de 1.16.5 / 1.18.2).
   - *Fyction Evolution / Fyction Additions* (Exclusivo de 1.17+ / 1.18+).
   - *Robot Wasteland* (Exclusivo de 1.16.5).
   - *MATLAB Cody* (Enlace erróneo a sitio web de problemas matemáticos).

2. **Mecánicas Ultra-Hardcore Frustrantes ("SOY UN HDP"):**
   - *Pollution of the Realms & Pollutant Pump:* Añade contaminación por smog, azufre y carbono que asfixia al jugador cerca de las máquinas. Aunque suena realista para sci-fi, suele frustrar a los jugadores que montan fábricas grandes de IC2/IE.
   - *Realistic Torches:* Las antorchas se apagan con el tiempo; en un modpack donde se pasa tanto tiempo construyendo maquinaria, suele ser más tedioso que divertido.

3. **Solapamiento y Redundancia Excesiva:**
   - *Thermal Expansion:* Ya tienes *Mekanism, IC2, TechReborn, Ender IO* e *Immersive Engineering*. Añadir Thermal solo multiplicaría los minerales duplicados sin aportar mecánicas nuevas que no tengas ya cubiertas.
   - *Ex Nihilo:* Pensado para mapas Skyblock vacíos; en este modpack tienes exploración minera en múltiples planetas y dimensiones.

4. **Sobrecarga de Dimensiones Prehistóricas:**
   - *Prehistoric Nature (7 dimensiones: Cámbrico, Devónico, Pérmico, Triásico...):* Añadir 7 dimensiones geológicas independientes junto a las más de 30 que ya tienes configuradas en Advanced Rocketry provocaría sobrecarga de IDs de dimensiones y riesgo alto de conflictos de biomas.

---

## 📌 Recomendación de Siguientes Pasos

Si quieres que empecemos a sumar mods de este backlog, el camino más limpio y con mayor impacto positivo inmediato es:

1. **Fase QoL & Construcción:** Añadir `Akashic Tome`, `Morph-o-Tool`, `Building Gadgets`, `Engineer's Decor`, `Tinker's JEI` y `No Recipe Book`.
2. **Fase Estabilidad:** Instalar `Phosphor`, `In Control!` (para regular los dragones de Ganímedes) y `YARCF`.
3. **Fase Expansión de Lore:** Integrar `Thaumic Augmentation` y conectar sus recetas arcanas avanzadas con la aleación de acero estelar y componentes espaciales.
