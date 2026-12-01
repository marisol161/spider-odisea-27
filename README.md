# 🕷️ Spider-Odisea 27: Miguel Flores 🚒❤️

Experiencia web interactiva estilo arcade espacial diseñada especialmente para celebrar los **27 años de Miguel Flores**, con temática de **Spider-Man**, estética espacial azul y rojo neón, música exclusiva (*Sign of the Times* de Harry Styles), radar/mini-mapa en tiempo real, 6 planetas con recuerdos fotográficos y una carta + pastel interactivo al final.

---

## 📁 Estructura del Proyecto

Asegúrate de mantener los archivos en la **misma carpeta** (o subir ambos juntos al hosting) para que la canción suene automáticamente:

```text
Spider-Odisea-27/
├── index.html               # Juego completo (HTML5 Canvas + CSS + JS + fotos incrustadas)
├── sign-of-the-times.mp3    # Canción exclusiva fija (Harry Styles - Sign of the Times)
└── README.md                # Esta guía de uso y despliegue
```

> **Nota:** Las 6 fotografías de los recuerdos ya están incrustadas directamente dentro de `index.html`, por lo que **no** necesitas subir imágenes por separado.

---

## 🎮 Características Principales

1. **Canción Exclusiva Bloqueada (`sign-of-the-times.mp3`)**
   - Al presionar **«🚀 DESPEGAR A LA MISIÓN»**, comienza a reproducirse automáticamente *Sign of the Times* de Harry Styles en bucle.
   - Se eliminó cualquier selector para cambiar o subir otra canción; el botón superior solo permite pausar o reanudar esta pista.
   - Incluye barra superior con frases sincronizadas conforme avanza la canción.

2. **Mini-Mapa / Radar Espacial en Tiempo Real**
   - Ubicado en la esquina superior derecha para ubicarse fácilmente en el universo:
     - 🔵 **Punto azul con borde blanco:** Tu nave arácnida.
     - 🟡 **Puntos dorados:** Planetas de recuerdos pendientes por descubrir.
     - 🟢 **Puntos verdes:** Recuerdos ya desbloqueados.
     - 🔴 **Punto rojo superior (al juntar los 6):** Portal del Pastel Final.
     - **Línea punteada + brújula inferior:** Guía directa hacia el siguiente planeta.

   - **Mapa grande del universo:** botón **🗺️ Mapa**, tecla `M` o tocando el radar. Muestra los 6 planetas (con su nombre al desbloquearlos), tu nave, las piñatas, el pastel final y la línea hacia el siguiente objetivo. El juego se pausa mientras está abierto (`Esc` o **VOLVER A VOLAR** para cerrar).

3. **Controles Móviles y de Escritorio**
   - **Celular / Tablet:** Joystick táctil izquierdo + botones **🕸️ TELARAÑA** (rompe piñatas espaciales) y **🔥 TURBO**.
   - **Computadora:** Flechas o `W A S D` para volar, `Espacio` para lanzar telaraña y `Shift` para turbo.

4. **6 Planetas de Recuerdos + Álbum + Gran Final**
   - Al acercarte a cada planeta se abre una cápsula con su fotografía y dedicatoria.
   - El botón **📸 Álbum** permite volver a leer cualquier recuerdo desbloqueado en cualquier momento.
   - Al completar los 6 planetas se activa el **🎂 Pastel Final**, donde puedes tocar las 5 velas para apagarlas y leer la carta de cumpleaños completa.

---

## 🚀 Cómo Subirlo Gratis a Internet (Para enviarlo por WhatsApp)

Para que funcione perfecto en cualquier celular sin restricciones de navegador, súbelo a un hosting gratuito de archivos estáticos:

### Opción 1: Netlify Drop (La más rápida — 30 segundos)
1. Descomprime el archivo `.zip` en una carpeta en tu computadora.
2. Entra a [https://app.netlify.com/drop](https://app.netlify.com/drop).
3. Arrastra la carpeta completa (que contiene `index.html` y `sign-of-the-times.mp3`) dentro del recuadro.
4. Netlify te dará un enlace listo para compartir por WhatsApp.

### Opción 2: GitHub Pages / Vercel
1. Crea un repositorio nuevo y sube `index.html`, `sign-of-the-times.mp3` y `README.md`.
2. Activa **GitHub Pages** desde *Settings → Pages* (rama `main` / carpeta `/root`) o importa el repositorio en Vercel.
