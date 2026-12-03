# Fundamentos de Computación

# Profesor: Ubaldo Narváez Montoya

## Integrantes:

- Wilberth Yussef Solís Cruz (Líder)
- Daniel Josias Chan Osalde
- Guillermo de Jesús Canto Dzul

## Grupo 1-A

# TransferQR

## Introducción

Nuestro proyecto busca solucionar la problemática de la tienda informal dentro del tecnológico de software que opera bajo un sistema de honor, incorporando una aplicación web accesible mediante un código QR para facilitar pagos por transferencia y mantener un buen registro y control de las transacciones realizadas por los clientes.

## Descripción de la problemática

En el tecnológico de software existe una tienda informal que ofrece productos con un sistema de honor, es decir, el dueño no está presente a la hora de la venta y, por lo tanto, se confía en que el cliente será honesto y pagará la cantidad exacta de dinero; a su vez, los clientes no siempre traen cambio exacto o dinero en efectivo. Aunque no podemos solucionar la parte de responsabilidad social por completo, creemos que añadir una forma de pago extra por medio de transferencia interbancaria, un método muy usado hoy en día, podría reducir la frecuencia de abuso del sistema actual y, al mismo tiempo, ofrecer una forma adicional al usuario de esta para hacer su compra.

## Objetivo del proyecto

Nuestro objetivo es añadir transferencias interbancarias como una nueva forma de pago que facilite el pago exacto al usuario, aumente las ventas al aumentar las opciones del usuario y ayude al administrador de la tienda al disminuir casos donde se paga menos de lo solicitado. La propuesta consiste en la creación de un código QR que al escanearlo redirija al cliente a un formulario en el que visualizará la información requerida para la transferencia; deberá también seleccionar lo que compró, ver su total y adjuntar el comprobante de la transferencia. Esa información se enlazará a una base de datos para su visualización y posterior confirmación por el encargado.

# Identificación de usuarios y necesidades

## Tipos de usuarios y actividades

1. **Administrador/Dueño:** Accederá a una vista de las transacciones para consultar los pagos realizados por transferencia, las fechas y los artículos consumidos.
2. **Cliente (Usuario principal):** Escaneará el código QR, visualizará la información para transferir, seleccionará los productos que va a consumir, verá el total a pagar y subirá el comprobante de su transferencia.

## Necesidades a satisfacer

- **Para el cliente:** Necesita una forma rápida, clara y sin fricciones para pagar el monto exacto de lo que consumió sin usar efectivo.
- **Para el administrador:** Necesita un registro centralizado y accesible donde pueda verificar rápidamente quién pagó, cuánto y por qué productos.

---

# Requerimientos funcionales

| Código    | Descripción del Requerimiento                                                                                                                                  |
| :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF-01** | El sistema deberá generar y mostrar un código QR estático que redirija al cliente a la aplicación web del formulario de pago.                                  |
| **RF-02** | El sistema deberá permitir al cliente seleccionar de una lista los productos específicos que consumió.                                                         |
| **RF-03** | El sistema deberá calcular y mostrar en pantalla el total exacto a pagar basado en los productos seleccionados por el cliente.                                 |
| **RF-04** | El sistema deberá mostrar de forma clara los datos bancarios del administrador (CLABE, banco, titular) requeridos para realizar la transferencia.              |
| **RF-05** | El sistema deberá permitir al cliente adjuntar y enviar una imagen o captura de pantalla del comprobante de la transferencia realizada.                        |
| **RF-06** | El sistema deberá guardar la información del formulario (productos, fecha y comprobante) en una base de datos.                                                 |
| **RF-07** | El sistema deberá proporcionar una utilidad de visualización (panel de control básico) para que el administrador pueda consultar el registro de transacciones. |

---

# Requerimientos no funcionales

| Código     | Criterio       | Descripción del Requerimiento                                                                                                                                       |
| :--------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **RNF-01** | Disponibilidad | El formulario de pago deberá estar accesible a través del navegador web el 99% del tiempo.                                                                          |
| **RNF-02** | Compatibilidad | El sistema deberá ser compatible con los navegadores web móviles modernos (como Chrome, Safari y Firefox) ya que los clientes escanearán el QR desde sus teléfonos. |
| **RNF-03** | Usabilidad     | La interfaz del formulario deberá ser intuitiva, permitiendo que un cliente complete el proceso de registro y subida de comprobante en menos de 2 minutos.          |
| **RNF-04** | Seguridad      | El panel de control con el registro de transacciones y los comprobantes adjuntos deberá ser accesible únicamente por el administrador.                              |
| **RNF-05** | Rendimiento    | El formulario web deberá cargar completamente en menos de 3 segundos utilizando una red móvil estándar.                                                             |
| **RNF-06** | Mantenimiento  | El código del sistema y la base de datos deberán estar estructurados de manera que permita agregar fácilmente nuevos productos o modificar precios en el futuro.    |

---

# Alcance y limitaciones

## Funciones incluidas

- Redirección mediante un código QR estático.
- Formulario web de pago con selección de productos y cálculo de total.
- Funcionalidad para adjuntar imagen del comprobante de transferencia.
- Creación de base de datos para almacenar transacciones, fechas y artículos.
- Interfaz de visualización básica para que el administrador consulte las ventas registradas por este medio.

## Limitaciones y funciones no incluidas

- **Validación automática de pagos:** El sistema no validará automáticamente con el banco si el dinero llegó. La validación seguirá siendo un proceso manual por parte del administrador.
- **Otras formas de pago:** No se desarrollará soporte para pagos con tarjeta de crédito/débito, PayPal u otras plataformas.
- **Control de inventario:** El sistema registrará lo vendido por transferencia, pero no controlará el inventario real ni las compras hechas en efectivo.
- **Aplicación móvil nativa:** El sistema será estrictamente web, por lo que no se desarrollarán aplicaciones para iOS o Android; el usuario dependerá de su navegador web y conexión a internet.

### Organizacion de actividades

 **Analisis**:Revision de requerimiento

 **Diseño**:Elaboracion de diagramas y bocetos

 **Frontend**:desarollo de la interfaz de usuario

 **Backend**:Desarollo de la logica y los servicios

 **Integracion**: unir frontend y backend

 **Pruebas**:verificar que el sistema funcione correctamente

**Documentacion**:registrar los resultados

**Analisis**:Revision de requerimiento

 **Diseño**:Elaboracion de diagramas y bocetos


## Organizacion y priorizacion de actividades
 Crear fomulario web:alta
 crear base de datos:alta
 implementar seleccion de productos:alta
 implementar calculo del total:alta
 Realizar pruebas:media
 Mejora visual:baja
 documentacion:baja

 ## Distribucion de responsbilidades

Willbert Yussef Solis Cruz :base de datos,gestion del proyecto y panel de administracion
Daniel  Josias Chan Osalde: desarrollo de formulario, seleccion de productos y calcuco del total
Guillermo de Jesus Canto Dzul:Diseño de diagramas,documentacion y pruebas

## modificaciones del proyecto
actualmente no se requieren modificaciones importantes respecto a la actividad 11, ya que la simplicidad y alcance del proyecto sigue siendo adecuado  para el tiempo disponible y cumple el objetivo final de incorporar pagos por transferencia mediante el codigo qr

## Conclusion
la propuesta presentada nos permitio ver como se planifica de manera estructurada el desarrollo de una propuesta,en nuestro caso una aplicacion web para pagos por trasferencia bancaria en la tienda escolar.Los diagramas que utilizamos representan el funcionamiento del sistema,los requerimientos se encuentran cubiertos por el diseño y la distribucion de actividades permite una ejecucion organizada del proyecto.
