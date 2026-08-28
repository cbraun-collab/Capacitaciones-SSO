# INSTRUCCIONES DE INSTALACIÓN Y USO
## App Capacitaciones SSO – SENERCOM Limitada

---

## ¿Qué es esta app?

Una aplicación web progresiva (PWA) que concentra en un solo lugar los **16 formatos de Registro de Capacitación de Seguridad y Salud Ocupacional** de SENERCOM (FOR-SSO-001 al FOR-SSO-016). Permite:

- Elegir la capacitación específica a dictar desde un listado buscable.
- Ver y marcar todos los puntos definidos a tratar para esa capacitación (basados en la normativa chilena correspondiente a cada tema).
- Registrar Obra/Faena, fecha, horario, lugar e instructor(es).
- Que cada asistente ingrese sus datos y firme en un tablet o celular.
- Generar un PDF con el registro completo y **subirlo automáticamente como respaldo** a la subcarpeta de Google Drive correspondiente al tipo de capacitación.

---

## Catálogo de capacitaciones incluidas

| Código | Capacitación | Carpeta de respaldo en Drive |
|---|---|---|
| FOR-SSO-001 | Uso y Manejo de Extintores | Uso y Manejo de Extintores |
| FOR-SSO-002 | Conducción a la Defensiva | Manejo defensivo *(ya existente)* |
| FOR-SSO-003 | Procedimientos de Trabajo Seguro | Procedimientos de Trabajo Seguro |
| FOR-SSO-004 | Procedimiento Trabajo en Altura | Procedimiento Trabajo en Altura |
| FOR-SSO-005 | Procedimiento Uso y Manejo de EPP | Procedimiento Uso y Manejo de EPP |
| FOR-SSO-006 | Procedimiento Riesgos Críticos | Procedimiento Riesgos Criticos |
| FOR-SSO-007 | Matriz de Riesgos (IPER) | Matriz de Riesgos |
| FOR-SSO-008 | Trabajo en Altura - Orientación DS 44 | Trabajo en Altura - Orientacion DS44 |
| FOR-SSO-009 | Manejo de Residuos | Manejo de Residuos |
| FOR-SSO-010 | Plan de Emergencia | Plan de Emergencia |
| FOR-SSO-011 | Espacios Confinados | Espacios Confinados |
| FOR-SSO-012 | Primeros Auxilios | Primeros Auxilios *(ya existente)* |
| FOR-SSO-013 | Difusión Protocolo PREXOR | Difusion Protocolo PREXOR |
| FOR-SSO-014 | Difusión Protocolo TMERT | Tmert *(ya existente)* |
| FOR-SSO-015 | Difusión Guía Técnica MMC | Difusion Guia Tecnica MMC |
| FOR-SSO-016 | Protocolo UV | Protocolo UV |

Todas estas subcarpetas ya fueron creadas dentro de la carpeta **"Capacitaciones"** que se encuentra al interior de la carpeta de Drive indicada, y sus IDs ya están cargados en `index.html` (constante `CAPACITACIONES`), por lo que no requiere configuración adicional para el respaldo automático.

---

## Respaldo en Google Drive: nombre y organización

Cada tipo de capacitación tiene su propia subcarpeta fija de respaldo. Al guardar un registro, la app sube automáticamente el PDF a la subcarpeta que corresponde al tipo seleccionado. El nombre del archivo incluye el código del formato, el nombre de la capacitación, la fecha (AAAAMMDD) y la obra/faena, por ejemplo:

```
FOR-SSO-001_UsoyManejodeExtintores_20260828_EdificioCostanera.pdf
```

Esto permite identificar fácilmente cada respaldo por nombre y fecha, y **eliminarlo manualmente** desde Google Drive más adelante cuando ya no sea necesario conservarlo, sin afectar los demás registros.

---

## PASO 1 — Configurar Google Drive (ya realizado)

Esta app reutiliza el mismo Client ID de Google OAuth que la app "Charla Diaria" (proyecto de Google Cloud ya autorizado para `https://cbraun-collab.github.io`), por lo que **no requiere configuración adicional** si se publica bajo el mismo dominio de GitHub Pages.

Si se publica en un dominio distinto, siga estos pasos:

1. Vaya a https://console.cloud.google.com/
2. Use el proyecto existente o cree uno nuevo.
3. En **APIs y servicios → Credenciales**, edite o cree un ID de cliente OAuth 2.0 tipo "Aplicación web".
4. En **Orígenes de JavaScript autorizados**, agregue la URL donde estará alojada la app.
5. Habilite la **Google Drive API** si aún no está habilitada.
6. Copie el Client ID y reemplácelo en `index.html`, en la línea:
   ```
   const GOOGLE_CLIENT_ID = '72369192874-rgv4vqjl243p39fv0dntkl5a4m13s8k6.apps.googleusercontent.com';
   ```

---

## PASO 2 — Publicar la app (hacer una sola vez)

### Opción A: GitHub Pages (recomendada, gratuita)

1. Cree un repositorio público llamado `capacitaciones-sso` (o el nombre que prefiera) en la organización `cbraun-collab`.
2. Suba los archivos: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `Logo-Senercom-Color-B02.png`.
3. Vaya a **Settings → Pages → Source → main branch**.
4. La app quedará en: `https://cbraun-collab.github.io/capacitaciones-sso`

### Opción B: Servidor web propio de SENERCOM

Copie los archivos en el servidor web de la empresa bajo HTTPS.

---

## PASO 3 — Instalar en cada tablet o celular (hacer en cada dispositivo)

### En Android (recomendado):
1. Abra Chrome y vaya a la URL de la app.
2. Chrome mostrará el banner "Agregar a pantalla de inicio", o use el menú ⋮ → "Instalar app".

### En iPad / iPhone:
1. Abra Safari y vaya a la URL de la app.
2. Toque el botón **Compartir** → **"Agregar a pantalla de inicio"** → Agregar.

---

## PASO 4 — Uso diario

### El instructor o relator (antes de la capacitación):
1. Abre la app y busca/selecciona el tipo de capacitación a dictar (por nombre o código FOR-SSO).
2. Completa Obra/Faena, fecha, horario, lugar e instructor(es).
3. Avanza a **Contenidos**: revisa y marca los puntos efectivamente tratados (vienen todos marcados por defecto; puede desmarcar los que no apliquen). Puede editar el material entregado y agregar observaciones.
4. Avanza a **Firmas**.

### Cada asistente (durante la capacitación):
1. Toca **"Agregar asistente"**.
2. Escribe su nombre, RUT y cargo.
3. Firma con el dedo en el espacio indicado.
4. Toca **"Confirmar firma"**.

### El instructor (al terminar):
1. Toca **"Revisar y guardar"**.
2. Revisa el resumen.
3. Toca **"Autorizar y guardar en Drive"**.
4. La primera vez pedirá autorización de Google (solo aparece una vez por sesión/dispositivo).
5. El registro se sube automáticamente a la subcarpeta de Drive del tipo de capacitación seleccionado, y también se descarga una copia local en el dispositivo como respaldo adicional.

---

## Funcionamiento sin internet

- La app funciona completamente sin conexión (modo offline).
- Una franja naranja indica cuando no hay internet.
- En ese caso, use **"Guardar solo copia local (PDF)"**.
- La imagen se descarga en el dispositivo.
- Cuando haya conexión, súbala manualmente a la subcarpeta de Drive correspondiente (ver tabla de carpetas más arriba).

---

## Protección de Datos Personales (LPDP)

La primera vez que se abre la app en cada dispositivo se muestra un aviso de protección de datos personales, que debe ser aceptado antes de continuar. El texto es el mismo utilizado en la app "Charla Diaria" y en el resto de los formularios de SENERCOM que recaban datos personales, en conformidad con la **Ley N° 19.628** y la **Ley N° 21.719**. El aviso completo también está disponible dentro del **Manual de Uso** integrado en la propia app.

---

## Preguntas frecuentes

**¿Se pierden los datos si se cierra la app sin terminar?**
No. La app guarda automáticamente el progreso en el dispositivo. Al volver a abrir, recupera los datos, incluida la capacitación seleccionada.

**¿Puede usarse en varios tablets a la vez?**
Sí. Cada dispositivo opera de forma independiente. Los registros de un mismo tipo de capacitación se guardan siempre en la misma subcarpeta de Drive, sin importar desde qué dispositivo se suban.

**¿Puedo agregar una capacitación nueva (FOR-SSO-017 en adelante)?**
Sí. Debe crear manualmente la subcarpeta de respaldo en Drive dentro de "Capacitaciones", copiar su ID, y agregar un nuevo objeto al arreglo `CAPACITACIONES` en `index.html` con su código, nombre, marco legal, material sugerido, los puntos a tratar y el `folderId` de la subcarpeta creada.

**¿El formato cumple con la normativa?**
Sí. El registro generado incluye todos los campos de los formularios FOR-SSO originales y la declaración del Art. N°21 Decreto N°40 Ley 16.744.

---

*SENERCOM Limitada — Seguridad en cada obra*
