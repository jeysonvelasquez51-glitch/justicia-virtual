[Inicio](../README.md) · **Características** · [Instalación](instalacion.md) · [Novedades](novedades.md) · [Historia](historia.md) · [Seguridad](seguridad.md) · [Preguntas](preguntas.md)

---

# Características

Todo lo que hace la suite, módulo por módulo. Si busca solo una idea general, la
[página de inicio](../README.md) la da en un minuto.

**En esta página:** [La suite en general](#la-suite-en-general) ·
[DM](#dm--descargar-memoriales) · [MC](#mc--motor-clasificador) ·
[OD](#od--organizador-de-demandas) · [CE](#ce--cargar-expediente) ·
[EO](#eo--elaboración-de-oficios) · [BS](#bs--bases-sqlite) ·
[Vigía del correo](#vigía-del-correo) · [Visor de procesos](#visor-de-procesos)

---

## La suite en general

- **Un solo programa** con seis módulos; cada equipo abre los que trae su licencia.
- **Cuentas del equipo:** se entra con el usuario del SGDE. La primera persona es la
  administradora: da de alta a las demás y decide qué módulos usa cada una.
- **Varios juzgados en un equipo:** correo, cuenta del SGDE, sesión de Microsoft, flujos y
  marcado se guardan por juzgado, sin mezclarse.
- **Datos del despacho en un solo lugar:** dirección, teléfono, juez y correos se escriben
  una vez y los usan todos los módulos.
- **Sin conexión cuando el SGDE falla:** entra con la última contraseña válida y reintenta
  sola cada minuto.
- **Modo ligero** para equipos con poca memoria, y **modo claro u oscuro**.
- **Directorio de despachos** de la Rama incluido, que se actualiza solo.
- **Actualizaciones** que avisan y preguntan antes de instalar.

---

## <img src="../marca/DM.png" width="32" align="top"> DM · Descargar Memoriales

- Baja los correos de Outlook de la carpeta que elija, con o sin subcarpetas.
- Convierte cada correo en **un memorial PDF**: el cuerpo, los adjuntos y los documentos
  enlazados, unificados y en el orden del correo.
- **Portales de notificación:** entra a 4-72, RPost, E-entrega, Zendesk, Google Drive,
  GoAnywhere y otros, y baja lo que traen.
- Abre comprimidos (ZIP, RAR) y convierte documentos de Office.
- **OCR** a las páginas escaneadas, para que se pueda buscar su texto.
- Quita páginas repetidas, endereza y lleva todo a tamaño A4, y **comprime** el resultado.
- Convierte **audio y video** a MP3 y MP4.
- Si se interrumpe, **reanuda** donde iba. Al terminar entrega un **reporte en Excel**.

## <img src="../marca/MC.png" width="32" align="top"> MC · Motor Clasificador

- Lee cada memorial y **propone su categoría y sus datos** con la IA del despacho
  (Copilot de Microsoft 365).
- **Ubica el proceso** con la base del juzgado y **nombra** el archivo según el protocolo.
- Prepara las **respuestas de rutina** (radicado, enlace del expediente, autos), **remite**
  lo que es de otro despacho y deja la **constancia**.
- Los anexos viajan con su memorial; una tutela en contra va a su propio cuaderno.
- **Enviar sin revisar** solo despacha lo seguro; lo dudoso queda en borrador.
- Con **Normalizar expediente**, ordena el expediente antes de subirlo.

## <img src="../marca/OD.png" width="32" align="top"> OD · Organizador de Demandas

- Convierte cada correo de reparto en **un expediente**: un PDF por demanda, cuadernos
  ordenados y documentos numerados.
- Aplica el **radicado** desde el acta de reparto.
- Trabaja también desde un repositorio de expedientes ya descargados.
- Entrega un reporte y reanuda si se interrumpe.

## <img src="../marca/CE.png" width="32" align="top"> CE · Cargar Expediente

- Sube memoriales y demandas al **expediente del SGDE**, o a su carpeta de
  **SharePoint / OneDrive** si el expediente no está en el SGDE.
- Reconoce lo que ya está subido y continúa la numeración.
- **Marca en Outlook** lo tramitado y puede mover el correo de carpeta.
- Sube la estructura completa de una demanda nueva (cuadernos y documentos).

## <img src="../marca/EO.png" width="32" align="top"> EO · Elaboración de Oficios

- Elabora los oficios del juzgado con un **consecutivo compartido** por todo el despacho.
- Entrega en Word o en PDF, con los datos del despacho ya puestos.
- Despachos comisorios con su propio consecutivo.

## <img src="../marca/BS.png" width="32" align="top"> BS · Bases SQLite

- Arma **la base de procesos, tutelas e incidentes** del juzgado con sus libros de Excel,
  su carpeta de expedientes, los estados publicados y las consultas de la Rama.
- Lo que no se resuelve por regla queda en **«Por decidir»**, con el libro, la hoja y la
  fila donde mirarlo.
- Saca la **foto diaria** que consulta el Visor de procesos.
- Puede exportar la base a una lista de **SharePoint**.

## Vigía del correo

- Con la suite abierta, cada correo nuevo recorre **DM → MC → CE** solo.
- Lo dudoso se le **pregunta** al usuario, con el motivo.
- Lo urgente (una tutela nueva, por ejemplo) puede **avisar al celular** con la app ntfy,
  que se suscribe con un código QR.
- Entrega **un informe por día**, o cuando se lo pida.

## Visor de procesos

- Programa aparte, con su propio instalador, para **cada integrante del despacho**.
- Consulta procesos, partes, actuaciones, estados, memoriales y oficios.
- Se entra con la **invitación** del administrador y el usuario del SGDE.
- La base viaja **cifrada** en la carpeta compartida del juzgado.
