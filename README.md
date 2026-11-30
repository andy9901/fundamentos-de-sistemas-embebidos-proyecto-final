# Consola de videojuegos retro

Proyecto final de Fundamentos de Sistemas Embebidos (Facultad de Ingeniería, UNAM).
Consola retro sobre una Raspberry Pi 3B con Raspberry Pi OS Lite. Emula NES, SNES y GBA
con Mednafen, tiene un menú propio y se opera solo con un gamepad.

**Video demostrativo:** [Ver en YouTube](https://youtu.be/Z3YAnkHUAS4)

## Características
- Arranque directo con imagen y sonido de inicio, sin escritorio
- Menú con pestañas NES / SNES / GBA
- Control completo con gamepad
- Importación de ROMs, fotos y videos desde una memoria USB, sin repetir archivos con el mismo nombre
- Guardado de la partida y reanudación al importar una USB durante un juego
- Modo kiosko con carrusel de fotos y videos
- Apagado con confirmación

## Requisitos de hardware
- Raspberry Pi 3B, fuente de 5 V y 2.5 A, microSD
- Control de Xbox One con cable USB
- Pantalla con HDMI y cable
- Memoria USB (opcional)

## Instalación
```bash
git clone https://github.com/andy9901/fundamentos-de-sistemas-embebidos-proyecto-final.git
cd fundamentos-de-sistemas-embebidos-proyecto-final
sudo ./install.sh
```
Después, reinicia la Raspberry Pi. [Quita esta sección y explica la instalación manual si no existe `install.sh`.]

## Uso

### Navegar el menú
| Botón | Acción |
|---|---|
| Cruceta o palanca izquierda | Elegir un juego |
| A | Jugar |
| LB / RB | Cambiar de consola |
| Select | Modo kiosko (carrusel de fotos y videos) |
| Menu | Abrir el apagado (A confirma, B cancela) |

Si pasan 60 segundos sin tocar nada en el menú, entra solo al modo kiosko.

### Salir de un juego
Pulsación corta del botón Xbox.

### Apagar
Mantener el botón Xbox 3 segundos, o Menu y luego A.

### Importar ROMs desde una memoria USB
1. Inserta una memoria USB con los ROMs, fotos o videos.
2. El sistema la detecta y la monta en modo de solo lectura en `/mnt/usb_consola`.
3. Copia los ROMs (`.nes`, `.sfc`, `.smc`, `.gba`) a la carpeta de su consola, y las fotos
   (`.jpg`, `.jpeg`, `.png`) y los videos (`.mp4`, `.mkv`, `.avi`, `.mov`) a las carpetas del kiosko.
4. Un archivo que ya existe con el mismo nombre no se copia.
5. Al terminar, se desmonta la memoria y se muestra un aviso con el conteo de lo importado.

**Si estás jugando:** el sistema guarda el estado de la partida, cierra el emulador y muestra
el aviso. Puedes elegir «Continuar jugando» (se carga el estado guardado) o «Salir al menú».

**Si estás en el menú:** se muestra el aviso y puedes presionar «Aceptar».

## Estructura
```
README.md contiene el enlace del video ilustrativo
LICENSE
src/      código del menú, atajos, kiosko e importación por USB
bin/      script de arranque (arranque.sh)
assets/   recursos y ROMS.md con los créditos y licencias de los juegos
doc/      reporte
```

## Autores
- Ariadna Osiris Sánchez Meza: sistema base, menú y arranque
- Luis Zuñiga Salgado: importación por USB
- García Cruz Andrea: documentación, fichas de licencias, repositorio y paquete

## Créditos y licencias de terceros

| Juego | Sistema | Autor | Licencia | Fuente |
|---|---|---|---|---|
| Concentration Room | NES | Damian Yerrick | GPL v3 o posterior | https://pineight.com/nes/ |
| Lan Master | NES | Shiru | Dominio público | https://shiru.untergrund.net/software.shtml |
| Lawn Mower | NES | Shiru | Dominio público | https://shiru.untergrund.net/software.shtml |
| Excitebike | NES | Nintendo (Shigeru Miyamoto, Akito Nakatsuka) | Copyright / Propiedad intelectual de Nintendo (solo demostración educativa, ROM no redistribuida) | https://www.retrogames.cz/play_055-NES.php |
| Keep on Driving | SNES | torte00 | MIT (código) | https://torte00.itch.io/keep-on-driving |
| Flowers | SNES | [Autor en itch.io / GitHub] | Homebrew gratuito (uso no comercial) | [Enlace de descarga del ROM] |
| Solar Guard | GBA | Deft Spade | GPL v3 (el arte de terceros conserva su licencia) | https://github.com/Deft-Spade/Solar-Guard/releases/tag/GBA-JAM-2021 |
| CASCADE7 | GBA | Mick Schroeder | MIT | https://cascade7.mickschroeder.com |
| Skyland | GBA | Evan Bowman (música: Music2Hues) | MPL-2.0 (código; arte y música con derechos reservados) | https://github.com/evanbowman/skyland-gba |

El detalle de cada juego (créditos de arte y música, evidencias) está en [assets/ROMS.md](assets/ROMS.md).

Otros componentes:
- Mednafen: GNU Versión GPL-2.0 o posterior
- Pygame: GNU Versión 2.1 Copyright (C) 1991, 1999

## Licencia
El código de este proyecto se distribuye bajo licencia MIT. Ver [LICENSE](LICENSE).
Los juegos conservan las licencias de sus autores indicadas arriba.
