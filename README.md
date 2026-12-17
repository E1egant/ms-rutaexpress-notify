# ms-rutaexpress-notify

> Proyecto RutaExpress. Repositorio principal: [Cloud-Native-1](https://github.com/E1egant/Cloud-Native-1).

Consumidor RabbitMQ: un listener por dominio (email, bodega, etiqueta) con ACK manual, reintentos y DLQ; registra lo procesado.

Spring Boot 3.3.5, Java 17+, Maven (`./mvnw`). Puerto local: **8083**. Responsable: Diego / Claude (código inicial: opencode).

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/notifications` | notificaciones registradas |

## Mensajería

Topología (3 exchanges, 3 colas + 3 DLQ, bindings direct y topic) en `config/RabbitConfig`; nombres en `application.yml` (`rutaexpress.rabbit.*`). Consumidores en `messaging/{email,warehouse,label}`; `messaging/AckSupport` aplica ACK manual, 3 intentos en proceso y NACK sin reencolar (DLQ + log; los datos inválidos van a la DLQ sin reintentos). Idempotencia por `eventId` del envelope. Detalle en `contratos/rabbitmq.md` del central.

## Perfiles

- **por defecto (dev)**: H2 en memoria y **sin seguridad** (solo para desarrollo local).
- **`secure`**: valida el JWT de Azure AD (`AZURE_TENANT_ID`) y aplica roles desde el claim `roles`.
- **`prod`**: PostgreSQL.

## Variables de entorno

`AZURE_TENANT_ID`, `AZURE_API_AUDIENCE` (GUID de la API, `<API_CLIENT_ID>`), RABBITMQ_HOST/PORT/USER/PASS, DB_HOST/PORT/NAME/USER/PASS (perfil prod)

## Pruebas

`./mvnw test` ejecuta 14 pruebas: servicio de notificaciones, ACK/NACK/DLQ/reintentos, consumidor y seguridad por perfil `secure`. No necesitan brokers ni base de datos externos (H2 en memoria; los listeners de RabbitMQ/Kafka se desactivan en los tests).

## Ejecutar

```bash
./mvnw test
./mvnw spring-boot:run
SPRING_PROFILES_ACTIVE=secure AZURE_TENANT_ID=<tenant> ./mvnw spring-boot:run
```

Los DTOs compartidos están copiados en `src/main/java/com/rutaexpress/contracts`; la fuente de verdad de los contratos está en el repo `Cloud-Native-1` (`contratos/`).
