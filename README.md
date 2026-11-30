# Consola de videojuegos retro

Proyecto final de Fundamentos de Sistemas Embebidos (Facultad de Ingeniería, UNAM).
Consola retro sobre una Raspberry Pi 3B con Raspberry Pi OS Lite. Emula NES, SNES y GBA
con Mednafen, tiene un menú propio y se opera solo con un gamepad.

**Video demostrativo:** [https://youtu.be/Z3YAnkHUAS4]

## Características
- Arranque directo, sin escritorio
- Menú con pestañas NES / SNES / GBA
- Control completo con gamepad
- Importación de ROMs desde una memoria USB, sin duplicados
- [Otras que sí estén implementadas]

## Requisitos de hardware
- Raspberry Pi 3B, fuente de 5 V y 2.5 A, microSD
- Control de Xbox One con cable USB
- Pantalla con HDMI y cable
- Memoria USB (opcional)
## Uso

### Navegar el menú
| Botón | Acción |
|---|---|
| Cruceta | Elegir un juego |
| A | Jugar |
| LB / RB | Cambiar de consola |
| Select | Modo kiosko (carrusel de fotos y videos) |
| Menu | Abrir el apagado (A confirma, B cancela) |

### Salir de un juego
Pulsación corta del botón Xbox.

### Apagar
Mantener el botón Xbox 3 segundos, o Menu y luego A.

### Importar ROMs desde una memoria USB
1. Inserta una memoria USB con los ROMs dentro de sus carpetas.
2. El sistema detecta la memoria y la monta temporalmente en `/mnt/temporal_usb/`.
3. Busca en toda la memoria los archivos con extensiones válidas para Mednafen
   y copia a su carpeta los ROMs y las imágenes que estén junto a ellos.
   Los archivos fuera de las carpetas de ROMs se ignoran.
4. Cada archivo se compara con los que ya existen: si hay coincidencia, no se copia.
5. Al terminar, la memoria se expulsa de forma segura y se muestra un aviso con los
   archivos copiados.

**Si estás jugando:** el sistema guarda el estado de la partida con el guardado rápido de
Mednafen, cierra el emulador al terminar la copia y muestra el aviso. Si decides reanudar,
se carga el punto de guardado.

**Si estás en el menú:** se muestra el aviso con la cantidad de archivos copiados.

## Estructura
      assets
      roms
      src

## Créditos y licencias de terceros

| Juego | Sistema | Autor | Licencia | Fuente |
|---|---|---|---|---|
| Concentration Room | NES | Damian Yerrick | GPL v3 o posterior | https://pineight.com/nes/ |
| Lan Master | NES | Shiru | Dominio público | https://shiru.untergrund.net/software.shtml |
| Lawn Mower | NES | Shiru | Dominio público | https://shiru.untergrund.net/software.shtml |
| Keep on Driving | SNES | torte00 | MIT (código) | https://torte00.itch.io/keep-on-driving |
| Solar Guard | GBA | Deft Spade | GPL v3 (el arte de terceros conserva su licencia) | https://github.com/Deft-Spade/Solar-Guard/releases/tag/GBA-JAM-2021 |
| CASCADE7 | GBA | Mick Schroeder | MIT | https://cascade7.mickschroeder.com |

El detalle de cada juego (créditos de arte y música, evidencias) está en [assets/ROMS.md](assets/ROMS.md).
Otros componentes: Mednafen [licencia: verifica], Pygame [licencia: verifica].

## Licencia
El código de este proyecto se distribuye bajo licencia MIT. Ver [LICENSE](LICENSE).
Los juegos conservan las licencias de sus autores indicadas arriba.
