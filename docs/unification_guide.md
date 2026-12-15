# ⚖️ Guía de Unificación y Seguimiento de Tareas

Uno de los mayores desafíos al combinar 140 mods de Minecraft 1.12.2 es la redundancia de metales, minerales, placas y engranajes. Este documento define el estándar de unificación adoptado en **Sci-Fi Meets Magic** y audita la lista de tareas pendientes del autor (`corregir mod pack.txt`).

---

## 🔩 1. Estándar de Unificación de Metales

Debido a que mods como *IndustrialCraft 2, TechReborn, BaseMetals, ModernMetals, Forestry, Railcraft, Mekanism* e *Immersive Engineering* añaden versiones idénticas de los mismos recursos, se aplican las siguientes reglas:

| Recurso / Metal | Mod Canónico Principal | Mods Duplicados (Ocultos / Desactivados en JEI) |
| :--- | :--- | :--- |
| **Mineral de Cobre (Copper Ore)** | Unificado en generación principal | Ocultados: *LibVulpes, Forestry, BaseMetals, Mekanism, TechReborn, Railcraft, IE*. |
| **Lingote de Bronce (Bronze Ingot)** | *IndustrialCraft 2* / *Forestry* | Ocultadas herramientas y armaduras de bronce de *IC2* y *TechReborn*. |
| **Bloque de Bronce (Bronze Block)** | Unificado | Eliminados bloques de *Forestry, TechReborn, Railcraft, Mekanism, BaseMetals*. |
| **Acero (Steel)** | *Immersive Engineering* / *TechReborn* | Eliminados lingotes, polvo y bloques de *BigReactors / Extreme Reactors*. |
| **Latón (Brass)** | *BaseMetals* vs *Thaumcraft (Alchemical Brass)* | En proceso de separación estricta para evitar solapamiento con alquimia. |
| **Placas Metálicas (Plates)** | *Immersive Engineering* / *IC2* (por máquina) | Eliminadas todas las recetas manuales con martillo en mesa de crafteo. |
| **Engranajes (Gears)** | *Forestry* (mediante fundición en Tinkers) | Eliminados engranajes en mesa 3x3 de *Copper, Tin, Bronze*. |

---

## 📋 2. Auditoría y Estado de `corregir mod pack.txt`

A continuación se detalla el estado actual de cada ítem de la lista de correcciones del modpack, junto con la solución técnica recomendada:

### 1. Problemas de crafteos con Tiny Coal
- **Diagnóstico:** Conflicto entre el *Tiny Coal* de Tiny Progressions y las recetas que esperan carbón normal en OreDict (`ore:coal`).
- **Solución:** Normalizar el OreDict en ZenScript o añadir un crafteo 8x Tiny Coal -> 1 Carbón convencional sin pérdida.

### 2. Hacer que no se puedan romper Planks con la mano
- **Diagnóstico:** Para forzar una era de herramientas primitivas de piedra/sílex o hachas antes de obtener madera refinada.
- **Solución:** Configurar mediante CraftTweaker o eventos de rotura de bloque (o mod de herramientas de inicio como *FlintMod*).

### 3. Quitar la fundición de metales de herramientas en horno
- **Diagnóstico:** Armaduras y herramientas de hierro/oro se pueden fundir en horno para obtener pepitas infinitas de mob drops.
- **Solución:** Implementado en `scripts/vanilla.zs` para espadas y armaduras de hierro/oro de Minecraft vanilla. Falta extenderlo a herramientas de mods.

### 4. Quitar fundición de metales en horno normal
- **Estado:** **Completado al 90%** en `scripts/vanilla.zs`. Ya se bloqueó hierro, oro, estaño, cobre, plata, plomo, aluminio, níquel y uranio.

### 5. ¿Los poor metals de Railcraft se pueden fundir?
- **Estado:** Parcial. En `scripts/vanilla.zs` se agregaron líneas para remover `railcraft:ore_metal_poor:0` y `:6`, pero falta verificar las otras variantes de metales pobres (cobre, oro, plomo).

### 6. Aumentar los requerimientos para la célula de energía de Integrated Dynamics
- **Diagnóstico:** Las baterías de energía de ID tienen una receta muy barata para la enorme densidad de almacenamiento que proporcionan.
- **Solución:** Modificar la receta en `scripts/integrated dynamics.zs` para exigir carcasas avanzadas (ej: Deep Resonance o placas de acero).

### 7. Planeta Calisto se pega permanentemente
- **Diagnóstico:** En `config/advRocketry/planetDefs.xml` (Línea 140), Calisto tiene asignado el bioma `twilightforest:twilight_clearing;30`. Los biomas de dimensiones foráneas con estructuras y generadores propios causan loops infinitos y crashean el chunk generator en Advanced Rocketry.
- **Solución:** Reemplazar los biomas de Calisto por biomas nativos espaciales de AR (ej: `advancedrocketry:space`, `advancedrocketry:hotdryrock`, `advancedrocketry:crystalchasms` o biomas estables de BOP).

### 8. Muy pocos dragones en Ganymede
- **Diagnóstico:** Ganymede está pensado como el nido de dragones de Ice and Fire.
- **Solución:** Ajustar la tasa de generación de dragones en `config/ice_and_fire.cfg` o agregar entradas en `planetDefs.xml` bajo `<spawner>` para entidades de dragón en DIMID 518.

### 9. Separación de Brass vs Alchemical Brass (Thaumcraft)
- **Diagnóstico:** Thaumcraft usa "Alchemical Brass", mientras que BaseMetals añade "Brass". Al registrarse ambos en `ore:ingotBrass`, se pueden omitir las mecánicas de infusión mágica usando hornos tecnológicos.
- **Solución:** Retirar el latón común del OreDict de Thaumcraft y exigir específicamente `thaumcraft:ingot:2` en las recetas arcanas.

### 10. Esconder Iron Plate de Thaumcraft en JEI
- **Diagnóstico:** Thaumcraft registra `thaumcraft:plate:1` (iron plate), causando confusión con la placa de hierro unificada de Immersive Engineering/IC2.
- **Solución:** En `scripts/thaumcraft.zs`: `mods.jei.JEI.removeAndHide(<thaumcraft:plate:1>);`.

### 11. Modificar recetas de Thaumcraft para que solo sirvan con Alchemical Brass
- **Solución:** Reemplazar `<ore:ingotBrass>` por `<thaumcraft:ingot:2>` en los scripts correspondientes.

### 12. Unificar las placas (Plates)
- **Estado:** En proceso. Se bloquearon las recetas de martilleo manual en `Immersive.zs` y `vanilla.zs`, obligando a usar la prensa de placas (`plate press`) de Advanced Rocketry o el compresor de IC2/TechReborn.

### 13. Añadir Plutonio a un planeta
- **Diagnóstico:** El combustible nuclear avanzado para reactores y motores espaciales de alta eficiencia debe obtenerse mediante exploración extraterrestre.
- **Solución:** Agregar en `planetDefs.xml` bajo una luna lejana (ej: Tritón, Plutón o Purpureus Scale) un bloque `<ore block="techreborn:ore:7" minHeight="1" maxHeight="30" clumpSize="6" chancePerChunk="8"/>` (mineral de uranio/plutonio).

### 14. Arreglar los Arcane Mechanisms para la Arcane Workbench
- **Diagnóstico:** En `scripts/thaumcraft.zs` la receta de `thaumcraft:mechanism_simple` está en mesa normal, con una línea comentada para la Arcane Workbench que requiere aspectos (`aer`, `ignis`, `terra`).
- **Solución:** Activar la receta formal en la Arcane Workbench usando ModTweaker: `mods.thaumcraft.ArcaneWorkbench.registerShapedRecipe(...)`.
