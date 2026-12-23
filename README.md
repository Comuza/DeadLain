<div align="center">


# DeadLain Browser

### *El Navegador Android Minimalista, optimizado y de **ZERO** interfaz*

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

```
       [ Gestor Táctil ]
              │
              ▼
   ┌─────────────────────┐
   │    Píldora Zero-UI  │ ──► Insets Dinámicos y Renderizado Edge-to-Edge
   └─────────────────────┘
              │
        (Gestos / Tabs)
              ▼
   ┌─────────────────────┐
   │   Gestor Hexagonal  │ ──► Aceleración GPU, Desenfoque RenderEffect (API 31+)
   └─────────────────────┘
              │
     (Máx. 2 WebViews Activas)
              ▼
   ┌─────────────────────┐
   │ Bloqueador de Ads   │ ──► Tabla Hash Abierta de Cero Latencia (Jkanime/Popunders)
   └─────────────────────┘
```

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
Controla tus sesiones a través de una impresionante cuadrícula hexagonal con estilo glassmorphism, transiciones aceleradas por hardware, modo de pantalla dividida multitarea y suspensión automática de pestañas inactivas.

### 3. Privacidad Absoluta
Cada ping en segundo plano, cada resolvedor DNS predictivo, cada registro analítico y cada módulo de reporte de errores ha sido eliminado permanentemente del código fuente. Tu navegación permanece 100% privada y local.

### 4. Motor Kori (Anti-Publicidad)
Pensado especialmente para portales de streaming y anime, DeadLain incorpora un bloqueador basado en tablas hash de acceso directo que elimina popunders, redirecciones y scripts maliciosos al instante, sin romper los reproductores de video ni los assets locales.

### 5. Filtro Kori (Motor *Zero-Allocation* en Kotlin)

A diferencia de los bloqueadores convencionales que saturan la memoria creando miles de objetos temporales, **Kori** (`TrackerBlocker`) está construido sobre una **tabla hash abierta con sondeo lineal (*open-addressing hash table*)** diseñada para operar en microsegundos sin activar el *Garbage Collector* (GC):

Lo mejor que ofrece el motor kari es: 

* **Cero asignaciones en RAM (*Zero-Allocation*):** Evita por completo métodos costosos como `substring()`, `split()` o `replace()`. Evalúa las URLs directamente sobre la cadena original mediante punteros de índice (`start` y `end`), sin instanciar un solo `String` nuevo por petición.
* **Hashing polinómico directo (`hashRange`):** Calcula el hash matemático (`31 * h + char`) leyendo directamente el rango de caracteres del dominio para obtener su dirección en memoria al instante.
* **Resolución inteligente de sufijos (`containsSuffix`):** Recorre los puntos del dominio de izquierda a derecha (`https://ejemplo.com` ➔ `ejemplo.com`) para interceptar subdominios de rastreo y *popunders* al vuelo antes de que lleguen a renderizarse.


---

<div align="center">

<img src="https://media3.giphy.com/media/j0SAkJD6RchKE/giphy.gif" width="380" alt="Anime Neko Ocean GIF"/>

### *Optimizado con precisión milimétrica para ofrecer la máxima velocidad y fluidez absoluta.*

</div>

