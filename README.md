<p align="center"><img src="docs/img/icon.png" width="120" alt="Glucose Dash"></p>

<h1 align="center">Glucose Dash</h1>

<p align="center"><b>Pedalea viendo tu glucosa.</b> Tu glucosa del sensor en el Hammerhead Karoo, avisos que suenan y un toque para apuntar lo que comes.<br>
<i>Ride watching your glucose: your CGM glucose on the Hammerhead Karoo, alerts that beep and one tap to log what you eat.</i></p>

<p align="center">
<a href="https://github.com/pablomuelascc/glucose-dash/releases/latest"><b>⬇ Descargar / Download</b></a> ·
<a href="https://pablomuelas.cc/glucose-dash/">Pruébala en la web / Try it on the web</a> ·
<a href="#versiones">Versiones</a> ·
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
- **20 paneles** debajo del número grande, que se pasan con las flechas y se ordenan o se apagan en los ajustes.
- La **glucosa se guarda en el archivo FIT** (campo `glucose`, mg/dL), para verla en intervals.icu junto a la potencia y el pulso.
- Si el Karoo pierde cobertura, la glucosa y las comidas se ponen al día solas al volver.

### Los paneles de la glucosa y la comida

<p align="center"><img src="docs/img/karoo_paneles_nuevos.jpg" alt="Paneles Comer, En marcha, Pulso · potencia · glucosa, Resumen y Compañero"></p>

- **Comer**: tu glucosa, lo comido, el ritmo en g/h, lo quemado y el consejo de ahora («OK · siguiente en 1 h 12», «Come ya»).
  Con la app del móvil te dirá también **qué alimento** tomar según lo que cada uno te sube en tus propias salidas (llega con su próxima versión, ahora en prueba).
  Un toque en el centro apunta la comida.
- **En marcha**: los hidratos que aún están actuando de cada toma y cuánto tendrás **en 30 minutos** (una estimación).
- **Pulso · potencia · glucosa**: arriba la glucosa de 3 horas; abajo los últimos 5 minutos, con la potencia por zonas, la raya del FTP y el pulso.
  Avisa si el pulso sube a igual potencia (cansancio, calor o falta de comida).
- **Resumen**: la salida hasta ahora (distancia, tiempo, desnivel, NP, pulso, kcal, hidratos) y su glucosa. Se abre solo al pausar, también con la pausa automática.
- **Compañero**: la glucosa de otra persona (LibreLinkUp o Dexcom) al lado de la tuya.
- **Glucosa**: mínima, máxima, media, % en rango y las últimas 3 horas.

### Y los de siempre, para la ruta y el entreno

<p align="center"><img src="docs/img/karoo_paneles_ruta.jpg" alt="Paneles Alimentación, Subida, Entreno, Resultados y Coach"></p>
<p align="center"><img src="docs/img/karoo_panels.jpg" alt="Paneles Salida, Glucosa, Esfuerzo, Tiempo y Análisis"></p>

Salida, Esfuerzo, Subida, Bajada, Segmento, Ritmo, Alimentación, Tiempo (viento y lluvia), Vuelta, Análisis, Resultados, Entreno, Bici y Coach,
los de Pangu Dash. Todas las capturas llevan datos de ejemplo.

### Avisos

- Glucosa baja, muy baja (repite cada 5 minutos), alta, «bajando: 70 en ~N min», sin lecturas 10 minutos y cuando vuelven.
- 40 minutos sin comer.
- **Antes de un bloque fuerte**: unos 3 minutos antes, si la glucosa va baja o bajando y no tienes hidratos en marcha.
- **Rachas**: cada hora seguida en rango, y las salidas seguidas al 100 %.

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
5. Si solo quieres la glucosa en un hueco de tus páginas, sin paneles ni comida, está [Glucose Dash Mini](https://github.com/pablomuelascc/glucose-dash-mini). Se pueden tener las dos.

Guía paso a paso, con un Karoo que se puede tocar: **<https://pablomuelas.cc/glucose-dash/>**

## Privacidad

Sin cuentas ni servidores nuestros. El secreto de Nightscout y las contraseñas de LibreLinkUp o Dexcom se quedan en el Karoo, en el
almacenamiento privado de la app, y solo se envían a la fuente que elijas. El panel del tiempo pide la previsión a Open-Meteo con tu
posición aproximada (redondeada a unos 100 m). Más detalles: <https://pablomuelas.cc/glucose-dash/privacidad/>

## También para Garmin

En la tienda Connect IQ: [Glucose Dash](https://apps.garmin.com/apps/1d80a43a-c0c3-4a78-a02b-e0ec1d68eada) (15 paneles) y
[Glucose Dash Comida / Food](https://apps.garmin.com/apps/65ae32d1-417b-4f97-bf8d-2acda4b0f6d7) para los Edge táctiles (1040, 1050, 1060, 840, 850 y Explore 2),
y [Glucose Dash Mini](https://apps.garmin.com/apps/d549b62f-331e-4ca0-9734-3b75e14b643b) para 19 Edge.

La **app del móvil Android** (tus salidas con su glucosa, qué te sube cada alimento y las imágenes para compartir) está en prueba en Google Play.

<a id="versiones"></a>
## Versiones

| Versión | Fecha | Qué cambia |
|---|---|---|
| **1.0.6** | 26/12/2026 | La glucosa **alta sale en morado**: antes la «muy alta» y la «baja» eran del mismo naranja. El panel **Subida** se abre solo con el Climber del Karoo, con ruta o sin ella, y **Bajada**, en los descensos. **Resumen** se abre también en la pausa automática. La glucosa que manda la **app del móvil por Bluetooth** va primero, con tu otra fuente de reserva. Los nombres de los paneles se leen enteros. |
| **1.0.5** | 22/12/2026 | Botón **«Probar la conexión»** en los ajustes de glucosa: pide una lectura en ese momento y te dice si llega o, en palabras sencillas, qué falla. **LibreLinkUp** se adapta solo cuando Abbott pide una versión más nueva de su app. |
| **1.0.4** | 20/12/2026 | **LibreLinkUp arreglado.** Abbott empezó a rechazar las versiones antiguas de su app y salía «LibreLinkUp: cierra sesión en su app y vuelve a entrar» aunque el correo y la contraseña estuvieran bien. Ahora entra como una versión actual de LibreLinkUp. |
| **1.0.3** | 13/12/2026 | Panel **Pulso · potencia · glucosa** rehecho: glucosa de 3 h arriba y los últimos 5 min abajo (potencia por zonas, FTP y pulso; sin potenciómetro, zonas de pulso). Aviso nuevo «Pulso +N a igual potencia». |
| **1.0.2** | 12/12/2026 | Paneles nuevos **Comer**, **En marcha**, **Pulso · potencia · glucosa**, **Resumen** y **Compañero**. Aviso antes de un bloque fuerte y rachas en rango. La glucosa se guarda en el FIT. NP, potencia media y kcal ya no desaparecen cuando el potenciómetro se duerme en una parada. Incluye los arreglos de la 1.0.1, que no salió por separado: el aviso de muy baja repite cada 5 min, «--» tras 30 min sin lecturas, envíos que se recuperan al volver la cobertura y el código de 6 cifras que se bloquea tras 5 fallos. |
| **1.0.0** | 07/12/2026 | Primera versión: la glucosa en grande con las cuatro fuentes, avisos en ruta, botones de comida, historial y los paneles de Pangu Dash. |

Las notas de cada versión, en inglés y español, están en [Releases](https://github.com/pablomuelascc/glucose-dash/releases).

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
- **20 panels** under the big number. Glucose Dash's own: **Eat** (what to eat now; with the next phone app version, now in testing, also which food, learned from your own rides), **On board** (carbs still acting and a 30 min forecast),
  **HR · power · glucose**, **Summary** (opens when you pause or auto-pause), **Companion** (a second rider's glucose) and **Glucose**. Plus the Pangu Dash ones: ride, effort, climb, descent, segment, pace, fuel, weather, lap, analysis, results, workout, bike and coach.
- **More alerts**: very low repeating every 5 min, a fuel alert about 3 min before a hard interval, and in-range streaks.
- **Glucose saved in the FIT file** (`glucose`, mg/dL), shown in intervals.icu.
- **Sources**: Nightscout, LibreLinkUp (follower account, read only), Dexcom Share (read only), or xDrip+/Juggluco over the phone's hotspot, without coverage.

**Install:** download the latest `app-release.apk` from [Releases](https://github.com/pablomuelascc/glucose-dash/releases/latest) and sideload it
(Hammerhead Companion app → *Sideload*, or `adb install app-release.apk`). The Karoo then finds new versions by itself.
Open Glucose Dash, choose your glucose source and your foods, and add the fields to a ride profile.
The app follows the Karoo's language (Spanish or English).

**Versions:** **1.0.6** (26 Dec 2026) high glucose is purple, Climb opens with the Karoo Climber (route or not) and Descent on a downhill, Summary also on auto-pause, phone glucose over Bluetooth first · **1.0.5** (22 Dec) "Test connection" button in the glucose settings, LibreLinkUp adapts by itself when Abbott asks for a newer version · **1.0.4** (20 Dec) LibreLinkUp fixed · **1.0.3** (13 Dec) HR · power · glucose panel redesigned, "HR +N at same power" warning ·
**1.0.2** (12 Dec) Eat, On board, HR · power · glucose, Summary and Companion panels, interval and streak alerts, glucose in the FIT file, and the 1.0.1 fixes · **1.0.0** (7 Dec) first release.
Full notes in [Releases](https://github.com/pablomuelascc/glucose-dash/releases).

**Garmin:** Glucose Dash, Glucose Dash Food and Glucose Dash Mini are in the Connect IQ store. The Android phone app is in testing on Google Play.

**Privacy:** no account and no server of ours. Your secrets stay on the Karoo and only go to the source you chose.
The weather panel asks Open-Meteo for the forecast at your approximate position (rounded to about 100 m).

**Not a medical device.** For information only; never base treatment decisions on it.

**License:** based on [Pangu Dash](https://github.com/mschache/pangu-dash) (Apache 2.0, see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).
Only the app is published here; the Glucose Dash source code is not. The name "Glucose Dash", its icon and the @pablomuelascc brand are not licensed for use in other apps.
