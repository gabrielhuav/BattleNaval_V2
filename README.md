# BattleNaval V2 (BitBattles)

**BitBattles** es una aplicación móvil educativa para Android, desarrollada en Kotlin, que combina el clásico juego de "Batalla Naval" con conceptos fundamentales de computación. El objetivo es enseñar sobre el **sistema binario**, el **código ASCII** y las **unidades de medida de almacenamiento** de una manera lúdica e interactiva.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=ovh.gabrielhuav.battlenaval_v2"><img alt="Disponible en Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/es-419_badge_web_generic.png" height="72"></a>
</p>

Este proyecto fue desarrollado como parte de la Maestría en Docencia para la Educación Media Superior (MADEMS) de la UNAM y fue implementado como una herramienta de enseñanza en el Taller de Cómputo del CCH Naucalpan.

## Descripción del Proyecto

La aplicación surge de la necesidad de encontrar métodos de enseñanza más atractivos para conceptos abstractos de la informática. "BitBattles" transforma el aprendizaje en una experiencia interactiva a través de dos modalidades principales:

* **Sección Educativa:** Módulos interactivos para aprender sobre el sistema binario, el código ASCII y las unidades de almacenamiento.
* **Sección de Juegos:** Incluye "Hundir la Flota Digital" (BitBattles), donde los jugadores deben convertir coordenadas a sistema binario y ASCII para poder jugar.

## Características Principales

### Educativas
* **Aprendizaje Interactivo:** Tutoriales sobre el sistema de numeración binario, decimal y código ASCII.
* **Conversor ASCII:** Una herramienta para convertir texto a su representación decimal y binaria en tiempo real.
* **Unidades de Medida:** Explicaciones sobre las unidades de almacenamiento digital como bytes, kilobytes, megabytes, etc.

### Lúdicas
* **Batalla Naval Binaria (BitBattles):** Juega al clásico "Hundir la Flota" donde las coordenadas se deben descifrar usando conversiones binarias y ASCII.
* **Modos de Juego:**
    * **Un Jugador:** Reta a la IA y pon a prueba tus conocimientos.
    * **Multijugador por Bluetooth:** Juega con un amigo en tiempo real.
* **Minijuegos Educativos:** Desafíos de conversión de decimal a binario y viceversa para practicar tus habilidades.

## Screenshots

| ![Menú Principal](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel1.png) | ![Selección de Tema](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel2.png) | ![Sistema Binario](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel3.png) |
| :---: |:---:|:---:|
| **Menú Principal** | **Selección de Tema** | **Sistema Binario** |
| ![Código ASCII](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel4.png) | ![Unidades de Medida](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel5.png) | ![Mini Juego](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel6.png) |
| **Código ASCII** | **Unidades de Medida** | **Mini Juego** |
| ![Conversor ASCII](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel7.png) | ![Multijugador Bluetooth](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel8.png) | ![Juego de Batalla Naval](https://github.com/gabrielhuav/BattleNaval_V2/raw/main/screenshots/cel9.png) |
| **Conversor ASCII** | **Multijugador Bluetooth** | **Juego de Batalla Naval** |

## Tecnologías Utilizadas

* **Lenguaje:** Kotlin
* **Plataforma:** Android (minSdk 24, targetSdk 36)
* **Entorno de Desarrollo:** Android Studio — AGP 9.1.1, Gradle 9.3.1, JDK 17
* **Comunicación:** Bluetooth para el modo multijugador

## Instalación

Para probar la aplicación:

1.  Clona este repositorio:
    ```
    git clone [https://github.com/gabrielhuav/BattleNaval_V2.git](https://github.com/gabrielhuav/BattleNaval_V2.git)
    ```
2.  Abre el proyecto en Android Studio.
3.  Compila y ejecuta la aplicación en un emulador o dispositivo Android.

> El proyecto necesita `app/google-services.json` para compilar. Para generar
> una versión firmada hacen falta además `key.properties` y el keystore; ver
> [docs/RELEASE-Y-FIRMA.md](docs/RELEASE-Y-FIRMA.md).

## Documentación

La carpeta [`docs/`](docs/README.md) reúne el contexto del proyecto:

* [Contexto pedagógico](docs/CONTEXTO-PEDAGOGICO.md) — marco de la tesis MADEMS y la secuencia didáctica.
* [Arquitectura](docs/ARQUITECTURA.md) — mapa de paquetes y su relación con los capítulos.
* [Android 16](docs/ANDROID-16.md) — migración a API 36 y pendientes para API 37.
* [Firma y publicación](docs/RELEASE-Y-FIRMA.md) — archivos de firma y proceso manual.
* [CI/CD](docs/CI-CD.md) — workflows de GitHub Actions y secrets.

[`AGENTS.md`](AGENTS.md) es el punto de entrada para asistentes de IA.

## Autor

* **Ing. Gabriel Hurtado Avilés**
