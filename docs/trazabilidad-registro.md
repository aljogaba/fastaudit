# Trazabilidad documental y preparación de versiones de FASTAudit

**Software:** FASTAudit — Auditor de calidad e integridad de secuencias FASTA  
**Autor:** Alberto Jorge Galindo-Barboza  
**Año de inicio documentado:** 2026

## 1. Propósito

Este documento funciona como expediente interno de trazabilidad del desarrollo de FASTAudit. Su objetivo es facilitar la reconstrucción de cada versión, preservar evidencia de autoría y mantener ordenados los materiales técnicos y documentales que puedan requerirse para depósito, registro, auditoría, transferencia o conservación institucional.

No constituye una lista oficial de requisitos de INDAUTOR ni asesoría jurídica. Los requisitos administrativos vigentes deben verificarse directamente ante la autoridad correspondiente cuando se prepare el trámite.

## 2. Identificación de la obra de software

**Nombre:** FASTAudit  
**Denominación descriptiva:** Auditor de calidad e integridad de secuencias FASTA  
**Tipo de desarrollo:** aplicación web / software de bioinformática  
**Autor:** Alberto Jorge Galindo-Barboza  
**Repositorio canónico:** `aljogaba/fastaudit`  
**Aplicación pública:** `https://aljogaba.github.io/fastaudit/`

## 3. Principio de fuente de verdad

El repositorio Git es la fuente canónica para reconstruir la evolución del software.

Cada versión debe poder asociarse con:

- número de versión;
- commit exacto;
- fecha;
- código fuente;
- documentación vigente;
- pruebas ejecutadas;
- cambios acumulados;
- autoría y derechos declarados.

No debe utilizarse únicamente una copia descargada de la página web como evidencia de una versión, porque no documenta por sí misma la historia ni el código fuente completo.

## 4. Hitos documentados

### `v0.1.0-dev`

Estado inicial funcional con auditoría estructural de FASTA, IUPAC, controles de secuencia codificante, SHA-256, haplotipos exactos, CSV, reporte HTML y pruebas automatizadas iniciales.

Commit de referencia previo a la ampliación `v0.2.0-dev`:

```text
1cf9e722479894e347787579d5e60b6c7ad53208
```

### `v0.2.0-dev`

Amplía el producto hacia auditoría de integridad de datasets mediante:

- ID canónico;
- encabezados delimitados;
- duplicados por ID;
- conflicto ID/secuencia;
- estadísticas de longitud;
- huellas globales del dataset;
- comparación exacta entre dos FASTA;
- exportación ampliada;
- batería automatizada de 10 pruebas.

Commit funcional de integración de esta ampliación:

```text
77861e58ea66cd42a3976aa2c4e34db16f910dee
```

La documentación formal asociada a `v0.2.0-dev` fue ampliada posteriormente dentro de la misma línea de desarrollo. Al congelar una versión candidata a registro debe anotarse el commit final que incluya tanto código como documentación.

## 5. Documentos que deben acompañar una versión congelada

Como expediente interno de FASTAudit se recomienda conservar:

1. `README.md`;
2. `CHANGELOG.md`;
3. `CITATION.cff`;
4. `LICENSE`;
5. `docs/manual-usuario.md`;
6. `docs/arquitectura.md`;
7. `docs/validation.md`;
8. `docs/trazabilidad-registro.md`;
9. código fuente completo de la versión;
10. pruebas automatizadas correspondientes;
11. evidencia del resultado de pruebas;
12. identificador del commit o tag congelado.

## 6. Material complementario recomendable al congelar una versión

Además del repositorio, es conveniente preparar y conservar fuera del flujo cotidiano de edición:

- copia ZIP íntegra del repositorio en el commit congelado;
- PDF del manual de usuario de esa versión;
- PDF de la descripción/arquitectura técnica;
- capturas de las pantallas principales de la aplicación;
- copia del reporte de pruebas;
- copia del `CHANGELOG.md`;
- archivo con la URL del repositorio y del despliegue;
- suma criptográfica del paquete ZIP congelado;
- fecha de preparación del expediente.

Estos elementos sirven como evidencia documental y de preservación; no se presentan aquí como requisitos legales obligatorios.

## 7. Regla de congelamiento

Una versión destinada a registro, depósito formal o distribución estable no debe identificarse únicamente con `main`.

Debe utilizarse un identificador inmutable, preferentemente:

```text
tag de versión + commit SHA
```

Ejemplo conceptual:

```text
v1.0.0
commit: <SHA exacto>
```

Una vez congelada, la documentación de esa versión no debe reescribirse retroactivamente. Las correcciones posteriores deben originar una nueva versión.

## 8. Control de cambios

Toda modificación funcional relevante debe reflejarse en:

- versión del software cuando corresponda;
- `CHANGELOG.md`;
- manual de usuario si cambia el uso o interpretación;
- arquitectura si cambia la implementación o flujo de datos;
- validación si introduce una nueva regla analítica;
- pruebas automatizadas.

## 9. Evidencia de autoría y evolución

El historial Git conserva evidencia técnica de:

- fechas de commits;
- contenido de cambios;
- identidad de la cuenta que realiza los commits;
- evolución incremental de la obra;
- integración de funciones y documentación.

Esta evidencia debe preservarse y no sustituirse por un repositorio recreado sin historia cuando se prepare una versión formal.

## 10. Checklist interno para una versión candidata a registro

Antes de declarar una versión candidata:

- [ ] Definir número de versión sin sufijo `-dev` cuando proceda.
- [ ] Congelar funcionalidad.
- [ ] Verificar que la versión visible coincida en interfaz, `package.json`, `CITATION.cff` y documentación.
- [ ] Ejecutar todas las pruebas automatizadas.
- [ ] Realizar prueba manual en navegador con datasets de referencia.
- [ ] Revisar el manual de usuario completo.
- [ ] Revisar arquitectura y límites declarados.
- [ ] Actualizar `CHANGELOG.md`.
- [ ] Confirmar autoría y aviso de copyright.
- [ ] Crear tag Git de la versión.
- [ ] Registrar el commit SHA exacto.
- [ ] Generar paquete ZIP inmutable de la versión.
- [ ] Generar PDF del manual y de la descripción técnica.
- [ ] Generar capturas de pantalla de la versión.
- [ ] Calcular una suma SHA-256 del paquete preservado.
- [ ] Verificar requisitos oficiales vigentes de la autoridad ante la que se realizará el trámite.

## 11. Registro de versiones congeladas

Esta tabla debe completarse solo cuando exista una versión formalmente congelada.

| Versión | Fecha de congelamiento | Commit SHA | Tag | Pruebas | Paquete preservado | Observaciones |
|---|---|---|---|---|---|---|
| Pendiente | — | — | — | — | — | FASTAudit continúa en fase `-dev`. |

## 12. Ruta de protección y citación científica

- Preparar el expediente de registro de programa de cómputo ante INDAUTOR con la versión, autoría, titularidad, aportaciones, dependencias y documentación identificables. Verificar requisitos oficiales vigentes antes del trámite; no confundir este checklist interno con requisitos legales.
- Tras congelar una versión y verificar derechos y condiciones del servicio de archivo, preparar un depósito citable con DOI (por ejemplo, mediante Zenodo), conservando el régimen propietario y permiso gratuito de uso de la aplicación. No depositar archivos FASTA privados, credenciales ni materiales ajenos sin permiso. DOI identifica la versión; no sustituye registro de derechos de autor. No se ha ejecutado ningún trámite ni depósito.
- Mantener consistentes README, LICENSE, CITATION.cff, interfaz, manual y metadatos de cada versión. La cita de LICENSE queda alineada con v0.2.0-dev; no se declara versión estable.

## 13. Reutilización de código propio

El titular autoriza aprovechar aportaciones propias entre sus herramientas, sin imponer dependencia de ejecución. Registrar repositorio fuente, commit, fragmento/módulo, derechos/licencias, adaptación, destino y pruebas; mantener copias versionadas e independientes y no sincronizar automáticamente. No reutilizar información de usuarios, secretos, código de terceros o componentes cuyo permiso no cubra el nuevo uso. Si una mejora se incorpora a otro proyecto, documentarla y validarla allí. La regla no concede permisos adicionales a terceros ni modifica la independencia actual de FASTAudit frente al laboratorio de nomenclatura.

## 14. Control del documento

- `2026-11-03`: creación del expediente interno de trazabilidad y preparación de versiones.
- `2026-12-03`: incorporación de ruta INDAUTOR/DOI, armonización de derechos y regla de reutilización de código propio.

- `2026-12-03`: revisión documental PA-04 y delimitación de comprobaciones previas al registro.

## 15. Revisión documental PA-04 — 2026-12-03

Base de revisión: commit `1df00de83e30b6651077946f9289b1827edea0ed` de main, línea funcional `v0.2.0-dev`. La guía, arquitectura, validación, índice, README, LICENSE, CITATION.cff, CHANGELOG y paquete Node están presentes. Los documentos describen la misma aplicación y versión; no se cambia la licencia ni el código. Conservar la atribución declarada a Alberto Jorge Galindo-Barboza, el origen propio y la independencia de otros desarrollos; no atribuir propiedad sobre FASTA de usuarios, métodos generales ni aportaciones ajenas. Las fuentes privadas, datos y comprobantes se custodian fuera del repositorio.

| Control | Resultado de esta revisión |
|---|---|
| Manual y arquitectura | Presentes; cobertura de entrada, normalización, identidad, comparación, exportación, privacidad y límites. |
| Versión y cita | README, CITATION.cff, LICENSE y package.json identifican 0.2.0-dev; no es versión estable. |
| Privacidad | Inspección estática de index.html, js/app.js y js/fastaudit-core.js: lectura/procesamiento local y descarga de resultados según código y documentación; no constituye prueba dinámica de navegador, red, almacenamiento ni seguridad. |
| Pruebas | Se conserva la evidencia histórica 10/10 del 2026-11-03 en validation.md; no se ejecutaron pruebas nuevas en esta revisión documental. |
| Recuperación | GitHub y copia local declarados; copia externa independiente de repositorios pendiente. |
| Registro | Sin trámite INDAUTOR, DOI, tag estable ni paquete congelado acreditados. |

Antes de una versión candidata: ejecutar pruebas del núcleo y recorrido manual en navegador, verificar que no se transmiten secuencias ni se persisten entradas, revisar exportación HTML/CSV y fixtures legítimos, comprobar copia recuperable, verificar derechos y metadatos de la versión exacta. Registrar resultados en validation.md y completar la sección 11 sólo al congelar. No crear un segundo expediente ni duplicar el manual. La revisión de documentación se considera concluida en este alcance, no la validación de software o registro.

---

**Autor:** Alberto Jorge Galindo-Barboza  
**Copyright:** © 2026 Alberto Jorge Galindo-Barboza. Todos los derechos reservados.

2026-12-03: revisión de avisos de uso público en la interfaz y reportes existentes; textos alineados con LICENSE, sin modificar algoritmos. Comprobación de despliegue y recorrido en navegador pendiente.

2026-12-03: licencia integrada en la aplicación; componente común tool-shell reutilizado del commit SIPRO-Porcino 9054cbe67131003644a907a15dd8a57d244a527e (misma autoría, reutilización propia autorizada), fuente única LICENSE, reporte enlazado a la aplicación. Sin cambios de condiciones, créditos o cálculos ni dependencia de ejecución entre repositorios. Verificar navegador, teclado, móvil, enlace de reporte y publicación.
La referencia directa al repositorio en el pie público se reemplazó por el perfil profesional; los enlaces técnicos se conservan en la documentación del repositorio.

## Preparación PA-07 — 2026-12-03
Base técnica identificada: commit `8cf6a6a79b6c8ba78e3fc8e51ba3c4a7bb0fc47c`, versión `0.2.0-dev` según CITATION.cff. Es un punto de referencia, no una versión congelada ni una solicitud. Se mantiene la autoría declarada, independencia personal y licencia de uso gratuito con cita/código propietario.

**Ruta de ejecución cuando el autor lo decida:**
1. Completar controles del expediente: Ejecutar npm test y documentar los resultados actuales (las 10/10 históricas no son prueba de esta revisión); contrastar archivos sintéticos, exportación, privacidad y navegador. No incluir FASTA reales ni resultados identificables. Revisar licencias de componentes, contribuciones y procedencia de código, evidencia de origen y recuperación de copia externa.
2. Elegir versión candidata y validar aplicación/despliegue; congelar tag + SHA, conservar paquete exacto, hash SHA-256, código, manual, descripción y pruebas. No alterar el historial ni identificar el paquete sólo por main.
3. INDAUTOR: trámite [INDAUTOR-01-001](https://www.gob.mx/public/tramites/detalleTramite.xhtml?homoclave=INDAUTOR-01-001), programa de cómputo, RPDA-01 y anexos aplicables, identificación de obra/autor/titular, ejemplares y comprobante de derechos según canal. El [acuerdo DOF 06-03-2026](https://sidof.segob.gob.mx/notas/docFuente/5781649) suspendió INDARELIN desde 18-02-2026 y habilitó correo y presentación física. Confirmar canal, formato del ejemplar de código y tarifa vigentes antes de enviar; ZIP y hash internos no sustituyen el ejemplar oficial. No enviar datos privados, secretos ni documentación ajena no autorizada.
4. DOI: preferir depósito manual de versión identificable en Zenodo, tras revisar [licencias personalizadas](https://help.zenodo.org/docs/deposit/describe-records/licenses/), [políticas de acceso](https://about.zenodo.org/policies/) y [reserva de DOI](https://help.zenodo.org/docs/deposit/describe-records/reserve-doi/). No activar integración automática ni cambiar LICENSE. Verificar que el depósito admite las condiciones propietarias y que sus archivos, metadatos públicos y alcance son legítimos; si no, diferir. DOI de software debe identificar el objeto efectivamente archivado, no sólo un manual. Una reserva no equivale a DOI publicado. Conservar DOI de versión y registrar nuevas versiones cuando proceda.
5. Sólo tras autorización específica, presentar/pagar o publicar; registrar acuse, resolución o DOI auténticos. Armonizar CITATION.cff, interfaz y reporte cuando exista identificador, sin modificar retroactivamente el paquete congelado.

**Estado:** preparación documental concluida; pendientes pruebas, copia recuperable, congelamiento, verificación de derechos para el trámite concreto y ejecución. Sin registro, DOI, nueva versión, cambio de código o licencia.
