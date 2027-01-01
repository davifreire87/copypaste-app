🌐 <a href="README.md">English</a> · <a href="README.pt-BR.md">Português</a> · **Español**

<p align="center">
  <a href="https://davifreire87.github.io/copypaste-app/?lang=es"><img src="arte/capa.svg" alt="Dibujo en 8 bits: textos, fotos y archivos saltan de un Mac a un equipo con Windows, y de Windows al Mac" width="100%"></a>
</p>

<h1 align="center">Copia en uno. Pega en el otro.</h1>

<p align="center"><b>Comparte lo que copias entre tus equipos, con sistemas iguales o diferentes.</b><br>Textos, imágenes y archivos van directo de uno a otro, con criptografía poscuántica.</p>

<p align="center">
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe"><b>⬇ Descargar para Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste-mac.tar.gz"><b>⬇ Descargar para Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://davifreire87.github.io/copypaste-app/?lang=es">Ver la página</a>
</p>

## Cómo funciona

<img src="arte/passos.es.svg" alt="Tres pasos: abrirlo en los dos equipos, escribir el código la primera vez, copiar y pegar" width="100%">

1. **Ábrelo en los dos.** Solo aparece un icono, cerca del reloj en Windows y en la parte superior de la pantalla en el Mac.
2. **Conecta una sola vez.** La primera vez, haz clic en `Mostrar código` en uno y en `Unirse a un grupo…` en el otro. Después se conectan solos, sin código.
3. **Copia y pega.** Con los atajos de siempre, en los dos sentidos, también entre dos equipos con Windows o dos Macs.

## Seguro de principio a fin

<img src="arte/seguranca.svg" alt="Un Mac y un equipo con Windows conectados directamente, con un candado en el camino" width="100%">

| | |
|---|---|
| ⚛️ **Criptografía poscuántica** | Lista para la era de los equipos cuánticos: ML-KEM-768, el estándar del NIST, sumado a X25519 en cada conexión |
| 🔒 **De extremo a extremo** | Todo sale cifrado de un equipo y solo se abre en el otro, con ChaCha20-Poly1305 y el protocolo Noise |
| 🏠 **Directo, sin servidor** | El contenido va por tu red. No pasa por internet, por la nube ni por nosotros |
| 👤 **Sin cuenta, sin registro** | Nada de correo, inicio de sesión ni datos tuyos |
| 🔢 **Un código que protege la entrada** | Vale 2 minutos, sirve una vez y se cancela después de 3 errores |
| 🗝️ **Clave guardada en la bóveda** | En el llavero del Mac y en el Administrador de credenciales de Windows |
| 🧹 **La app no guarda historial** | Los textos e imágenes nunca se graban en el disco. Los archivos pasan por una carpeta temporal, que se limpia al salir de la app |

> **Tú mandas.** ¿Vas a copiar algo que debe quedarse solo en este equipo, como una contraseña? Haz clic en `Pausar`, en el menú del icono. Nada sale hasta que reanudes.

## Todo lo que copias a diario

| Copias | Qué pasa |
|---|---|
| Textos, enlaces, recados | Llegan solos, con acentos y emojis |
| Imágenes y capturas de pantalla | Llegan solas |
| Fotos, documentos y otros archivos | Llegan solos, uno o varios a la vez |
| Archivos que suman más de 100 MB | Tú eliges el momento: haz clic en `Recibir` en el menú del icono |

## ¿Funciona en mi equipo?

| Sistema | Versión |
|---|---|
| **Windows** | Windows 10 o posterior, en [64 bits](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe) |
| **Mac** | macOS 13 Ventura o posterior, en Macs con Intel o con chip de Apple (M1 en adelante) |

## Instalar

**En Windows**

1. Descarga [copypaste.exe](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe) y ponlo en una carpeta definitiva.
2. Ábrelo y confirma los [avisos de Windows](#en-windows).
3. El icono aparece cerca del reloj. Si está detrás de la flecha **^**, arrástralo fuera de ella.

**En Mac**

1. Descarga [copypaste para Mac](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste-mac.tar.gz), abre el paquete y abre la app.
2. Confirma los [avisos del Mac](#en-mac).
3. Haz clic en `Mover`: la app va a **Aplicaciones**, y el icono aparece en la barra de menús, en la parte superior de la pantalla.

**Para conectar, la primera vez:** en un equipo, haz clic en el icono y en `Mostrar código`. En el otro, en `Unirse a un grupo…`. Cuando el menú muestre `Conectado:`, está listo.

**Siempre en la versión más nueva:** copypaste se mantiene actualizado solo, y no tienes que hacer nada. Para usarlo hace falta la versión más nueva, y la app se encarga de eso por ti.

## Los avisos de Windows y del Mac

La primera vez que abres una app descargada de internet, Windows y el Mac piden tu confirmación. Es su protección funcionando. **Confirma solo si descargaste copypaste desde esta página.**

### En Windows

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-smartscreen.es.svg" alt="Aviso azul de Windows" width="100%">
<br><b>Windows protegió su PC</b>
<br><br>Windows confirma contigo las apps nuevas que descargas de internet.
<br><br><b>Qué hacer:</b> haz clic en <b>Más información</b> y en <b>Ejecutar de todas formas</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-firewall.es.svg" alt="Pregunta del firewall" width="100%">
<br><b>El firewall pregunta si la app puede usar la red</b>
<br><br>Por la red llega lo que copias en el otro equipo.
<br><br><b>Qué hacer:</b> marca solo <b>Redes privadas</b> y haz clic en <b>Permitir</b>.
</td>
</tr>
</table>

### En Mac

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-gatekeeper.es.svg" alt="Aviso del Mac, con la flecha en Listo" width="100%">
<br><b>El Mac dice que no puede verificar la app</b>
<br><br>El Mac confirma contigo las apps que descargas de internet.
<br><br><b>Qué hacer:</b> haz clic en <b>Listo</b> (o <b>Aceptar</b>). Después, en <b>Ajustes del Sistema</b> › <b>Privacidad y seguridad</b>, haz clic en <b>Abrir igualmente</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-chaves.es.svg" alt="Petición de contraseña del llavero" width="100%">
<br><b>copypaste quiere usar el llavero</b>
<br><br>Es la bóveda del Mac, donde queda la clave de tu grupo. Quien pide la contraseña es el Mac, y la app no la ve.
<br><br><b>Qué hacer:</b> escribe la contraseña de tu usuario y haz clic en <b>Permitir siempre</b>.
</td>
</tr>
</table>

El Mac también avisa que la app se abrirá con el sistema, algo que activas y desactivas en el menú del icono. En macOS 15 o posterior, pregunta por la **red local**, que es por donde tus equipos se encuentran: haz clic en **Permitir**. Después, las versiones nuevas entran solas.

## Preguntas frecuentes

<details><summary><b>¿Tengo que escribir el código cada vez?</b></summary><br>No. Solo la primera vez. Después, los equipos se conectan solos siempre que estén en la misma red.</details>
<details><summary><b>¿Alguien en mi red puede ver lo que copio?</b></summary><br>Todo viaja cifrado, y solo los equipos que conectaste tienen la clave para abrirlo.</details>
<details><summary><b>¿Necesito internet?</b></summary><br>Para descargar la app y para que se mantenga actualizada: se conecta al menos una vez cada 24 horas de uso. Lo que copias sigue yendo directo por tu red, por Wi-Fi o cable.</details>
<details><summary><b>¿Cómo hago para que los equipos se encuentren?</b></summary><br>Deja los dos en la misma red y con copypaste abierto. En Windows, marca la red como <b>Red privada</b> y permite la app en el firewall.</details>
<details><summary><b>Cambié de equipo. ¿Y ahora?</b></summary><br>Haz clic en <code>Reiniciar grupo…</code> en el que te quedaste y conecta el equipo nuevo.</details>

---

[Todas las versiones](https://github.com/davifreire87/copypaste-app/releases) · [Licencias de las bibliotecas usadas](LICENCAS-DE-TERCEIROS.txt)

<sub>Mac es una marca de Apple Inc. Windows es una marca de Microsoft. copypaste no tiene relación con ninguna de las dos.</sub>
