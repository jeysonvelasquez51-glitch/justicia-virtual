# Visor de procesos

Publicación de las actualizaciones del **Visor de procesos** (Justicia Virtual · LegalTools).

## Qué hay aquí

Esta carpeta **no contiene código**. Solo:

| Archivo | Qué es |
|---|---|
| `version.json` | Versión publicada, firma y enlace de descarga del instalador |

El instalador va como **adjunto de cada release**, no en el repositorio.

## Cómo se actualiza el visor

El visor consulta `version.json` una vez al día. Si hay una versión más nueva, **avisa y
pregunta**: nada se instala sin que el usuario lo acepte.

Al aceptar, descarga el instalador y comprueba su **firma Ed25519** contra la clave pública
que el visor ya lleva dentro. Un archivo alterado —o subido por cualquiera que no tenga la
clave privada— no supera esa verificación y no se ejecuta.

## Descargar a mano

Las versiones están en las [Releases](../../../releases) que empiezan por `visor-v`. Para entrar al visor hace falta la
invitación (`.jvv`) que entrega el juzgado.
