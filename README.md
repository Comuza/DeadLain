<div align="center">

# DeadLain Browser

### *El Navegador Android Minimalista, optimizado y controlado por meramente gestos*

<img src="https://media3.giphy.com/media/JDeE5kYMFtAs0/giphy.gif" width="500" alt="Anime Neko Girl GIF"/>

</div>

---

## Filosofía y Arquitectura

*DeadLain Browser* no está aquí para consumir tus recursos, lo unico que se va a devorar es el pequeño mercadito de navegadores (O minimo tu corazón).

ദ്ദി(˵ •̀ ᴗ - ˵ ) ✧

Diseñado para quienes están hartos de navegadores inflados, procesos innecesarios y toneladas de funciones que jamás pidieron. DeadLain apuesta por una filosofía tan simple como la razón por la cual ella te abandono...

La filosofia va sobre el máximo rendimiento, mínima carga y una experiencia absurdamente ligera pero ligera.

Construido íntegramente con Kotlin + Android Native Views (XML), sin depender de frameworks pesados como Jetpack Compose. todo esta hecho para que sea rápido, fluido y natural.

*Just pure performance. ♡*

*୨୧ DeadLain isn't just another browser ୨୧ *

<table>
<tr>
<td valign="middle">

<pre>
                    ╔══════════════════════════════════════╗
                    ║          DEADLAIN BROWSER             ║
                    ║       SYSTEM ARCHITECTURE ୨୧          ║
                    ╚══════════════════════════════════════╝
                                      │
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  01. VELOCIDAD EXTREMA                          ⚡    │
        ├──────────────────────────────────────────────────────┤
        │  Cero telemetría y red limpia                        │
        │  └─ Eliminación de pings, analíticas y precargas     │
        │     DNS innecesarias.                                │
        └──────────────────────────────────────────────────────┘
                                      │
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  02. BLOQUEO INSTANTÁNEO                        ◈    │
        ├──────────────────────────────────────────────────────┤
        │  Cero latencia en anuncios                           │
        │  └─ Tabla hash abierta y nativa para filtrar dominios│
        │     sin crear objetos de texto innecesarios en RAM.  │
        └──────────────────────────────────────────────────────┘
                                      │
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  03. COMODIDAD GESTUAL                          ✧    │
        ├──────────────────────────────────────────────────────┤
        │  Control fluido sin esfuerzo                         │
        │  └─ Gestos de 2 y 4/5 dedos para cambiar pestañas    │
        │     y abrir el gestor instantáneamente.              │
        └──────────────────────────────────────────────────────┘
                                      │
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  04. GESTIÓN DE MEMORIA                        ♧    │
        ├──────────────────────────────────────────────────────┤
        │  Máximo 2-3 WebViews activas                         │
        │  └─ Hibernación estricta y liberación de caché       │
        │     ante presión de memoria del sistema.             │
        └──────────────────────────────────────────────────────┘
                                      │
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  05. INTERFAZ MÍNIMA                           ♡    │
        ├──────────────────────────────────────────────────────┤
        │  Píldora Zero-UI + Gestor Hexagonal                  │
        │  └─ Vistas nativas Kotlin/XML sin frameworks         │
        │     pesados ni consumo de batería oculto.            │
        └──────────────────────────────────────────────────────┘
                                      │
                                      ▼
                    ╔══════════════════════════════════════╗
                    ║    LESS BLOAT. MORE PERFORMANCE.     ║
                    ║             DEADLAIN ♡              ║
                    ╚══════════════════════════════════════╝
</pre>

</td>
<td width="35%" align="center" valign="middle">

<img src="https://media1.tenor.com/m/8U7vXUn3RcYAAAAd/nagisa-furukawa-clannad.gif" width="300" alt="Nagisa Furukawa ♡"/>

</td>
</tr>
</table>

---

## Matriz de Rendimiento: DeadLain vs. Competencia


| Métrica / Característica | DeadLain Browser | Brave Mobile | Opera GX Mobile | Google Chrome | Diferencia y Ganancia Real |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Consumo de RAM en Reposo** | **~180 MB** | ~240 – 320 MB | ~280 – 380 MB | ~220 – 300 MB | **-80 a -150 MB** *(~31% – 45% menos RAM)* |
| **Límite de Pestañas Activas** | **Máx. 2-3 Vivas** | Dinámico | Dinámico | Dinámico | **Control estricto** *(Evita saturación en 2do plano)* |
| **Telemetría y Rastreadores** | **0% (Purgado total)** | Mínimo | Alta | Alta | **-100% rastreo** *(Cero conexiones externas)* |
| **Bloqueo de Anuncios y Popunders**| **Filtro Kori Instantáneo** | Nativo y agresivo | Bloqueo Básico | Muy limitado | **Cero latencia** *(Sin sobrecarga de listas pesadas)* |
| **Fluidez de Interfaz** | **Zero-UI / 60 FPS** | Interfaz Chromium Personalizada | Interfaz Chromium Personalizada | Interfaz Chromium Completa | **Cero bloatware** *(UI nativa ligera sin capas extra)* |
| **Velocidad de Arranque en Frío**| **~250 – 350 ms** | ~550ms | ~700ms | ~700ms | **-250 a -400 ms** *(~45% – 57% más rápido)* |


---

## Innovaciones Principales

### 1. Píldora Dinámica Zero-UI
Toda la barra de navegación se concentra en una elegante cápsula flotante de cristal líquido. Al hacer scroll hacia abajo, el contenido web se expande automáticamente a pantalla completa sin saltos de diseño ni barras negras inferiores.

### 2. Gestión Hexagonal de Pestañas
Controla tus sesiones a través de una impresionante cuadrícula hexagonal con estilo *glassmorphism*, transiciones aceleradas por hardware, modo de pantalla dividida multitarea y suspensión automática de pestañas inactivas.

### 3. Privacidad Absoluta
Cada ping en segundo plano, cada resolvedor DNS predictivo, cada registro analítico y cada módulo de reporte de errores ha sido eliminado permanentemente del código fuente. Tu navegación permanece 100% privada y local.

### 4. Filtro Kori (Motor Anti-Publicidad *Zero-Allocation*)
Pensado especialmente para portales de streaming y anime, **Kori** (`TrackerBlocker`) elimina *popunders*, redirecciones y scripts maliciosos al instante sin romper los reproductores de video. A diferencia de los bloqueadores tradicionales, está construido en Kotlin sobre una **tabla hash abierta con sondeo lineal (*open-addressing*)** que opera en microsegundos sin activar el *Garbage Collector* (GC):

* **Cero asignaciones en RAM (*Zero-Allocation*):** Evita métodos costosos como `substring()`, `split()` o `replace()`, evaluando las URLs mediante punteros de índice (`start` y `end`) sin instanciar nuevos objetos `String`.
* **Hashing polinómico directo (`hashRange`):** Calcula el hash matemático (`31 * h + char`) leyendo el rango de caracteres del dominio para ubicar su dirección en memoria al instante.
* **Resolución inteligente de sufijos (`containsSuffix`):** Recorre los puntos del dominio (`https://ejemplo.com` ➔ `ejemplo.com`) para interceptar rastreadores y subdominios publicitarios al vuelo antes de que lleguen a renderizarse.

### 5. Control Estricto de Memoria (Máx. 2–3 WebViews Activas)
En lugar de permitir que las pestañas en segundo plano devoren gigabytes de RAM, DeadLain limita las instancias activas del motor web a un máximo de 2 o 3 sesiones simultáneas, congelando el resto para garantizar que la huella en memoria se mantenga siempre alrededor de los ~180 MB.



---

<div align="center">

<img src="https://media3.giphy.com/media/j0SAkJD6RchKE/giphy.gif" width="380" alt="Anime Neko Ocean GIF"/>

### *Optimizado con precisión milimétrica para ofrecer la máxima velocidad y fluidez absoluta.*

</div>

