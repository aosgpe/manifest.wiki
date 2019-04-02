Para Empezar:
===============

Treble es una restructuración de Android, que sitúa el vendor (drivers y libs necesarios para hacer funcionar a un dispositivo) en una partición, aparte del sistema, permitiendo que sistemas genéricos y no adaptados específicamente, sean funcionales. Todo esto pensado para poder crear actualizaciones mucho más rápidas y seguras, ya que cualquier dispositivo compatible con Android 8.1 será con 9.0 y viceversa.

![](https://2.bp.blogspot.com/-jEWq_-Aqp0U/W-y7jqbltjI/AAAAAAAAGLI/n8SrYPJSpAQp6SQ8CDuDjIiL3UNDSBifwCLcBGAs/s1600/2.png)

¿Por qué AOSGP E usar Treble?:
=============================

Quizás te estarás preguntando porque no se optimiza y se da soporte a cada móvil por separado, en vez de crear sistemas genéricos para muchos dispositivos, en parte, no es lo mismo usar algo diseñado para ello, que algo genérico.
Esto es así, pero no podemos atender a necesidades globales teniendo soporte para gran variedad de dispositivos, así que cuanto más lo usen mejor.
Además, hacemos uso de importantes herramientas de Android (y creadas por nosotros) como el uso de overlays (capas dentro de Android) para configuraciones especificas, o simplemente para añadir aplicaciones propietarias de fabricantes. Usamos también un sistema de [tweaks en kernel](https://github.com/aosgpe/vendor_aosgp/tree/android-9.0.0/prebuilt/common/etc/init.d) con el que podemos mejorar y optimizar el uso de nuestro sistema