## ASR 1
**Como** coordinador **cuando** seleccione lista las solicitudes (qprs) no atendidas por indisponibilidad en el sistema **quiero** poder ver la solicitud y saber el estado en se encuentra el los servicios de respuesta a la información de la solicitud prestada, **para** poder  reasignar la solicitud **esto debe suceder** de acuerdo el estado disponibilidad de servicios externos de proveedores.
## ASR 2
**Como** cliente **cuando** seleccione la generación de reportes **quiero** seleccionar los filtros correspondientes **para** poder analizar los datos las pqrs entrantes **esto debe suceder** generando un archivo bloqueado a edición y con contraseña del usuario quien genera el reporte.
## ASR 3
**Como** cliente **cuando** se presente alguna falla en el sistema **quiero** poder ponerme en contacto con soporte así sea fin de semana o festivo **para** poder recibir la atención más oportuna para mitigar el problema **esto debe suceder** con un canal disponible ya sea telefónico , chat o bot disponible 24/7 para clientes.
## ASR 4
**Como cliente**, **cuando** quiera tener acceso a la facturación **dado** que el sistema opera normalmente **quiero** poder ver cuanto adeudo y el detalle de los cargos realizados **para** conocer mi información, **esto debe suceder** en menos de dos segundos.
## ASR 5
**Como** propietario, **cuando** se reciba una PQR en el canal de recepción basado en correos electrónicos, **dado** que el sistema opera normalmente, **quiero** que esta PQR sea procesada de forma automática **para** evitar la intervención de un gestor, **esto debe suceder** en menos de 0.5 segundos.

## ASR 6 - Control de vulnerabilidades por adulteración de registro de incidentes ya reportados
**Como** Gestor de ABCall **cuando** estocásticamente inicie una modificación con la intención de adulterar un registro de un incidente de un cliente **dado que** el sistema esta bajo un ataque de vulnerabilidad de la integridad de la información **quiero** que ante esta acción el sistema inactive el almacenamiento del registro del incidente del cliente ante cualquier modificación no debida. **Esto debe suceder** el 100% de las veces que el incidente ocurra.

## ASR 7 - Búsqueda de audios o videos asociados llamadas por atención de incidentes
**Como** Gestor de ABCall **cuando** periódicamente realice la búsqueda de audios o videos de llamadas **dado que** el sistema esta en operación normal o condiciones normales de funcionamiento **quiero** obtener y reproducir el audio o el video asociado a la búsqueda que he realizado. **Esto debe suceder** en menos de 2 segundos.

## ASR 8 - Procesamiento de llamadas entrantes ante altos picos de demanda
**Como** Sistema ABCall **cuando** periódicamente se requiera controlar 500 llamadas entrantes de clientes por peticiones, quejas o reclamos **dado que** la infraestructura del sistema esta en altos picos de demanda **quiero** gestionar el canal de comunicaciones para atender cada una de las llamadas **Esto debe suceder** en un tiempo menor o igual a 1 minuto

## ASR 9 - Procesamiento de reportes de servicios y productos asociados a un cliente 
**Como** Sistema ABCall **cuando** periódicamente se soliciten la generación de 50 informes consolidados del comportamiento de productos y servicios de uno o mas clientes **dado que** la infraestructura del sistema esta en operación normal **quiero** generar el total de las solicitudes de informes **Esto debe suceder** en un tiempo menor o igual a 1 minuto teniendo la posibilidad de generar 100 reportes por minuto en periodos de 30 minutos.

## ASR 10 - Almacenamiento llamadas hasta por 10 años
**Como** Cliente ABCall **cuando** busque una llamada relizada en años anteriores **dado que** el sistema opera normalmente **quiero** poder reproducirla **para** analizarla y detectar fallas en el servicio ofrecido por un gestor **esto debe suceder** hasta por 10 años después que se generó la llamada.

## ASR 11 - Monitoreo del sistema
**Como** Cliente ABCall **cuando** los usuarios ingresen **dado que** el sistema opera normalmente **quiero** se realice un monitoreo de todo el sistema  **para** garantizar que todos los canales están disponibles y detectar las fallas que se presenten lo antes posible  **esto debe suceder** todo el tiempo

## ASR 12 - Almacenamiento de la información en las comunicaciones del usuario
**Como** Cliente ABCall **cuando** un usuario comparta información (texto, audio, video e imágenes) a través otros canales, como correo, chatbot o chat con un gestor **dado que** el sistema opera normalmente, **quiero** que se almacene y se garantice la integridad de los datos, **para** poder revisarla en caso de que se requiera, **esto debe suceder** en el 100% de las comunicaciones