# Benjamín Huechuqueo · Portafolio

Soy estudiante de Ingeniería Civil en Computación e Informática de la Universidad Mayor, en Santiago de Chile. Terminé cuarto año y busco una **Práctica Profesional II de 323 horas** en desarrollo de software, datos o inteligencia artificial. Tengo disponibilidad preferente desde el **11 de enero de 2027**, con flexibilidad.

## MediCita Contigo · Gestión de horas médicas

¿Qué pasa con una hora médica cuando alguien la cancela? En este prototipo, administración puede ofrecer el cupo a otra persona en lista de espera. La aplicación distingue entre aceptar la oferta y asistir a la cita. Solo cuenta un cupo como recuperado cuando otra persona completa la atención.

El cliente está escrito en JavaScript con Vite. La versión con backend usa Supabase y PostgreSQL para gestionar reservas y permisos. La demo permite recorrer el proceso como paciente, administración o recepción con datos ficticios, sin crear una cuenta.

[Probar la demo](https://nemito27.github.io/medicita-contigo/?demo=1) · [Ver el código](https://github.com/Nemito27/medicita-contigo) · [Revisar las pruebas de base de datos](https://github.com/Nemito27/medicita-contigo/blob/main/tests/database.test.js)

## La despensa de Cony y Benja · Listas de supermercado

Preparar una compra en familia implica sumar ofertas por lote y manejar productos que todavía no tienen precio. Permite crear listas privadas, calcular el total conocido en pesos chilenos y abrir la búsqueda de un producto en Jumbo, Líder o Unimarc.

El cliente y la API están escritos en JavaScript. Los datos se guardan en D1 (SQLite). Cada producto tiene un número de revisión para detectar si dos dispositivos intentan editar la misma versión.

[Ver el repositorio](https://github.com/Nemito27/despensa-cony-y-benja) · [Revisar la prueba de edición simultánea](https://github.com/Nemito27/despensa-cony-y-benja/blob/main/tests/api.test.js)

## NutriApp

Con Víctor Santana desarrollamos un prototipo universitario centrado en los platos típicos de Chile. Diseñamos el recorrido de una persona que crea su cuenta, comparte una publicación y comenta las de la comunidad. El proyecto formó parte de la asignatura Arquitectura de Desarrollo (Móvil y Web) de la Universidad Mayor.

## Concurrencia en Java

Con Víctor Santana procesamos 20 millones de transacciones simuladas y comparamos dos formas de sumarlas en paralelo. En una, cada hilo actualiza una suma compartida al procesar un registro válido. En la otra, cada hilo calcula un subtotal y lo agrega una sola vez al resultado final.

| Ejecución | Mediana de 5 mediciones |
| --- | ---: |
| Secuencial | 2.361,61 ms |
| 8 hilos con una suma compartida por registro válido | 3.308,04 ms |
| 8 hilos con subtotales locales | 398,52 ms |

En mi computador, la versión con subtotales fue **5,93 veces más rápida que la secuencial**. Verificamos que las 35 corridas medidas entregaran exactamente la misma suma y el mismo conteo. El resultado me mostró cuánto puede costar que ocho hilos compitan por actualizar la misma variable.

## Experiencia y formación

- **Servicio de Registro Civil e Identificación.** Durante mi práctica inicial en Informática hice seguimiento de incidentes en FootPrints, apoyé el diagnóstico de fallas en aplicaciones y colaboré en el ajuste de scripts de recuperación.
- **Formación técnica.** He cursado Oracle APEX, fundamentos de Oracle y Power BI, además de redes y ciberseguridad en Cisco. Cuento con la certificación en Ciudades del Futuro de la Universidad Mayor.
- **Experiencia previa.** Soy técnico de nivel medio en Contabilidad e hice mi práctica en Magenta Electric. Fui operador de tienda en Líder y actualmente trabajo a tiempo parcial en atención al cliente en Almacén Las Brujas.
