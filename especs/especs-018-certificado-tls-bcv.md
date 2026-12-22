# Spec 018 — Conexión TLS confiable al BCV en Railway

| | |
|---|---|
| **Estado** | Implementada; pendiente de verificar en Railway |
| **Depende de** | Spec 005 (tasas BCV) y spec 012 (despliegue) |

## 1. Objetivo

Restablecer la lectura directa de las tasas oficiales del BCV desde el backend
desplegado en Railway, manteniendo la validación HTTPS del certificado.

Actualmente, Railway falla al consultar `https://www.bcv.org.ve/` con
`SSLCertVerificationError: unable to get local issuer certificate`. La API
continúa respondiendo con la última tasa guardada y la marca como `outdated`.

La cadena validada por Windows identifica al emisor del certificado del BCV
como `Sectigo Public Server Authentication CA OV R36`; el certificado añadido
al lector era `CA DV R36`. La raíz `Sectigo Public Server Authentication Root
R46` sí está en el bundle actual de certifi. La misma descarga con el lector
falla en Python local, mientras que las fuentes de tasas alternativas funcionan.

## 2. Alcance

- Corregir la confianza de la cadena de certificados usada por el lector del
  BCV en el entorno Linux de Railway.
- Mantener como fuente primaria la página oficial del BCV y conservar su
  validación TLS.
- Actualizar la documentación de despliegue si cambia el manejo de
  certificados.
- Añadir pruebas que comprueben la configuración del lector sin conectarse a
  internet.

## 3. Fuera de alcance

- Desactivar la verificación TLS o aceptar certificados inválidos.
- Cambiar la fuente oficial por DolarAPI u otra fuente no oficial.
- Cambiar conversiones, tasas guardadas, permisos, datos de familias o el
  comportamiento de fechas de la spec 005.
- Añadir tareas programadas.

## 4. Criterios de aceptación

1. El lector puede descargar y parsear la página actual del BCV en Railway sin
   error de certificado.
2. La conexión sigue verificando la identidad y la cadena TLS; no usa
   `verify=False` ni mecanismos equivalentes.
3. `python manage.py fetch_bcv_rates` guarda las tasas USD y EUR con la Fecha
   Valor devuelta por el BCV y termina correctamente cuando la fuente responde.
4. `GET /api/rates/current/` deja de responder `outdated` por un fallo TLS una
   vez que la tasa correspondiente a la fecha actual está guardada.
5. Si vuelve a fallar la conexión, se conserva el comportamiento existente:
   se registra el error y se sirve la última tasa disponible como `outdated`.
6. Las pruebas automatizadas no llaman a internet y cubren la configuración de
   confianza TLS y el manejo de un error de certificado.
7. El despliegue no elimina ni modifica movimientos u otros datos de las
   familias.

## 5. Plan de implementación propuesto

1. Verificar el certificado intermedio incluido actualmente y comparar la
   cadena que presenta el BCV con la confianza disponible en el runtime Linux.
2. Ajustar el lector para que confíe en la cadena válida en Railway, siguiendo
   las capacidades existentes del proyecto y sin relajar la validación TLS.
3. Añadir pruebas unitarias enfocadas en la configuración del certificado y
   en el error de validación.
4. Actualizar la documentación de despliegue relacionada con los certificados.
5. Ejecutar las pruebas específicas de `rates` y verificar el comando de
   actualización en el despliegue de Railway.

## 6. Aprobación

Spec y plan aprobados por el usuario el 21 de diciembre de 2026.

## 7. Implementación y verificación

- Se reemplazó el intermedio DV R36 por OV R36, que coincide con el emisor
  actual del certificado del BCV. La validación TLS sigue activa.
- `rates.tests.BcvPageTests`: 3 pruebas pasaron.
- Una consulta real desde el lector Python recibió HTTP 200 y parseó la Fecha
  Valor 2026-12-22, USD 948.46380000 y EUR 1015.20719760.
- La suite completa `rates.tests` no pudo iniciar porque PostgreSQL local no
  respondió. No se modificaron datos de producción.
- Falta desplegar estos cambios en Railway y confirmar `fetch_bcv_rates` allí.
