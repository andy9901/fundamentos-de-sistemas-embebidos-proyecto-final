# Inventario y Licencias de Juegos

## Resumen de Licencias

| # | Juego | Sistema | Autor | Licencia de Código | Fuente / URL | Fecha de Consulta |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Concentration Room** | NES | Damian Yerrick (© 2010) | GPL v3 o posterior | [pineight.com](https://pineight.com) | 16/nov/2026 |
| 2 | **Lan Master** | NES | Shiru (© 2011) | Dominio Público | [untergrund.net](https://untergrund.net) | 18/nov/2026 |
| 3 | **Lawn Mower** | NES | Shiru (© 2011) | Dominio Público | [untergrund.net](https://untergrund.net) | 18/nov/2026 |
| 4 | **Keeping SNES Alive!** | SNES | Dr. Ludos | Creative Commons CC-BY | [itch.io](https://itch.io) | 18/nov/2026 |
| 5 | **Keep on Driving** | SNES | torte00 | Licencia MIT | [itch.io](https://itch.io) | 18/nov/2026 |
| 6 | **Solar Guard** | GBA | Deft Spade (© 2021) | GPL v3 o posterior | [GitHub](https://github.com) | 18/nov/2026 |
| 7 | **CASCADE7** | GBA | Mick Schroeder | Licencia MIT | [GitHub](https://github.com) | 20/nov/2026 |
| 8 | **Dottie Flowers** | SNES | Goldlocke | Freeware / No comercial (Sin código fuente) | [itch.io](https://itch.io) | 24/nov/2026 |
| 9 | **Skyland** | GBA | evanbowman | MPL-2.0 (Código) / Propietaria (Arte) | [itch.io](https://itch.io) / [GitHub](https://github.com) | 24/nov/2026 |
| 10 | **Excitebike** | NES | Nintendo (© 1984) | Propietaria / Copyright (Todos los derechos reservados) | [retrogames.cz](https://www.retrogames.cz/play_055-NES.php) | 29/nov/2026 |

---

## Detalles, Créditos y Notas por Juego

### 1. Concentration Room
* **¿Dónde se verificó?** `README.html`
* **Créditos:** Tipografía del logo (*Wasted collection*). Fuente monoespaciada del menú proveniente del demo *Who’s Cuter* (basada en *Apple Chicago* de Susan Kare). Los 36 emblemas de cartas fueron diseñados por el autor. Música y engine no declarados.
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** El README añade una excepción especial que permite copiar y distribuir copias exactas del programa en formato iNES o UNIF sin el código fuente, lo cual justifica su inclusión en el repositorio. Aclara no estar patrocinado por Nintendo.

### 2. Lan Master
* **¿Dónde se verificó?** `manual.pdf` (sección *Introduction*) dentro del archivo `.zip`.
* **Créditos:** Programa, arte y música por Shiru. Pruebas por Gibson, 0xabad1dea, Brad, Alone Coder y mbrenaman.
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** El archivo es `Lan_Master.nes` (~40 KB, versión actualizada en 2015 que corrige un bug de pausa). El `.zip` incluye etiquetas y manual, pero en el repositorio solo se utiliza el `.nes`. Liberado al dominio público ("PD 2011 Shiru") sin garantía.

### 3. Lawn Mower
* **¿Dónde se verificó?** `manual.pdf` (página *Introduction*, en inglés y ruso).
* **Créditos:** Código, gráficos y música por Shiru. Pruebas por Alone Coder, B00daW (en consola real), Pinball Wizzard y MrFTBN. Herramientas modificadas en `notes.txt`: Graphics Gale, FamiTracker, NESASMv3.1, NES Screen Tool y FamiTone.
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** El archivo es `Lawn_Mower.nes` (~24 KB, NROM). Inspirado en el clásico de BK-0010 y ZX Spectrum (sin código reutilizado). `notes.txt` advierte que no funciona en Jnes ni UberNES (pendiente probar en Mednafen).

### 4. Keeping SNES Alive!
* **¿Dónde se verificó?** Página oficial en itch.io.
* **Créditos:** Programado en C con **PVSNESlib** (de Alekmaul). Música: *"7049 Bytes of Memories"* por XRACECAR.
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** ROM descargada.

### 5. Keep on Driving (SNES)
* **¿Dónde se verificó?** Página oficial en itch.io.
* **Créditos:** 
  * *Codificación:* PVSNESLIB + Programmers Editor, ChatGPT y ejemplo *yoshiracing*.
  * *Gráficos:* torte00. Portada web generada con IA/ChatGPT.
  * *Música:* *"Midnight Mischeif"* (2002) por Raicho Genshirin e Ikkakujyu (`arpg_mischeif.it`, Mod Archive ID: 34010).
  * *Sonido:* MINI 40 SFX PACK de Mikiz (itch.io, carpeta `jump`, archivo `5.it`).
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** Desarrollado para el *SNES DEV Game Jam 2026* (peso: 256 kB).

### 6. Solar Guard
* **¿Dónde se verificó?** `README.md` (sección *Licensing*) y archivo `LICENSE` del repositorio.
* **Créditos:** 
  * *Engine:* Butano (de GValiente).
  * *Música original:* Compuesta en Beepbox y convertida a `.it` con OpenMPT (muestras de OpenMPT o `GM.DLS` de Windows).
  * *Arte de terceros (14 fuentes en Art Acknowledgments):*
    * **Dominio público / CC0:** NaksRifati (*Space Carrier*), Rawdanitsu (*Some Top-down spaceships*), The_Scientist___ (*Asteroids/Debris Set*), Pixel-boy (*font-8x8*) y NASA (*Asteroid Belt*).
    * **CC BY 3.0:** Eikester y nareiK (*Space Ships*), Millionth Vector (*Faction9 Spacestations* y *Textured space station*) e Ivan Voirol (*Grid HUD*).
    * **CC BY-SA 3.0:** Shiny Ogre (*Solar System*) y Skorpio (*Top-down Space Fighters*).
    * **OGA-BY 3.0:** Arth Carvalho (*Planet Orbit Background*).
    * **CC BY / BY-SA 3.0 y 4.0:** FunwithPixels (*Brown Asteroid*).
* **Evidencia:** `captura_X.png`, `README_X.txt`
* **Notas:** Efectos de sonido (`sfx_*.wav`) no declarados. El README aclara que solo el código y los assets originales van bajo GPL v3.0; los derivados de terceros conservan su licencia original y exigen atribución.

### 7. CASCADE7
* **¿Dónde se verificó?** `README.md` (sección *Licensing & Credits*) y archivo `LICENSE` del repositorio.
* **Créditos:** Engine: **Butano** (de GValiente, enlazado como submódulo). Arte, música y 6 efectos `.wav` (`crack`, `clear`, `game_over`, `rise`, `reveal`, `chain`) sin créditos de terceros declarados.
* **Notas:** Versión 1.0.0 (19 de marzo de 2026). El README indica © 2026 y `LICENSE` dice © 2025. La licencia MIT cubre el código, pero el nombre *CASCADE7* y su logo son marcas registradas de Mick Schroeder, LLC (prohibido usarlos en versiones modificadas, aunque no afecta distribuir el ROM original). El `.zip` contiene la carpeta `butano/` vacía.

### 8. Dottie Flowers
* **¿Dónde se verificó?** Página oficial en itch.io.
* **Créditos:** Desarrollado por Goldlocke.
* **Notas:** Proyecto estrictamente no comercial (*not for sale*, sin venta de copias ni donaciones). Se distribuye gratuitamente como ROM digital (`Dottie Flowers (J) (v1.1).sfc` de 1 MB y versión *Widescreen* de 2 MB). Se puede incluir en el repositorio siempre que no tenga fines comerciales y se mantenga la atribución al autor.

### 9. Skyland
* **¿Dónde se verificó?** Repositorios oficiales en GitHub (`evanbowman/skyland-gba` y `evanbowman/skyland-beta`) y comentarios del desarrollador en itch.io.
* **Créditos:** 
  * *Programación y Engine:* Evan Bowman (C++ desde cero, con intérprete integrado *Skyland LISP* para niveles y mods).
  * *Música:* Tema del título (*"Shadows"*) compuesto y grabado por **Music2Hues** (con licencia adquirida por el autor para el juego).
* **Notas:** La licencia **MPL-2.0** cubre el software y código fuente. El arte del juego tiene derechos reservados (no está bajo licencia libre y no se permite su reutilización sin permiso). La descarga de `Skyland.gba` es gratuita, pero su reventa física o digital está prohibida.

### 10. Excitebike
* **¿Dónde se verificó?** Ficha del juego en RetroGames.cz (`play_055-NES.php`).
* **Créditos:** Desarrollado y publicado por **Nintendo** (1984). Diseño: **Shigeru Miyamoto**. Música: **Akito Nakatsuka**.
* **Notas:** Juego comercial clásico de NES (tamaño: 24 KB; emulador recomendado: FCEUX). A diferencia de los juegos *homebrew* anteriores, cuenta con **Copyright propietario de Nintendo**; la página web solo permite jugarlo en línea (*stream only*, sin descarga) y aclara que la licencia *Creative Commons 3.0* del sitio aplica únicamente a los textos descriptivos, no a la propiedad intelectual del juego (por lo que no debe incluirse la ROM en un repositorio público de GitHub).
