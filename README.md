<p align="center"><img src="docs/img/icon.png" width="120" alt="Glucose Dash"></p>

<h1 align="center">Glucose Dash</h1>

<p align="center"><b>Pedalea viendo tu glucosa.</b> Tu glucosa del sensor en el Hammerhead Karoo, avisos que suenan y un toque para apuntar lo que comes.<br>
<i>Ride watching your glucose: your CGM glucose on the Hammerhead Karoo, alerts that beep and one tap to log what you eat.</i></p>

<p align="center">
<a href="https://github.com/pablomuelascc/glucose-dash/releases/latest"><b>⬇ Descargar / Download</b></a> ·
<a href="https://pablomuelas.cc/glucose-dash/">Pruébala en la web / Try it on the web</a> ·
<a href="#english">English</a>
</p>

<p align="center"><img src="docs/img/karoo_heroes.jpg" alt="Número grande: potencia, velocidad, pulso y glucosa"></p>

> **No es un producto sanitario.** Glucose Dash enseña datos de tu propia cuenta del sensor solo como información.
> No tomes decisiones de tratamiento con ella; confírmalo siempre con tu glucómetro o la app oficial de tu sensor.

## Qué hace

<p align="center">
<img src="docs/img/k_glucosa.png" width="31%" alt="Campo principal con la glucosa en grande">
<img src="docs/img/k_comida.png" width="31%" alt="Botones de comida">
<img src="docs/img/k_historial.png" width="31%" alt="Historial de comidas">
</p>

- **Tu glucosa en grande**, con el color de su nivel (muy baja, baja, en rango, alta, muy alta), la flecha de tendencia y cuánto ha cambiado en 5 y 15 minutos.
  También puede ser el número grande del campo principal, junto a potencia, velocidad y pulso.
- **Avisos en ruta** con pitido: glucosa baja o alta, «bajando: 70 en ~N min», sin lecturas durante 10 minutos y cuando vuelven.
  Y un recordatorio si llevas 40 minutos sin comer.
- **Botones de comida** con *tus* alimentos (nombre, ración y gramos de hidratos), en dos páginas. Cada toque suma los hidratos a la salida,
  los guarda en el archivo FIT (los ves en intervals.icu) y, si usas Nightscout, también allí. «Deshacer» quita el último.
- **Historial de comidas**: cada toma con hora y km; toca dos veces para borrar una equivocada (también de Nightscout).
- **Paneles** de salida, glucosa (mínima, máxima, media, % en rango y las últimas 3 horas), esfuerzo, tiempo y análisis.
- Si el Karoo pierde cobertura, la glucosa y las comidas se ponen al día solas al volver.

<p align="center"><img src="docs/img/karoo_panels.jpg" alt="Paneles: salida, glucosa, esfuerzo, tiempo y análisis"></p>

## De dónde saca la glucosa

| Fuente | Qué necesitas | Notas |
|---|---|---|
| **Nightscout** | La dirección de tu web y el API secret (o un token con lectura; *readable* + *careportal* para apuntar comidas). | Recomendada. Las comidas se guardan como `Carb Correction`. |
| **LibreLinkUp** | El correo y la contraseña de una cuenta **seguidora** de LibreLinkUp que aceptó la invitación del dueño del sensor. | Acceso no oficial, solo lectura. No permite guardar comidas (se quedan en el Karoo y en el FIT). |
| **Dexcom Share** | Tu usuario, contraseña y región de Dexcom, con Compartir activado y al menos un seguidor. | G6, G7, ONE+. Acceso no oficial, solo lectura. |
| **xDrip+ / Juggluco** | Nada que escribir: el Karoo lee el móvil por su punto de acceso WiFi. En xDrip+ activa *xDrip Web Service* y *Open Web Service*; en Juggluco, *Servidor web*. | Funciona sin cobertura. |

## Instalación

1. Descarga el último `app-release.apk` de [Releases](https://github.com/pablomuelascc/glucose-dash/releases/latest).
2. Instálalo en el Karoo: app Hammerhead Companion → *Sideload*, o `adb install app-release.apk`. Después, el Karoo encuentra solo las versiones nuevas.
3. Abre **Glucose Dash** en el Karoo: en **Glucosa** elige tu fuente («Ahora» enseña tu última lectura cuando funciona) y en **Comidas** pon tus alimentos.
4. Edita un perfil de ruta y añade los campos (en la lista salen en inglés): *Glucose Dash* (el principal), *Food* y *Food 2* (cada uno solo en una página) y *Food history*.

Guía paso a paso, con un Karoo que se puede tocar: **<https://pablomuelas.cc/glucose-dash/>**

## Privacidad

Sin cuentas ni servidores nuestros. El secreto de Nightscout y las contraseñas de LibreLinkUp o Dexcom se quedan en el Karoo, en el
almacenamiento privado de la app, y solo se envían a la fuente que elijas. El panel del tiempo pide la previsión a Open-Meteo con tu
posición aproximada (redondeada a unos 100 m). Más detalles: <https://pablomuelas.cc/glucose-dash/privacidad/>

## También para Garmin

Glucose Dash para los Garmin Edge táctiles (1040, 1050, 1060, 840, 850 y Explore 2) está en la tienda Connect IQ.
La app del móvil Android llegará pronto.

## Licencia y créditos

Glucose Dash se basa en [Pangu Dash](https://github.com/mschache/pangu-dash) de mschache, con licencia Apache 2.0
(ver [`LICENSE`](LICENSE) y [`NOTICE`](NOTICE)). Las fuentes llevan la SIL Open Font License ([`LICENSES`](LICENSES)).
Aquí se publica solo la app; el código de Glucose Dash no se publica.
El nombre «Glucose Dash», su icono y la marca @pablomuelascc no se ceden: no los uses en otras apps.

Hecha por [@pablomuelascc](https://pablomuelas.cc), ciclista con diabetes tipo 1.

---

<a id="english"></a>
## English

**Glucose Dash** is a Hammerhead Karoo extension for riders with diabetes, built on Pangu Dash.

- **Your glucose, big**, colored by level, with the trend arrow and the change in 5 and 15 minutes; it can also be the big number of the main field.
- **Ride alerts** that beep: low or high, "falling: 70 in ~N min", no readings for 10 minutes and when they come back, and a reminder after 40 minutes without eating.
- **Food buttons** with *your* foods on two pages. Each tap adds the carbs to the ride, saves them in the FIT file (shown in intervals.icu) and, with Nightscout, there too. Undo takes back the last one.
- **Food history** with time and km; tap twice to delete a mistake (also from Nightscout).
- **Panels**: ride, glucose (min, max, average, % in range, last 3 hours), effort, weather and analysis.
- **Sources**: Nightscout, LibreLinkUp (follower account, read only), Dexcom Share (read only), or xDrip+/Juggluco over the phone's hotspot, without coverage.

**Install:** download the latest `app-release.apk` from [Releases](https://github.com/pablomuelascc/glucose-dash/releases/latest) and sideload it
(Hammerhead Companion app → *Sideload*, or `adb install app-release.apk`). The Karoo then finds new versions by itself.
Open Glucose Dash, choose your glucose source and your foods, and add the fields to a ride profile.
The app follows the Karoo's language (Spanish or English).

**Privacy:** no account and no server of ours. Your secrets stay on the Karoo and only go to the source you chose.
The weather panel asks Open-Meteo for the forecast at your approximate position (rounded to about 100 m).

**Not a medical device.** For information only; never base treatment decisions on it.

**License:** based on [Pangu Dash](https://github.com/mschache/pangu-dash) (Apache 2.0, see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).
Only the app is published here; the Glucose Dash source code is not. The name "Glucose Dash", its icon and the @pablomuelascc brand are not licensed for use in other apps.
