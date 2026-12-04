# SI084 · Auditoría del canal digital de la Clínica Santa Lucía

Este repositorio contiene las evidencias del examen práctico de la Unidad III de Auditoría de Sistemas. La rama `main` contiene las evidencias actualizadas. La etiqueta [`examen-u3`](https://github.com/Brunoenr02/si084-informe-clinica/tree/examen-u3) identifica la versión citada en la portada del informe.

## Evidencias

| Papel de trabajo | Evidencia | Contenido |
| --- | --- | --- |
| PT-01 | [P01_resultados.txt](evidencias/P01_resultados.txt) | Recuento de accesos a resultados y revisión estática de la autorización. |
| PT-02 | [P02_cuentas.txt](evidencias/P02_cuentas.txt) | Recuento de cuentas con contraseña inicial o intentos fallidos sin bloqueo. |
| PT-03 | [P03_canal.txt](evidencias/P03_canal.txt) | Análisis del registro de citas y revisión estática del formulario y del canal. |
| PT-04 | [P04_pruebas.txt](evidencias/P04_pruebas.txt) | Revisión documental y estática del entorno de pruebas. |
| PT-05 | [P05_respaldos_admin.txt](evidencias/P05_respaldos_admin.txt) | Revisión de los inventarios de respaldos y cuentas administrativas. |
| PT-06 | [P06_componentes.txt](evidencias/P06_componentes.txt) | Cruce de versiones instaladas con la referencia de vulnerabilidades y soporte. |

Desde la raíz del repositorio, en Git Bash, se puede verificar la integridad de los seis archivos con:

```bash
sha256sum -c evidencias/SHA256SUMS.txt
```

El [registro del sellado](evidencias/SELLADO.txt) contiene la fecha y hora. La tabla de cadena de custodia del informe recoge los primeros 16 caracteres de cada hash.

## Materiales y alcance

El [plan aprobado](documentos/PLAN-APROBADO.md) define los criterios y las excepciones del programa. El [acta de validación](documentos/ACTA-DE-VALIDACION.md) y la [nota de campo](documentos/NOTA-DE-CAMPO.md) documentan las respuestas de la administración y las limitaciones del trabajo.

Las evidencias combinan recuentos de los archivos suministrados, revisión de configuración y comprobaciones HTTP de la página informativa, el formulario de citas, la ficha del entorno de pruebas y la pantalla de inicio de sesión administrativa. El acceso a órdenes ajenas y la exposición de respaldos se documentaron mediante revisión de configuración y registros disponibles. El repositorio público incluye inventarios de referencia y una copia parcial de la infraestructura. La réplica completa, los registros detallados y los respaldos se conservan en el paquete local del caso.

Las respuestas se redactaron en la plantilla de Word y se exportaron a PDF. El PDF es el archivo de entrega para el Aula Virtual.
