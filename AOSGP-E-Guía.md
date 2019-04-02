Para empezar:
===============

Para empezar el proceso de compilado, primero tienes que conocer [Git y Repo](http://source.android.com/source/using-repo.html).

Para inicializar el repositorio de forma local, puedes usar este comando:

```bash
    repo init -u https://github.com/aosgpe/manifest -b android-9.0.0_r34
```

Para sincronizarlo:
==================

```bash
    repo sync
```

También, puedes definir el numero de descargas paralelas para reducir el tiempo de espera:

```bash
    repo sync -f -jX ( X  es el numero de descargas paralelas, debe ser escogido en función de tu procesador )
```

Como compilar AOSGP E:
======================

Desde el directorio del proyecto, haz los siguientes comandos para poder construir tu imagen de sistema:

```bash
source build/envsetup.sh
lunch treble_<CPU arch>_<tipo de partition>-userdebug
make -jX (X es el numero de procesos paralelos que se pueden hacer simultaneamente, normalmente es el doble de hilos de tu cpu)
```

Guia para compilar Treble:
=========================

• Esta guía está extraída de [crear imagenes GSI](https://source.android.com/setup/build/gsi#downloading-gsis)

• Tipos de CPU:
	• ARM para móviles de 32 bits
	• ARM64 para móviles de 64 bits
	
• Tipos de particiones:
	• agN para teléfonos con actualizaciones no transparantes 
	• bgN para teléfonos con actualizaciones transparantes 
	• Puedes revisar esto con [*esta app*](https://play.google.com/store/apps/details?id=com.kevintresuelo.treble&hl=es)

-----------------------------------------------------------------------------

Redes Sociales:-
==============
* [**Página Web**](http://aosgp.org/ethernumen)
* [**Youtube**](https://www.youtube.com/channel/UCYjJT5cjGLqjt1C_YWxIrgg)
* [**Twitter**](https://twitter.com/aosgp)

Descargas:
=========

[![Descargar AOSGP E 1.x - P](https://aosgp.org/ethernum/wp-content/uploads/sites/2/2019/04/11954334231297714979molumen_download_button_1.svg)](https://downloads.aosgp.org/)

Creditos:
========

 * [**AOSP**](https://android.googlesource.com)
 * [**LineageOS**](https://github.com/LineageOS)
 * [**AospExtended**](https://github.com/AospExtended)
 * [**phhusson**](https://github.com/phhusson?tab=repositories)