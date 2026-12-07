# Referencia común

Publicación de la **referencia común** de Justicia Virtual (RUES compacto de datos abiertos de Confecámaras
—datos.gov.co c82u-588k, CC BY-SA 4.0—, frecuencias de nombres, directorio de despachos **cifrado** y lista de
entidades con NIT; de personas naturales solo las que tienen correo asociado).

| Archivo | Qué es |
|---|---|
| `version.json` | Manifiesto **firmado** (Ed25519): serie, base completa vigente y cadena de deltas, con SHA-256 y tamaño |

La base completa y cada delta van como **adjuntos de las releases** `referencia-<fecha>`. La suite consulta
`version.json`, comprueba la firma con la clave pública que lleva dentro y baja la completa una sola vez; después
solo los deltas, verificando cada uno. Un archivo alterado no supera la verificación y no se usa.
