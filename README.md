# actividadBuenasPracticas

Parte 1: Organización y Nomenclatura

#tabla1:
Problema: Nombre incoherente, no se sabe de qué es y presenta valor numérico.
Nombre Ideal: ventasExplicación.
Nombre Ideal: Más fácil reconocer para qué es esa tabla y qué tipo de información puede manejar.

#datosx:
Problema: es muy simple ya que no dice qué tipo de datos puede ser.
Nombre Ideal: nombre mas especifico como ventas o detalle ventas.
Explicación nombre ideal: describe claramente lo que es la tabla

#clientes2026:
Problema: mala practica ya que presenta fecha especifica.
Nombre Ideal: solamente clientes.
Explicación nombre ideal: permite gestionar totalmente todos los clientes sin importar la fecha.

#user1:
Problema: nombre de usuario personal o depruebas el cual no es para tablas.
Nombre Ideal: usuarios
Explicación nombre ideal: tabla entidad usuarios.

#prueba:
Problema: Nombre temporal el cual no es para produccion.
Nombre Ideal: clientesPrueba
Explicación nombre ideal: nombre clave el cual presenta proposito claro.

#indice1:
Problema: Nombre con numero y generico
Nombre Ideal: idx_clientes
Explicación nombre ideal: cumple la etiquetas claves permitiendo identificar facilmente

Parte2 Estrategia de Respaldo:

¿Cada cuánto realizaría un respaldo? 
Respaldos Completo (Full Backup): Se ejecutará una vez a la semana (por ejemplo, los domingos a las 02:00 AM, en horario de bajo tráfico).

Respaldos Diferenciales: Se realizarán diariamente de lunes a sábado a la medianoche (00:00 AM) para capturar los cambios acumulados respecto al último respaldo completo.
Respaldos de Transacciones / Incrementales: Se ejecutarán cada 1 a 2 horas durante la jornada operativa para minimizar la pérdida de datos (RPO de máximo 1 a 2 horas).

¿Dónde almacenaría los respaldos? 
Copia Local: Una copia temporal en un servidor local de almacenamiento secundario o NAS (distinto del servidor principal de base de datos) para restauraciones rápidas.


Copia Remota / Nube (Offsite): Almacenamiento en un servicio de nube seguro (por ejemplo, AWS S3, Google Cloud Storage o Azure Blob Storage) en un bucket con políticas de inmutabilidad (Object Lock) e hiper-encriptación (AES-256).

¿Cómo identificaría cada archivo? 
Los archivos de respaldo seguirán una convención estandarizada con fecha, hora y tipo de copia para facilitar la automatización y trazabilidad:

Respaldo Completo: prod_tecnostore_db_full_20260817_020000.sql.gz
Respaldo Diferencial: prod_tecnostore_db_diff_20260818_000000.sql.gz
Respaldo Incremental: prod_tecnostore_db_inc_20260817_140000.sql.gz

¿Por qué sería importante probar periódicamente la restauración? 
Porque es fundamental ya que:
Verificación de Integridad: Garantiza que los archivos de respaldo no estén corruptos o incompletos.
Validación del RTO (Recovery Time Objective): Permite medir el tiempo real que toma levantar el servicio ante una contingencia.
Validación del RPO (Recovery Point Objective): Confirma que los datos recuperados corresponden exactamente al punto esperado en el tiempo.
Entrenamiento del Equipo: Asegura que el equipo técnico conozca los procedimientos exactos a seguir en una emergencia real.

Parte 3: Registro de Cambios (Bitácora)

Fecha y hora            2026-08-17 14:30:00 UTC-4
ResponsableJuan         Pérez (DBA Senior)
Cambio realizado    Creación del usuario usr_ventas_consulta con permisos exclusivos de lectura (SELECT) sobre el esquema de ventas.Script / Comando utilizado Ver script a continuación.   
Motivo del cambio      Solicitud del área comercial (Ticket #VT-2026-89) para habilitar acceso de consulta al equipo de ventas sobre datos de clientes y transacciones.

Script de Ejecución:
-- 1. Creación del usuario con contraseña segura
CREATE USER 'usr_ventas_consulta'@'10.0.2.%' IDENTIFIED BY 'P@ssw0rd_Segura_2026!';

-- 2. Asignación de permisos de lectura restringida a las tablas de ventas y clientes
GRANT SELECT ON tecnostore_db.clientes TO 'usr_ventas_consulta'@'10.0.2.%';
GRANT SELECT ON tecnostore_db.ventas TO 'usr_ventas_consulta'@'10.0.2.%';
GRANT SELECT ON tecnostore_db.detalle_ventas TO 'usr_ventas_consulta'@'10.0.2.%';

-- 3. Aplicar cambios de privilegios
FLUSH PRIVILEGES;

Parte 4: Situación Final
¿Autorizaría el procedimiento?
No, Se deniega la autorización para realizar una modificación directa en la base de datos de producción sin seguir el protocolo de gestión de cambios.

¿Qué debería realizar ANTES del cambio?
Ambiente de Pruebas / Staging: Probar el script en desarrollo para verificar que no cause errores.
Generar Respaldo Previo: Ejecutar un respaldo puntual de la tabla antes de la intervención.
Plan de Reversión (Rollback): Tener listo el script para deshacer los cambios si algo falla.
Solicitud Formal: Crear un ticket documentando el impacto y responsable del cambio.

¿Qué debería registrar DESPUÉS del cambio?
Actualizar Bitácora: Anotar la fecha, hora, responsable, comando ejecutado y resultado.
Verificar el Sistema: Comprobar que las aplicaciones dependientes funcionen bien.
Cerrar Ticket: Informar formalmente que el cambio fue exitoso.

Justificación Breve de la Decisión:
Un cambio considerado pequeño o simple en producción puede desencadenar consecuencias
severas si no está regulado, como el bloqueo de tablas (table locks), corrupción o borrado accidental de
datos, incongruencias en la integridad referencial o caídas del servicio de TecnoStore. El cumplimiento
estricto de las políticas de Gestión de Cambios (Change Management) protege la disponibilidad,
integridad y continuidad operativa del negocio.
