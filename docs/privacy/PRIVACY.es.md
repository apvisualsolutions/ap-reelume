# Política de privacidad de AP Reelume

[English version](PRIVACY.en.md)

Versión en vigor desde el 27 de diciembre de 2026.

**En resumen**

- AP Reelume no envía tus vídeos a nadie, y no envía a quien la publica tu lista de vídeos ni lo que ves.
- No necesita cuenta y no tiene publicidad ni telemetría propia. Solo se conecta a internet si activas o pides algo que lo
  necesita.
- Si activas la identificación de títulos, el título de tus vídeos, sacado del nombre del archivo, se envía a TMDB, un
  servicio de Estados Unidos. Viene desactivada.
- Si la instalas desde Microsoft Store, Microsoft da a quien la publica estadísticas, informes de fallos y las reseñas que
  publiques.

Esta política se aplica a las versiones oficiales de AP Reelume: las de Microsoft Store y las del [repositorio del
editor en GitHub](https://github.com/apvisualsolutions/ap-reelume). No cubre copias modificadas o distribuidas por
otros, ni los servicios de terceros que se citan aquí. Informa de cómo se tratan los datos y no cambia la licencia de
uso ni los derechos que te da la ley.

## Quién publica AP Reelume y cómo contactar

AP Reelume la publica Carlos Armando Puche Martín, que trabaja con el nombre comercial AP Smart Code Solutions (España).
Ese nombre no es una sociedad. En este texto lo llamamos «el editor»; es también el Titular que nombra la licencia.

Contacto de privacidad: smartcode@apsolutions.company

El editor es el responsable del tratamiento de los datos personales que recibe: los mensajes que le envías y los que le
facilita Microsoft Store. La aplicación no le envía los datos que guarda en tu equipo.

## Qué se guarda en tu equipo

La aplicación guarda sus datos en una carpeta de tu equipo. En la edición de Microsoft Store es la carpeta `AP Reelume` de
tu carpeta de usuario (`%USERPROFILE%\AP Reelume`); en la descargada de GitHub, `%LOCALAPPDATA%\APSolutions\LocalMedia`. Se puede elegir otra con la variable de entorno de Windows
`AP_LOCALMEDIA_DATA_ROOT`. Contiene:

- el catálogo de tu biblioteca, con las carpetas y los nombres de tus archivos;
- lo que has visto y por dónde ibas, tus favoritos y tus valoraciones;
- tus ajustes y los permisos que hayas dado;
- las imágenes que elijas, las descargadas de TMDB y capturas que la aplicación saca de tus propios vídeos;
- los datos de TMDB de tus títulos y las copias de seguridad;
- si los usas, el informe de diagnóstico y las actualizaciones descargadas.

Fuera de esa carpeta, la aplicación puede dejar fragmentos temporales de sonido en `%TEMP%\ApSolutions.LocalMedia`, que
borra al terminar o, si se cerró de golpe, la próxima vez que se abre, y, si lo activas, el inicio con Windows. Además, el
motor de reproducción puede guardar copias de las carátulas incrustadas en tus vídeos en `%APPDATA%\vlc\art`, una carpeta
que también usa el reproductor VLC. En la edición de Microsoft Store, Windows puede guardar esas carátulas en la carpeta
privada que reserva para la aplicación, que se borra al desinstalarla.

La aplicación no da al editor acceso a esos datos. Solo salen de tu equipo en los casos que explica esta política, o si
los llevas tú a otro sitio: por ejemplo, al exportar una copia o usar una carpeta sincronizada.

**Cómo se protegen.** Los protegen los permisos de Windows y, si lo tienes activado, el cifrado de tu disco; la aplicación
no añade un cifrado propio. Las conexiones de la aplicación con TMDB y GitHub van cifradas (HTTPS).

**Copias de seguridad.** Incluyen las rutas de tus carpetas y tu historial, así que guárdalas en un sitio seguro. De las
que creas con «Crear una copia ahora», la aplicación conserva las cinco últimas. Además, hace una copia automática antes de
actualizar su base de datos o de restaurar otra: cada vez que se abre correctamente, conserva como mucho las tres últimas de
cada tipo y borra las que tengan 180 días. Mientras tu biblioteca no tenga ninguna carpeta añadida, no borra ninguna.

**Cómo borrarlos.** Desinstalar la aplicación no los borra. Para eliminarlos, desactiva el inicio con Windows si lo
activaste, cierra la aplicación y borra esa carpeta. Antes, comprueba que no guardas en ella nada más y saca las copias que
quieras conservar: no se puede deshacer. Para borrarlo todo, borra también lo que quede en `%APPDATA%\vlc\art`; si usas
VLC, ahí hay además carátulas suyas. Las copias guardadas en otro sitio se borran aparte.

## Qué puede salir de tu equipo

La aplicación solo se conecta a internet para lo siguiente. En una instalación nueva, nada de ello ocurre hasta que
lo activas o lo pides. Tu elección se conserva si reinstalas la aplicación, y al restaurar una copia de seguridad
se recuperan los ajustes que tenía esa copia. Las direcciones exactas están al final.

### Identificar títulos con TMDB

TMDB (The Movie Database) es una base de datos de películas y series en internet. Para usarla necesitas una cuenta suya y un
token, que es una clave personal que te da TMDB. Si pones tu token y activas «Identificar títulos con TMDB», la aplicación
pide directamente a TMDB los datos y las imágenes de tus títulos. Lo hace al analizar tus carpetas, también en los análisis
automáticos, y cuando pides identificar, buscar o actualizar un título, o ver sus otras portadas. Si además activas
«Actualizar solo las fichas más antiguas», también al abrir la aplicación. TMDB recibe:

- el título deducido del nombre del archivo, o el texto que escribas al buscar;
- el año, si se conoce, el idioma y el identificador del título;
- tu token, con el que puede relacionar las consultas con tu cuenta;
- tu dirección IP, el número que identifica tu conexión a internet.

**El título puede ser el nombre completo del archivo, sin la extensión.** Si un vídeo se llama «Boda de Ana.mp4», se puede
enviar «Boda de Ana». Si el nombre de algún vídeo lleva datos tuyos o de otras personas que no quieras enviar, no actives
esta función.

**Nunca se envían los vídeos, las rutas de tus carpetas ni tu historial.**

El token lo pones tú en la variable de entorno de Windows `AP_LOCALMEDIA_TMDB_TOKEN`. La aplicación lo lee de ahí y no lo
guarda en sus datos ni en sus copias; para quitarlo, borra esa variable.

**Tu consentimiento.** Solo se consulta a TMDB con tu consentimiento, que das al activar la función. Puedes retirarlo cuando
quieras en **Ajustes › Privacidad y diagnósticos**: no se harán más consultas, salvo la que ya esté en curso, y eso no afecta
a las ya hechas. Si la aplicación te avisa de que no ha podido guardar el cambio, repítelo la próxima vez que la abras.

**Qué hace TMDB con esos datos.** Los trata por su cuenta, según su [política de
privacidad](https://www.themoviedb.org/privacy-policy), que le permite usarlos también para fines propios. Los recibe en
Estados Unidos, y el editor no puede asegurarte que ese envío esté cubierto por una decisión de adecuación de la Comisión
Europea ni por otras garantías del RGPD: puede que allí tus datos y tus derechos estén menos protegidos que en la Unión
Europea. Al activar la función, aceptas el envío en esas condiciones.

**Cuánto se guardan en tu equipo.** La aplicación borra los datos y las imágenes de TMDB cuando tienen más de 180 días. Lo
hace al abrirse o, si está ocupada, en cuanto deja de estarlo. Conserva los títulos, el año, los identificadores de TMDB y
los datos que hayas escrito, cambiado o bloqueado tú. Una copia de seguridad guarda lo que había al hacerla.

### Buscar actualizaciones

- **Edición de Microsoft Store:** las actualizaciones llegan por Microsoft Store. La aplicación no las busca.
- **Edición descargada de GitHub:** si pulsas «Comprobar ahora» o activas la comprobación automática, la aplicación
  consulta GitHub, y descarga la versión nueva solo si lo confirmas. Solo se hace con tu permiso, y puedes desactivar la
  comprobación automática cuando quieras en **Ajustes › Actualizaciones**. GitHub (GitHub, Inc., en Estados Unidos, o
  GitHub B.V., en los Países Bajos) recibe tu dirección IP y el nombre y la versión de la aplicación, y los trata según su
  [declaración de privacidad](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Enlaces que se abren en tu navegador

Algunos botones abren en tu navegador una página de YouTube, GitHub o Microsoft, solo cuando los pulsas. Allí se aplica la
política de privacidad de cada uno.

## Si la instalas desde Microsoft Store

Microsoft trata tus datos por su cuenta, según su [declaración de
privacidad](https://www.microsoft.com/es-es/privacy/privacystatement). Facilita al editor:

- estadísticas de instalación y de uso (por ejemplo, por país, grupo de edad y género);
- las reseñas que publiques, con tu nombre visible, tu país y la versión que usas;
- informes técnicos de fallos, con la fecha, la versión de la aplicación y de Windows, el modelo del equipo y datos del
  error. En las versiones de prueba de Windows (Insider), un informe puede incluir parte de la memoria de la aplicación y,
  en ella, algún título o ruta.

El editor usa esos datos para corregir y mejorar la aplicación y para responder a las reseñas, por su interés legítimo en
que funcione bien y en atender a quien la usa. No usa las estadísticas ni los informes de fallos para identificarte. Los
consulta en la herramienta de Microsoft, que decide cuánto tiempo los muestra. Si guarda una copia, borra los datos
personales que contenga en 30 días como máximo. Lo que Windows envía a Microsoft se controla en la configuración de
privacidad de Windows.

## Informes de diagnóstico

Están desactivados en una instalación nueva. Si los activas, puedes pedir un informe, leerlo en pantalla y guardarlo
en tu equipo. La aplicación no lo envía a nadie. Si los desactivas, borra el informe que hubiera guardado.

## Si escribes al editor

Si envías un correo, el editor trata tu dirección y lo que cuentes para responderte, atender tu petición y, si avisas de un
fallo o propones algo, corregir o mejorar la aplicación. La base es su interés legítimo en atender a quien le escribe y en
mantener la aplicación o, si ejerces un derecho, el cumplimiento de una obligación legal. No estás obligado a dar ningún
dato, pero sin una dirección no podrá contestarte.

El editor borra el mensaje, como tarde, un año después de la última respuesta. A partir de ahí solo puede conservarlo
bloqueado, sin usarlo, durante tres años como máximo, por si hubiera que responder de alguna reclamación; después lo elimina.

Los mensajes los aloja, por encargo del editor, su proveedor de correo, que guarda los buzones y sus copias en la Unión
Europea (hoy, en Francia y Alemania). Las empresas que ese proveedor usa para prestar el servicio podrían tratar datos fuera
del Espacio Económico Europeo; en ese caso se aplican las cláusulas contractuales tipo de la Comisión Europea, y puedes pedir
una copia al correo de contacto. Un mensaje borrado puede tardar algo más en desaparecer de las copias del proveedor.

Si escribes en GitHub, tu mensaje puede ser público. El editor lo usa para lo mismo y con la misma base que un correo, y
sigue allí mientras no se borre: puedes pedirle que lo retire. GitHub lo trata, además, según sus propias normas.

No envíes contraseñas, tokens ni archivos personales. El editor no te los pedirá por correo.

## Tus derechos

Se aplican el Reglamento General de Protección de Datos de la Unión Europea (RGPD) y la Ley Orgánica 3/2018. El editor no
toma decisiones automatizadas sobre ti ni elabora perfiles.

Puedes pedir al editor una copia de los datos personales tuyos que trate (acceso), que los corrija (rectificación), que los
borre (supresión), que deje de usarlos mientras se resuelve una duda (limitación) y, cuando la ley lo prevea, que te los dé
para llevarlos a otro sitio (portabilidad). Basta con escribir al correo de contacto, y es gratis. Los datos que la
aplicación guarda en tu equipo los controlas tú.

**Derecho de oposición.** Puedes oponerte en cualquier momento, por motivos relacionados con tu situación, a que el editor
trate tus datos por su interés legítimo: los de tus mensajes y los que le facilita Microsoft.

En cualquier momento puedes reclamar ante la [Agencia Española de Protección de Datos](https://www.aepd.es) o ante la
autoridad de protección de datos de tu país.

## Menores

La aplicación no está dirigida específicamente a menores y no pide a nadie que se registre. Si tienes menos de 14 años (16
en algunos países), la identificación con TMDB solo puede activarla tu padre, tu madre o tu tutor. TMDB tiene además sus
propias condiciones de edad.

## Cambios en esta política

Si cambia lo que hace la aplicación con los datos, este texto y su fecha se actualizarán antes de distribuir la
versión que incluya el cambio. Si el cambio necesita tu consentimiento, la aplicación te lo pedirá.

## Detalle técnico: direcciones que usa la aplicación

| Destino | Cuándo | Para qué |
|---|---|---|
| `api.themoviedb.org` | Solo con «Identificar títulos con TMDB» activado y un token | Obtener los datos de un título |
| `image.tmdb.org` | Solo con «Identificar títulos con TMDB» activado | Descargar sus imágenes |
| `api.github.com` | Solo en la edición de GitHub, al comprobar si hay una versión nueva | Preguntar por la versión |
| `github.com` | Solo en la edición de GitHub, al descargar una versión que has confirmado | Descargar el paquete |
| `objects.githubusercontent.com` | Solo durante esa misma descarga | Almacenamiento de GitHub |
| `*.githubusercontent.com` | Solo durante esa misma descarga | Almacenamiento de GitHub |
| `www.youtube.com` | Lo abre tu navegador, al pulsar «Ver tráiler» | Ver el tráiler |
| `github.com` | Lo abre tu navegador, al pulsar «Leer la política de privacidad» | Leer esta política |
| `apps.microsoft.com` | Lo abre tu navegador, al pulsar el botón de las Extensiones de vídeo HEVC de Microsoft | Instalar el decodificador |
| `support.microsoft.com` | Lo abre tu navegador, al pulsar el botón del Media Feature Pack | Leer cómo instalarlo |
