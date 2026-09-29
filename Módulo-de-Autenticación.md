# Módulo de Autenticación y Control de Acceso

**Sprint 1** · Equipo Tlaxcala · Calidad de Software 2026B
Requisitos cubiertos: RF-01 (registro), RF-02 (inicio de sesión), RF-14 (restricción de acceso administrativo) y RNF 3.3.2 (seguridad).

## ¿Qué hace este módulo?

- Registra donantes nuevos (el rol de administrador solo se asigna directo en la base de datos).
- Inicia sesión con correo y contraseña y entrega un JWT que dura 24 horas.
- Bloquea la cuenta 15 minutos si hay 5 intentos fallidos dentro de 10 minutos.
- Protege las rutas: sin token responde 401; con token de donante en una ruta de admin responde 403.

## Reglas de negocio

| Regla | Valor |
|---|---|
| Campos obligatorios del registro | nombre, correo, teléfono y contraseña |
| Formato del teléfono | 10 dígitos (se aceptan espacios o guiones) |
| Contraseña | mínimo 8 caracteres y al menos un número |
| Almacenamiento de contraseña | hash bcrypt con costo 10, nunca texto plano |
| Vigencia del token | 24 horas exactas |
| Intentos permitidos | 5 fallidos en una ventana de 10 minutos |
| Duración del bloqueo | 15 minutos (responde 423) |
| Mensaje de error de login | siempre "Credenciales inválidas" (no revela qué correos existen) |

## Endpoints

La documentación completa e interactiva está en Swagger: **http://localhost:4000/api/docs** (con el backend corriendo).

| Método | Ruta | Protegida | Respuestas |
|---|---|---|---|
| POST | /api/auth/registro | No | 201, 400, 409 |
| POST | /api/auth/login | No | 200, 400, 401, 423 |
| GET | /api/auth/perfil | Sí | 200, 401 |
| GET | /api/auth/solo-admin | Sí (admin) | 200, 401, 403 |

## Diagrama de secuencia: inicio de sesión

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend (React)
    participant A as API (Express)
    participant BD as PostgreSQL

    U->>F: Escribe correo y contraseña
    F->>A: POST /api/auth/login
    A->>BD: Buscar usuario por correo
    BD-->>A: Usuario (o nada)
    alt No existe el correo
        A-->>F: 401 Credenciales inválidas
    else Cuenta bloqueada
        A-->>F: 423 Intenta de nuevo en N minuto(s)
    else Contraseña incorrecta
        A->>BD: Sumar intento fallido (y bloquear si llega a 5)
        A-->>F: 401 Credenciales inválidas
    else Contraseña correcta
        A->>BD: Reiniciar contadores de intentos
        A-->>F: 200 { token (24 h), usuario }
        F-->>U: Entra a su inicio o al panel según su rol
    end
```

## Diagrama de clases

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nombre
        +string correo
        +string telefono
        +string contrasena_hash
        +enum rol  (donante | admin)
        +int intentos_fallidos
        +datetime ultimo_intento_fallido
        +datetime bloqueado_hasta
    }
    class AuthController {
        +registrar(req, res)
        +iniciarSesion(req, res)
        +perfil(req, res)
    }
    class Validaciones {
        +validarRegistro(datos) resultado
    }
    class JwtUtil {
        +generarToken(usuario) string
    }
    class AuthMiddleware {
        +verificarToken(req, res, next)
    }
    class RoleMiddleware {
        +requiereRol(...roles) middleware
    }
    AuthController --> Usuario : consulta y actualiza
    AuthController --> Validaciones : usa
    AuthController --> JwtUtil : usa
    RoleMiddleware ..> AuthMiddleware : se usa después de
```

## Cómo correr las pruebas

```bash
cd backend
npm install
npm run test:cobertura
```

Resultado del Sprint 1: 41 pruebas (33 unitarias y 8 de integración) en verde y 97.08% de cobertura del módulo. Las pruebas también corren solas en GitHub Actions en cada Pull Request.

## Decisiones y pendientes

- Los intentos fallidos se guardan en la misma tabla `usuarios` (columnas `intentos_fallidos`, `ultimo_intento_fallido` y `bloqueado_hasta`), no en una tabla aparte.
- Todavía no se guarda la IP de cada intento fallido (deuda técnica DT-08).
- No hay refresh token ni recuperación de contraseña (DT-01 y DT-02).
