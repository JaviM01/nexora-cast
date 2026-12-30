<img src="icono.png" width="96" alt="Nexora Cast logo">

# Nexora Cast

**English** | [Español](#español)

See and hear your iPhone on your Windows PC, live and without cables. It uses the iPhone's own Screen Mirroring, so there's nothing to install on the phone.

**[Download nexora-cast-setup.exe](https://github.com/JaviM01/nexora-cast/releases/latest/download/nexora-cast-setup.exe)** (about 3 MB, for 64-bit Windows 10 and 11)

![Nexora Cast waiting for an iPhone](app-en.png)

- **Made for low delay:** your graphics card decodes the video, and late frames are skipped instead of piling up.
- **With sound:** it plays on your PC, or you can turn it off there.
- **Fits your phone:** the window takes its shape and turns when you turn it. Full screen with F11 or a double click.
- **Always on top**, if you want to keep it in view while you do something else.
- **Private:** the picture goes from your iPhone to your PC over your own network. No cloud, no account.
- **Nothing runs in the background:** close the window and it's gone.
- English and Spanish. Updates itself. Written in Rust, with no browser inside.

### How to use it

1. Connect your iPhone to the same network as your PC.
2. Open Control Center and tap **Screen Mirroring**.
3. Choose **Nexora Cast**.

The first time, Windows may ask about the firewall: allow access, or the iPhone won't find it.

### Good to know

- It only shows the screen: you can't control the iPhone from the PC.
- Some apps don't allow their protected videos to be mirrored, such as streaming services.
- The delay depends mostly on your Wi-Fi. 5 GHz, close to the router, works best.
- While it's open, anyone on your network can choose it. Close it when you're not using it.
- It's a new app and has been tested on one iPhone and one PC.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No telemetry and no account. It only connects to GitHub to check for a new version, once a day at most.

### Licenses and source code

Nexora Cast itself is free to use, but it is not open source. It includes parts that are, and their code is in [open-source.zip](https://github.com/JaviM01/nexora-cast/releases/latest/download/open-source.zip):

- **nexora-cast-fairplay**, a separate helper program: GNU GPL 3 or later, with files from [shairplay](https://github.com/metaneutrons/shairplay-rust) (LGPL 3 or later).
- **Third-Party Modified Version of the Fraunhofer FDK AAC Codec Library for Android**, under its own license.

You can read every license in the app, under **Licenses**.

Nexora is not affiliated with Apple. iPhone and AirPlay are trademarks of Apple Inc.

---

## Español

Mira y escucha tu iPhone en tu PC con Windows, en directo y sin cables. Usa la función Duplicar pantalla del propio iPhone, así que en el móvil no hay que instalar nada.

**[Descargar nexora-cast-setup.exe](https://github.com/JaviM01/nexora-cast/releases/latest/download/nexora-cast-setup.exe)** (unos 3 MB, para Windows 10 y 11 de 64 bits)

![Nexora Cast esperando a un iPhone](app-es.png)

- **Pensada para tener poco retraso:** la tarjeta gráfica descodifica el vídeo, y si una imagen llega tarde se salta en vez de acumularse.
- **Con sonido:** se oye en el PC, o puedes quitarlo ahí.
- **Con la forma de tu móvil:** la ventana se adapta y gira cuando lo giras. Pantalla completa con F11 o doble clic.
- **Siempre visible**, si quieres tenerla a la vista mientras haces otra cosa.
- **Privada:** la imagen va del iPhone al PC por tu propia red. Sin nube y sin cuentas.
- **No deja nada en segundo plano:** al cerrar la ventana, se acaba.
- En español y en inglés. Se actualiza sola. Escrita en Rust, sin navegador dentro.

### Cómo se usa

1. Conecta el iPhone a la misma red que el PC.
2. Abre el Centro de control y pulsa **Duplicar pantalla**.
3. Elige **Nexora Cast**.

La primera vez, Windows puede preguntar por el firewall: permite el acceso o el iPhone no la encontrará.

### Conviene saber

- Solo enseña la pantalla: no se puede manejar el iPhone desde el PC.
- Algunas aplicaciones no dejan duplicar sus vídeos protegidos, como las de series y películas.
- El retraso depende sobre todo de tu wifi. Lo mejor es la de 5 GHz y cerca del router.
- Mientras está abierta, cualquiera de tu red puede elegirla. Ciérrala cuando no la uses.
- Es una aplicación nueva y se ha probado con un iPhone y un PC.

### Si Windows muestra un aviso al instalar

Puede salir «Windows protegió su PC», porque la aplicación no tiene un certificado de pago. Pulsa **Más información** y luego **Ejecutar de todas formas**.

### Qué datos envía

Ni telemetría ni cuentas. Solo se conecta a GitHub para mirar si hay versión nueva, como mucho una vez al día.

### Licencias y código

Nexora Cast es gratis, pero no es de código abierto. Lleva piezas que sí lo son, y su código está en [open-source.zip](https://github.com/JaviM01/nexora-cast/releases/latest/download/open-source.zip):

- **nexora-cast-fairplay**, un programa auxiliar aparte: GNU GPL 3 o posterior, con archivos de [shairplay](https://github.com/metaneutrons/shairplay-rust) (LGPL 3 o posterior).
- **Third-Party Modified Version of the Fraunhofer FDK AAC Codec Library for Android**, con su propia licencia.

Todas las licencias se pueden leer en la aplicación, en **Licencias**.

Nexora no tiene relación con Apple. iPhone y AirPlay son marcas de Apple Inc.
