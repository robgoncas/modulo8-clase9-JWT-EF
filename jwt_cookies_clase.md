# JWT + Cookies (Implementación resumida)

---

# 6. Diagrama de Secuencia (JWT con Cookies)

```mermaid
sequenceDiagram
participant Usuario
participant Cliente
participant API
participant DB

Usuario->>Cliente: Ingresa credenciales
Cliente->>API: POST /login
API->>DB: Validar usuario

alt Credenciales inválidas
    API-->>Cliente: 401 Unauthorized
end

alt Credenciales válidas
    API->>API: Generar JWT
    API-->>Cliente: 200 OK + Set-Cookie(token)
end

Cliente->>API: GET /dashboard (cookie incluida)

API->>API: Leer cookie

alt No token
    API-->>Cliente: 401 Unauthorized
end

alt Token inválido o expirado
    API-->>Cliente: 401 Unauthorized
end

alt Token válido
    API-->>Cliente: 200 OK
end
```

---

# 7. Estructura de un JWT

Un JSON Web Token tiene **3 partes separadas por puntos**:

```text
HEADER.PAYLOAD.SIGNATURE
```

Ejemplo real:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJpZCI6MSwicm9sIjoiYWRtaW4iLCJleHAiOjE3MTIzNDV9.
abc123firma
```

---

# 🔹 1. HEADER (Cabecera)

## 📌 ¿Qué es?

Contiene información sobre **cómo está firmado el token**

## 📦 Contenido típico:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

---

## 🔍 Explicación

* `alg` → algoritmo de firma

  * Ej: HS256 (HMAC SHA-256)
* `typ` → tipo de token (JWT)

👉 Esto le dice al servidor:

> “cómo verificar la firma”

---

# 🔹 2. PAYLOAD (Cuerpo / Datos)

## 📌 ¿Qué es?

Contiene la **información del usuario y del token**

👉 Es la parte más importante

---

## 📦 Ejemplo:

```json
{
  "id": 1,
  "email": "admin@test.com",
  "rol": "admin",
  "iat": 1710000000,
  "exp": 1710003600
}
```

---

## 🔍 Qué contiene

### 🧾 Datos personalizados (claims)

* `id` → identificador del usuario
* `email` → usuario
* `rol` → permisos

👉 Esto lo defines tú

---

### ⏱️ Claims estándar

| Campo | Significado                     |
| ----- | ------------------------------- |
| `iat` | issued at (cuándo se creó)      |
| `exp` | expiración                      |
| `nbf` | not before (no válido antes de) |
| `iss` | emisor                          |
| `aud` | audiencia                       |

---

## ⚠️ MUY IMPORTANTE

👉 El payload **NO está cifrado**, solo codificado en Base64

👉 Cualquiera puede verlo

❌ NO guardar:

* contraseñas
* datos sensibles

---

# 🔹 3. SIGNATURE (Firma)

## 📌 ¿Qué es?

Es lo que garantiza que el token **no fue modificado**

---

## 🔐 Cómo se genera

```text
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

---

## 🔍 Explicación simple

👉 La firma:

* usa el `header`
* usa el `payload`
* usa una **clave secreta**

👉 Si alguien cambia el payload:
❌ la firma ya no coincide


---

# 8. Generar Token (sign)

```js
const jwt = require('jsonwebtoken');

const token = jwt.sign(
  { id: 1, rol: "admin" },
  "secreto",
  { expiresIn: "1h" }
);
```

---

# 9. Verificar Token (verify)

```js
try {
  const decoded = jwt.verify(token, "secreto");
} catch (error) {
  console.log("Token inválido o expirado");
}
```

---

# 10. Guardar Token en Cookie

```js
res.cookie("token", token, {
  httpOnly: true,
  secure: false,
  sameSite: "strict",
  maxAge: 3600000
}).json({data:data});
```

---

# 11. Leer Cookie en el Backend

```js
const cookieParser = require('cookie-parser');
app.use(cookieParser());

const token = req.cookies.token;
```

---

# 12. ¿La cookie se envía sola?

Sí. El navegador la envía automáticamente en cada request.

---

# 13. Middleware de autenticación

```js
const auth = (req, res, next) => {
  const token = req.cookies.token;

  if (!token) {
    return res.status(401).json({ message: "No autenticado" });
  }

  try {
    const decoded = jwt.verify(token, "secreto");
    req.user = decoded;
    next();
  } catch {
    return res.status(401).json({ message: "Token inválido" });
  }
};
```

---

# 14. Ruta protegida

```js
app.get('/dashboard', auth, (req, res) => {
  res.json({ message: "Acceso permitido" });
});
```
