# 📜 Recetas Personalizadas e Integraciones de ZenScript

En **Sci-Fi Meets Magic**, el progreso está fuertemente articulado mediante **CraftTweaker 2** y **ModTweaker**. Este documento detalla cada uno de los 21 scripts en `scripts/*.zs`, explicando qué alteran, qué eliminan y cómo conectan los mods entre sí.

---

## 🗂️ Cadena Jerárquica de Bastidores de Máquinas (Machine Frames)

Uno de los diseños centrales del modpack es la **cadena de progresión de bloques base para máquinas**:

```
[IC2 Machine Casing]
       │
       ▼
[Forestry Sturdy Machine]
       │
       ▼
[Deep Resonance Machine Frame]
       │
       ▼
[RFTools Machine Frame]
```

- **OpenComputers Case Tier 1:** Requiere `Forestry Sturdy Machine`.
- **OpenComputers Case Tier 2:** Requiere `Deep Resonance Machine Frame`.
- **OpenComputers Case Tier 3:** Requiere `RFTools Machine Frame`.
- **Extreme Reactors Core:** Requiere filtros de `Deep Resonance` y varillas nucleares de `IC2`.

---

## 📄 Detalle por Archivo ZenScript

---

### 1. `scripts/vanilla.zs` (Leyes Fundamentales y Eliminaciones)
Este script reescribe el comportamiento de la metalurgia básica y el horno convencional:

* **Eliminación de fundición directa de minerales en horno:**
  - Se prohíbe fundir directamente en el horno de piedra: Hierro, Oro, Estaño, Cobre, Plata, Aluminio, Plomo, Níquel, Uranio y minerales pobres de Railcraft.
  - *Propósito:* Obliga al jugador a recurrir a hornos de coque, altos hornos de Immersive Engineering, procesadores de IC2 o el Smeltery de Tinkers' Construct.
* **Eliminación de fundición de carbón vegetal:**
  - Prohibido transformar troncos en carbón vegetal en el horno común (`furnace.remove(<*>, <ore:logWood>)`). Requiere hornos de coque.
* **Eliminación del reciclado de armaduras:**
  - Espadas y armaduras de oro y hierro ya no pueden fundirse en pepitas dentro del horno convencional.
* **Eliminación de engranajes y placas en mesa de trabajo:**
  - Eliminados los crafteos 3x3 de engranajes de cobre, estaño y bronce en mesa de trabajo.
  - Eliminada la creación de placas de hierro manuales golpeando lingotes con el martillo de Immersive Engineering (`recipes.removeShapeless(<ore:plateIron>, [<immersiveengineering:tool>,<minecraft:iron_ingot>])`). Se fuerza el uso de maquinaria pesada (prensa de placas).

---

### 2. `scripts/metals.zs` (Unificación y Aleaciones Especiales)
* **Aleación de Mithril:**
  - Se elimina el crafteo original de `basemetals:mithril_blend`.
  - Nueva receta sin forma: **Azogue (Quicksilver de Thaumcraft)** + **Polvo de Hierro Frío (Cold Iron Powder de BaseMetals)** + **Polvo de Plata (`ore:dustSilver`)**.
* **Eliminación de minerales duplicados en JEI:**
  - Oculta y retira del juego los bloques de mineral de cobre duplicados de *LibVulpes, Forestry, BaseMetals, Mekanism, TechReborn, Railcraft* e *Immersive Engineering*, consolidando una sola fuente mineral.
* **Eliminación de bloques de almacenamiento duplicados:**
  - Retirados bloques de bronce duplicados (Forestry, TechReborn, Railcraft, Mekanism y BaseMetals).

---

### 3. `scripts/advanced rocketry.zs` (La Era Espacial)
Conecta la cohetería avanzada con la computación de OpenComputers y la microelectrónica de Forestry:

* **Estructura de Máquinas de Advanced Rocketry (`advancedrocketry:misc`):**
  - Ya no se fabrica con metales comunes. Ahora requiere:
    - 1 Monitor Tier 1 de OpenComputers (`opencomputers:screen1`).
    - 1 CPU y Componentes de OpenComputers (`opencomputers:component`, `component:7`).
    - 1 Caja de PC Tier 1 (`opencomputers:case1`).
    - Tarjetas de almacenamiento (`opencomputers:storage:1`, `storage:2`).
* **Microcircuitos de Cohetes (IC Tier 1, 2 y 3):**
  - `advancedrocketry:ic:3`: Redstone + Diamante + Polvo de Cobre + **Forestry Chipset de Cobre (`forestry:chipsets:1`)** + Placa de Hierro.
  - `advancedrocketry:ic:4`: Redstone + Diamante + Polvo de Oro + **Forestry Chipset de Oro (`forestry:chipsets:3`)** + Placa de Hierro.
  - `advancedrocketry:ic:5`: Redstone + Diamante + Lapislázuli + **Forestry Chipset Básico (`forestry:chipsets`)** + Placa de Hierro.
* **Cargador de Oxígeno (`advancedrocketry:oxygencharger`):**
  - Requiere ventiladores de LibVulpes (`libvulpes:productfan:6`), tanques de combustible de AR, bloque de maquinaria de LibVulpes, placas de acero y placa de presión pesada.
* **Eliminación de varillas y engranajes:**
  - Se eliminan las recetas de varillas y engranajes de LibVulpes y Advanced Rocketry para canalizarlos a través de la forja estándar.

---

### 4. `scripts/thaumcraft.zs` (Misticismo e Ingeniería)
* **Mecanismo Simple (`thaumcraft:mechanism_simple`):**
  - Rework: Placas de Latón (Brass) + Placas de Hierro + **Componente Mecánico de Immersive Engineering (`immersiveengineering:material:8`)**.
* **Mecanismo Complejo (`thaumcraft:mechanism_complex`):**
  - Rework: 2 Mecanismos Simples + Placas de Thaumium + **Componente Mecánico Avanzado de Immersive Engineering (`immersiveengineering:material:9`)**.
* **Lingote de Thaumium en el Crisol:**
  - Se modifica la receta de alquimia en el crisol de Thaumcraft:
  - Base: **Lingote de Acero (`<ore:ingotSteel>`)** + **5 Praecantatio** + **5 Terra**. (Ya no usa hierro común).
* **Eliminación de Polvo de Blaze:** Se retira la obtención de blaze powder mediante la perla de ceniza (`cinderpearl`).

---

### 5. `scripts/IC2.zs` (IndustrialCraft 2)
* **Martillo de Forja (`ic2:forge_hammer`):**
  - Rework para exigir lingotes de acero y madera tratada de Immersive Engineering.
* **Cizallas / Cutter (`ic2:cutter`):**
  - Requiere placas de hierro forjadas y lingotes de acero.
* **Carcasa de Máquina Básica (`ic2:resource:12`):**
  - Requiere 8 placas de hierro rodeando un **Componente Mecánico de Immersive Engineering**.
* **Integración de Escoria (Slag):**
  - La escoria de IC2 (`ic2:misc_resource:5`) se añade al OreDict `<ore:itemSlag>`, haciéndola compatible con otros hornos industriales.
* **Limpieza de duplicados:** Se ocultan y eliminan de JEI las herramientas y armaduras de bronce de IC2, así como el carbón de coque propio de IC2.

---

### 6. `scripts/Immersive.zs` (Immersive Engineering)
* **Componentes Mecánicos:**
  - Básico (`material:8`): 4 placas de hierro + 1 engranaje de cobre.
  - Avanzado (`material:9`): 4 placas de acero + 1 engranaje de cobre.
  - Ambas recetas se aplican tanto en mesa como en el Blueprint de la mesa de ingenieros.
* **Ladrillos de Alto Horno Reforzado (`immersiveengineering:stone_decoration:2`):**
  - Requiere: Ladrillos de alto horno convencionales + **Escoria de IC2** + Placas de Acero.
* **Retiro de Placas de Martillo:**
  - Se desactivan las recetas manuales de martilleo para 11 metales de IE (cobre, aluminio, plomo, plata, níquel, uranio, constante, electrum, acero, hierro, etc.).

---

### 7. `scripts/computers.zs` (OpenComputers)
* **Microchip Tier 3 (`opencomputers:material:11`):**
  - Requiere pepitas de oro, chips tier 2, un reloj y un **Ensamblado Atómico de Calculator (`calculator:atomicassembly`)**.
* **Carcasas de Computadora (Cases 1, 2 y 3):**
  - Case Tier 1: Barras de hierro + Lingotes de hierro + Componentes OC + **Forestry Sturdy Machine**.
  - Case Tier 2: Barras de hierro + Lingotes de hierro + Componentes OC + **Deep Resonance Machine Frame**.
  - Case Tier 3: Barras de hierro + Lingotes de hierro + Componentes OC + **RFTools Machine Frame**.

---

### 8. `scripts/forestry.zs` (Forestry)
* **Máquina Robusta (`forestry:sturdy_machine`):**
  - Requiere: 6 placas de bronce + 2 engranajes de bronce + **Carcasa de Máquina Básica de IC2 (`ic2:resource:12`)**.
* **Placas de Circuitos en el Carpenter:**
  - La fabricación de chipsets en el Carpenter con agua ahora exige:
    - Lingotes de redstone de Calculator.
    - Placas de circuitos analizadas de Calculator (Circuit Boards 1 al 13).
    - Procesadores de Applied Energistics 2 (`appliedenergistics2:material:10`).
    - Oro, Bronce y Diamantes según el nivel del chipset.
* **Reciclaje de herramientas de bronce rotas:**
  - Permite recuperar lingotes de bronce de IC2 derritiendo picos y palas rotas de Forestry en el Carpenter.

---

### 9. `scripts/Tinkers.zs` (Tinkers' Construct)
* **Tool Forge (Forja de Herramientas):**
  - Requiere 3 bloques de ladrillos de seared + **4 Placas Densas de Acero (`<ore:plateDenseSteel>`)** + Mesa de herramientas.
  - Incluye tooltip de advertencia: *"Only dense plate recipe is correct"*.
* **Restricción de Aleaciones en el Smeltery:**
  - Se eliminan las fundiciones de aleaciones de Ender IO en la fundición (Vibrant Alloy, Energetic Alloy, Conductive Iron, Pulsating Iron, Dark Steel). Deben forjarse exclusivamente en el *Alloy Smelter* de Ender IO.
  - Se elimina la fusión de carbón líquido.
* **Moldeo de Engranajes por Fundición:**
  - Se configuran recetas de fundición en mesa con molde de engranaje (`cast_custom:4`) consumiendo 720mb de líquido para fundir engranajes canónicos de Forestry (cobre, estaño, bronce).

---

### 10. `scripts/extremereactors.zs` (Extreme Reactors)
* **Reactor Casing Core:**
  - Requiere: 4 Filtros gastados de Deep Resonance (`deepresonance:spent_filter`) + 2 Lingotes de grafito + 2 Lingotes de oro + **Varilla de Combustible Nuclear de IC2 (`ic2:nuclear:7`)**.
* **Limpieza de Acero:** Eliminados lingotes, polvo y bloques de acero de BigReactors en favor del acero unificado.

---

### 11. `scripts/deep.zs` (Deep Resonance)
* **Machine Frame:**
  - Requiere: 4 Lingotes de acero + 4 Placas resonantes de Deep Resonance + **1 Forestry Sturdy Machine**.

---

### 12. `scripts/rft.zs` (RFTools)
* **Machine Frame:**
  - Requiere: 4 Lingotes de acero + 4 Gemas de Lapislázuli + **1 Deep Resonance Machine Frame**.

---

### 13. `scripts/enderio.zs` (Ender IO)
* **Chasis de Máquina Simple (`enderio:item_material`):**
  - Requiere: 4 Barras de hierro + **4 Lingotes de Manganeso (`<ore:ingotManganese>`)** + 1 Chasis base (`item_material:20`).

---

### 14. `scripts/calculator.zs` (Calculator)
* **Pantalla de Calculadora:** Requiere pantalla de RFTools (`rftools:screen`) + material de Immersive Engineering + adoquín.
* **Ensamblador de Calculadora:** Requiere Componente Mecánico Avanzado de Immersive Engineering (`immersiveengineering:material:9`) + botones de piedra + adoquín.

---

### 15. `scripts/railcraft.zs` (Railcraft)
* **Actuador de Equipo Tier 1 (`railcraft:equipment`):** Requiere motor eléctrico de IC2 (`ic2:te:89`) + 4 pistones + 4 engranajes de bronce.
* **Actuador de Equipo Tier 2 (`railcraft:equipment:1`):** Requiere Actuador Tier 1 + 2 engranajes de acero + 2 pistones + carga eléctrica de Railcraft.

---

### 16. `scripts/actually additions.zs` (Actually Additions)
* **Carcasa de Hierro / Bobina Avanzada (`block_misc:9`):**
  - Modificada para requerir **Lingotes de Platino (`<ore:ingotPlatinum>`)** + Varillas de madera + Núcleo de bobina.

---

### 17. `scripts/aroma.zs` (Aroma1997 Mining World)
* **Herramienta de Portal Minero (`aroma1997sdimension:miningmultitool`):**
  - Rework: Requiere un **Taladro Eléctrico de IC2 (`ic2:drill`)** + Mechero + Ladrillos de piedra + Palo.

---

### 18. `scripts/extrautilities.zs` (Extra Utilities 2)
* **Angel Ring:**
  - Se eliminan todas las recetas de mesa de las 6 variantes del Angel Ring. El vuelo creativo no puede ser obtenido por crafteo estándar; se reserva para recompensas finales de misiones / exploración endgame.

---

### 19. `scripts/techreborn.zs` (TechReborn)
* Se bloquea la fundición de lingotes de hierro en horno.
* Se eliminan y ocultan en JEI todas las herramientas y armaduras de bronce redundantes de TechReborn.

---

### 20. `scripts/integrated dynamics.zs` (Integrated Dynamics)
* Se retira la obtención trivial de cuero secando carne podrida en la cuenca de secado (`DryingBasin`).
