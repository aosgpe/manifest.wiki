To Start:
===============

Treble es una restructuración de Android, que sitúa el vendor (drivers y libs necesarios para hacer funcionar a un dispositivo) en una partición, aparte del sistema, permitiendo que sistemas genéricos y no adaptados específicamente, sean funcionales. Todo esto pensado para poder crear actualizaciones mucho más rápidas y seguras, ya que cualquier dispositivo compatible con Android 8.1 será con 9.0 y viceversa.

Treble is a new structure of Android, which move vendor (drivers and libs needed to boot a device) to a new partition, outside of system, making new methods to create generic systems, and not adapted for one phone only. That was create to get more stable and faster updates, because every phone compatible with Android 8.1, will be with 9.0 too!

![](https://2.bp.blogspot.com/-jEWq_-Aqp0U/W-y7jqbltjI/AAAAAAAAGLI/n8SrYPJSpAQp6SQ8CDuDjIiL3UNDSBifwCLcBGAs/s1600/2.png)

Why use Treble in AOSGP E?:
=============================

Maybe you are asking why it is not optimized for each mobile which is supported, instead of creating generic systems for many devices, because it is not the same to use something designed for it, that something generic.
This is so, but we can not meet global desire with big support for a variety of devices, so the more they use it better.
In addition, we use important Android tools (and others created by us) like use of overlays (layers inside Android) for simulate specific configurations, or add proprietary applications of manufacturers. We also use [tweaks in kernel] (https://github.com/aosgpe/vendor_aosgp/tree/android-9.0.0/prebuilt/common/etc/init.d) with which we can improve and optimize AOSGP E