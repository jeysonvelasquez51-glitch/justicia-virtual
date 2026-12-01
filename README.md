<div align="center">

<img src="marca/banner.png" alt="Justicia Virtual · LegalTools" width="100%">

<img src="marca/DM.png" width="44" title="Descargar Memoriales">&nbsp;
<img src="marca/MC.png" width="44" title="Motor Clasificador">&nbsp;
<img src="marca/OD.png" width="44" title="Organizador de Demandas">&nbsp;
<img src="marca/CE.png" width="44" title="Cargar Expediente">&nbsp;
<img src="marca/EO.png" width="44" title="Elaboración de Oficios">&nbsp;
<img src="marca/BS.png" width="44" title="Bases SQLite">

**Suite para el apoyo a la gestión documental<br>para despachos judiciales**

[**⬇ Descargar el instalador**](JusticiaVirtual-Instalador.exe) &nbsp;·&nbsp;
[Novedades](docs/novedades.md) &nbsp;·&nbsp;
[Acuerdo de licencia](LICENCIA.txt)

Windows 10 u 11 · Outlook (Microsoft 365) · versión actual **3.0.0**

</div>

<div align="center">

**Inicio** · [Características](docs/caracteristicas.md) · [Instalación](docs/instalacion.md) · [Novedades](docs/novedades.md) · [Historia](docs/historia.md) · [Seguridad](docs/seguridad.md) · [Preguntas](docs/preguntas.md)

</div>

---

## Bienvenida

Si llegó hasta aquí, probablemente la carga laboral en su despacho lo está abrumando.
Esta página le cuenta **por qué existe, qué resuelve, qué hace cada parte y cómo ha
cambiado** desde que empezó.

---

## Por qué nació

Un despacho judicial recibe cada día decenas de correos: memoriales, demandas de
reparto, respuestas de entidades, notificaciones. Cada uno hay que **abrirlo, convertirlo
a PDF, revisar a qué proceso pertenece, nombrarlo según el protocolo, subirlo al
expediente y marcarlo como tramitado**. Es trabajo necesario, pero repetitivo, lento y
fácil de equivocar cuando el volumen sube.

Justicia Virtual empezó el **27 de octubre de 2025** como un pequeño programa para convertir
los correos de Outlook en PDF ordenados. Funcionó, y de ahí fueron saliendo las demás
piezas: organizar las demandas de reparto, subir al gestor documental de la Rama (SGDE),
clasificar los memoriales, elaborar oficios y llevar la base de procesos del juzgado.
Hoy todo eso vive en **un solo programa**.

→ La historia completa y cómo ha crecido, en [Historia](docs/historia.md).

---

## Qué resuelve

| Antes | Con la suite |
|---|---|
| Abrir cada correo y guardar a mano el cuerpo y los adjuntos | Los correos se convierten solos en **un memorial PDF** con cuerpo, adjuntos y documentos de los portales, en orden |
| Descargar uno por uno lo que llega por enlaces (4-72, RPost, E-entrega, Drive…) | La suite **entra a los portales** y baja los documentos |
| Leer el memorial para saber de qué proceso es y cómo se llama | Se **propone la categoría, el proceso y el nombre** según el protocolo; usted revisa lo dudoso |
| Armar a mano el expediente de cada demanda de reparto | Cada correo de reparto se vuelve **un expediente con cuadernos y documentos numerados** |
| Subir archivo por archivo al SGDE o a SharePoint | Se **sube todo de una vez** y se marca en Outlook lo tramitado |
| Llevar en varios Excel los procesos, tutelas y estados | Una **base del juzgado** que se mantiene sola y se consulta desde cualquier equipo del despacho |
| Responder una y otra vez «¿cuál es el radicado?», «¿me envía el enlace?» | Las **respuestas de rutina** quedan listas, y solo sale lo que es seguro |

---

## Cómo trabaja un día con la suite

```mermaid
flowchart LR
    A["📧 Correo del juzgado"] --> DM["DM<br>Descargar Memoriales"]
    DM --> MC["MC<br>Motor Clasificador"]
    MC --> CE["CE<br>Cargar Expediente"]
    CE --> X["📁 Expediente<br>SGDE o SharePoint"]
    R["📨 Correos de reparto"] --> OD["OD<br>Organizador de Demandas"]
    OD --> CE
    X --> BS["BS<br>Base del juzgado"]
    BS --> V["🔎 Visor de procesos"]
```

Con la suite abierta, el **vigía del correo** hace este recorrido solo con cada correo que
llega. Lo que no tiene claro se lo pregunta a usted, con el motivo, y lo urgente (una
tutela nueva, por ejemplo) puede avisarle al celular.

---

## Los módulos

| | Módulo | Qué hace |
|---|---|---|
| <img src="marca/DM.png" width="40"> | **Descargar Memoriales** | Baja los correos de Outlook y los convierte en memoriales PDF: el cuerpo, los adjuntos y los documentos de los portales, unificados y en orden. Convierte también audio y video. |
| <img src="marca/MC.png" width="40"> | **Motor Clasificador** | Lee cada memorial, propone su categoría y sus datos, lo ubica en su proceso y lo nombra según el protocolo. Prepara las respuestas (radicado, enlace del expediente, autos), remite lo que es de otro despacho y deja la constancia. |
| <img src="marca/OD.png" width="40"> | **Organizador de Demandas** | Convierte los correos de reparto en el expediente: un PDF por demanda, cuadernos ordenados y el radicado aplicado desde el acta de reparto. |
| <img src="marca/CE.png" width="40"> | **Cargar Expediente** | Sube los memoriales y las demandas al expediente del SGDE o a su carpeta de SharePoint / OneDrive, y marca en Outlook lo ya tramitado. |
| <img src="marca/EO.png" width="40"> | **Elaboración de Oficios** | Elabora los oficios del juzgado con su consecutivo compartido. |
| <img src="marca/BS.png" width="40"> | **Bases SQLite** | Arma y mantiene la base de procesos, tutelas e incidentes del juzgado a partir de sus libros, los expedientes, los estados publicados y las consultas de la Rama. Lo que no se resuelve por regla queda en «Por decidir». |

Y aparte, el **Visor de procesos**: cada integrante del despacho consulta la base del
juzgado (procesos, partes, actuaciones, estados, memoriales y oficios) desde su equipo,
con la foto diaria que publica BS. Se instala con su propio instalador.

Cada equipo abre los módulos que trae su licencia:

- **Paquete básico:** DM, OD y CE.
- **Expansión:** MC y BS (requiere el básico).
- **EO:** se contrata aparte.

→ Todo lo que hace cada módulo, en [Características](docs/caracteristicas.md).

---

## Capturas

> Los datos del juzgado (radicados, nombres, correos y cuentas) aparecen difuminados.

| | |
|---|---|
| ![Descargar Memoriales](capturas/02_dm.png) | ![Motor Clasificador](capturas/03_mc.png) |
| Descargar Memoriales | Motor Clasificador |
| ![Organizador de Demandas](capturas/04_od.png) | ![Cargar Expediente](capturas/05_ce.png) |
| Organizador de Demandas | Cargar Expediente |
| ![Elaboración de Oficios](capturas/06_eo.png) | ![Visor de procesos: ficha del proceso](capturas/10_visor_ficha.png) |
| Elaboración de Oficios | Visor de procesos: lista y ficha del proceso |
| ![Visor de procesos: estados](capturas/11_visor_estados.png) | |
| Visor de procesos: estados publicados | |

---

## Siga leyendo

| | |
|---|---|
| **[Características](docs/caracteristicas.md)** | Todo lo que hace la suite, módulo por módulo |
| **[Instalación](docs/instalacion.md)** | Requisitos, instalar, la licencia, la configuración inicial y las actualizaciones |
| **[Novedades](docs/novedades.md)** | Lo nuevo de cada versión |
| **[Historia](docs/historia.md)** | Por qué nació la suite y cómo ha crecido |
| **[Seguridad y datos](docs/seguridad.md)** | Dónde quedan los datos, las cuentas y las firmas |
| **[Preguntas frecuentes](docs/preguntas.md)** | El SGDE caído, otro equipo, la inteligencia artificial… |

---

<div align="center">

<img src="marca/emblema.png" width="72" alt="Emblema de Justicia Virtual">

© 2026 Jeyson Velásquez · Todos los derechos reservados.

</div>
