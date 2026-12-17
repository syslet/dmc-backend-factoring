# AutoFactoringDMC · Visión del sistema de Factoring - Descuento de Facturas en Línea

AutoFactoringDMC es una plataforma web de auto financiamiento que permite obtener liquidez mediante la venta y el adelanto del pago de facturas po cobrar, a cambio de una tasa de descuento calculada por el riesgo y el tiempo.

## Dolores del negocio

1. Conexión con plataformas externas: Fallos o latencia en la comunicación vía API con los repositorios centrales (como CAVALI para la anotación en cuenta), plataformas tributarias (SUNAT para validar comprobantes electrónicos) o centrales de riesgo.
2. Inconsistencias en la lectura de XML/PDF: Errores al extraer automáticamente datos de facturas electrónicas (montos, fechas de vencimiento, detracciones o retenciones) cuando los proveedores emiten formatos con estructuras no estándar.
3. Seguridad y control de accesos: Falta de granularidad en los perfiles de usuario (por ejemplo, quién puede aprobar una tasa especial o liberar un desembolso) y exposición de datos sensibles en reportes o integraciones.
4. Trazabilidad para auditoría: Dificultad inicial para reconstruir el historial completo de una factura (desde su emisión y cesión hasta su endoso y cancelación) ante requerimientos de auditoría interna o reguladores.


## Qué construimos en el módulo

API REST, `registro-api`, con las siguientes funcionalidades:  
| Id | Lo que gana el sistema |
|---|---|
| 1 | Registro de Usuario (HU-01), Devuelve el identificador del usuario. |
| 2 | Registro de Empresa (HU-02), valida el RUC mediante SUNAT antes de delegar la persistencia. |
| 3 | Registro de Documentos de Empresa (HU-03), para metadatos de documentos de empresa. |

API REST, `venta-api`, con las siguientes funcionalidades:  
| Id | Lo que gana el sistema |
|---|---|
| 1 | Importar Planilla (HU-04), Persiste planillas y facturas; devuelve id y numero_planilla. |
| 2 | Listar Planilla (HU-05), Consulta las solicitudes de la empresa para la bandeja de Planillas, filtradas por Estado. |
| 3 | Pricing de Descuento (HU-06), Consultar Pricing para aplicar una tasa de descuento de las Facturas. |
| 4 | Actualizar Planilla (HU-07), Actualiza la Planilla con la Tasa de Descuento, Datos del Usuario, Cuenta de Banco y Campos de Auditoria. |

API REST, `desembolso-api`, con las siguientes funcionalidades:  
| Id | Lo que gana el sistema |
|---|---|
| 1 | Desembolso (HU-08), Procesa cada planilla, calcula adelanto, comisión y monto neto, marca la planilla como desembolsada y registra el resultado. |


## Entidades del dominio

### Gestión de Usuarios y Empresas
- **Usuarios**: id (identificador), correo_electronico, hash_contrasena, nombre_completo, dni, telefono, rol, estado_verificacion, estado_activo, intentos_fallidos_inicio_sesion, esta_bloqueado, bloqueado_hasta, ultimo_inicio_sesion, fecha_creacion, fecha_actualizacion.
- **Empresas**: id (identificador), ruc, razon_social, id_usuario_representante_legal, nombre_banco, numero_cuenta_bancaria, cci (Código de Cuenta Interbancario), moneda, fecha_creacion, fecha_actualizacion.
- **Documentos de la empresa**: id (identificador), id_empresa, tipo_documento, nombre_archivo, ruta_archivo, fecha_carga.

### Operaciones, Planillas y Facturas
- **Ventas**: id (identificador), monto_total, monto_adelanto, tasa_adelanto (porcentaje de aforo), tasa_cotizacion, marca_tiempo_cotizacion, monto_final, fecha_creacion.
- **Planillas de facturas**: id (identificador), id_empresa, codigo_planilla, moneda, monto_total, monto_adelanto, interes_descuento, comision, desembolso_neto, tasa_adelanto, tasa_mensual (TEM), estado, fecha_creacion.
- **Facturas**: id (identificador), id_planilla, numero_factura, ruc_girador (cedente), ruc_aceptante (deudor/pagador), nombre_aceptante, importe, moneda, fecha_emision, fecha_vencimiento, dias_al_vencimiento (plazo), estado_sunat, esta_aprobada, motivo_rechazo.

### Tesorería y Liquidación
- **Desembolsos**: id (identificador), id_planilla, codigo_anotacion (registro CAVALI), monto, moneda, nombre_banco, numero_cuenta_bancaria, cci, estado, fecha_ejecucion.
