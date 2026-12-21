# Creality M1 & R1 Master Studio Pro

🌍 [Read in English](README.md)

App web gratuita, hecha con ayuda de Claude (IA), para preparar bobinas de filamento con la extrusora **Creality M1** y la trituradora **Creality R1**. Calcula cuánto material virgen, reciclado y colorante hay que poner en la tolva para conseguir el color y el peso que quieres, y te da los ajustes para imprimir con ese filamento.

**Usar la app:** https://xvidali.github.io/creality-m1-studio/

Funciona en el navegador del ordenador o del móvil, se puede instalar como app y sigue funcionando sin conexión a internet.

![Captura de la app](docs/captura.png)

## Qué hace

### Mezcla y color
- Eliges el polímero (PLA, PLA-CF, PETG, ABS o TPU), el peso de la bobina, la purga y el porcentaje de material triturado con la R1.
- Indica los gramos exactos de **pellets vírgenes**, **triturado R1** y **masterbatch** (colorante).
- Reparte el colorante en cian, magenta, amarillo, negro y blanco para llegar al color elegido, y descuenta el color que ya aportan los restos reciclados.
- Una barra muestra la proporción de cada material en la tolva, y la app toma el color de la bobina que estás preparando.
- Avisa si el color de los restos es demasiado fuerte para conseguir el color deseado.

### Simulador de tolerancia
- Estima el rango de diámetro del filamento según el porcentaje de reciclado.
- Recomienda el **flow ratio** para Bambu Studio, OrcaSlicer o PrusaSlicer, junto con la temperatura de boquilla y cama y el tipo de boquilla.
- Copia los valores o un perfil completo del filamento con un clic.

### Compuestos especiales
- Calcula cuánto aditivo añadir: café, flores, madera, fibra de carbono, polvo fosforescente, purpurina o espumante.
- Indica la boquilla necesaria y el desgaste que provoca en el husillo de la M1.

### Producción y costes
- Estima la duración de la extrusión y la hora de finalización.
- Incluye un temporizador con aviso sonoro.
- Calcula el coste de cada bobina y el ahorro frente a comprarla hecha.

### Recetas y etiquetas
- Guarda tus mezclas como recetas, para cargarlas de nuevo, exportarlas o importarlas en JSON.
- Genera una **etiqueta imprimible** para la bobina con un **código QR** que se lee con el móvil y contiene el material, la temperatura, el flow ratio y el lote.

## Otras características
- Disponible en español, catalán, inglés, francés y alemán.
- Modo claro y modo oscuro.
- Se instala como app (PWA) y funciona sin conexión.
- No necesita registro: las recetas y los ajustes se guardan solo en tu navegador.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa: diseño, cálculos y textos |
| `sw.js` | Permite usar la app sin conexión |
| `manifest.json` | Datos para instalarla como app |
| `fonts/` | Tipografía Barlow (licencia SIL Open Font License) |
| `icon-192.png`, `icon-512.png` | Iconos de la app |

El código QR se genera con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) de Kazuhiko Arase (licencia MIT), incluido dentro de `index.html`.

## Aviso

Los resultados son estimaciones orientativas. Haz siempre una prueba pequeña antes de extruir una bobina completa, sobre todo con aditivos o con mucho material reciclado.

## Autor

Xavier Vidal Iruela. La idea, qué debía calcular y las pruebas son mías; la mayor parte del código se escribió con Claude (IA). No soy programador profesional, pero seguiré manteniéndola y mejorándola.
