# Guía de consultas a la base de datos (MongoDB Atlas)

Guía práctica para explorar y consultar la base de datos **`cardtrade`** en MongoDB Atlas desde terminal (`mongosh`), desde Visual Studio Code (extensión MongoDB) o desde el Data Explorer de Atlas.

---

## 1. Conexión

### Datos del clúster

| Dato | Valor |
|------|-------|
| Clúster | `cluster0.nyzdumw.mongodb.net` |
| Base de datos | `cardtrade` |
| Usuario | `ctm_app_user` |

> La URI completa es un **secreto**: vive en la variable de entorno `MONGODB_URI` (Render) y no debe comprometerse en el repositorio.

### Opción A — `mongosh` (terminal)

Instalación:

```bash
# Windows
winget install MongoDB.Mongosh

# macOS
brew install mongosh
```

Conexión (la contraseña se pide al conectar):

```bash
mongosh "mongodb+srv://ctm_app_user:<password>@cluster0.nyzdumw.mongodb.net/cardtrade"
```

Dentro del shell:

```javascript
show collections           // listar colecciones
db.users.countDocuments()  // contar documentos
db.users.find().limit(3).pretty()
.exit                       // salir
```

### Opción B — Visual Studio Code (extensión MongoDB for VS Code)

1. Instalar la extensión **MongoDB for VS Code**.
2. Barra lateral → ícono **hoja MongoDB** → *Add Connection* → pegar la URI.
3. Expandir `cluster0.nyzdumw.mongodb.net` → `cardtrade` → colecciones.
4. Clic derecho sobre una colección:
   - **View Documents** → lectura visual con filtros JSON.
   - **Open Playground** → archivo para escribir y ejecutar consultas (`Ctrl+Shift+Enter`).

### Opción C — Atlas Data Explorer (web)

[cloud.mongodb.com](https://cloud.mongodb.com) → clúster `cluster0` → **Browse Collections** → `cardtrade`. Permite inspeccionar, filtrar e insertar documentos desde el navegador.

---

## 2. Modelo de datos

| Colección | Contenido | Registros migrados |
|-----------|-----------|--------------------|
| `users` | Cuentas de usuario (admin y clientes) | 20 |
| `cards` | Cartas publicadas en el mercado | 13 |
| `orders` | Órdenes de compra | 1 |
| `collection_items` | Ítems de la colección personal | 1 |
| `conversations` | Conversaciones de chat | migradas |
| `favourites` | Favoritos de los usuarios | — |
| `follows` | Seguidos/seguidores | — |
| `addresses` | Direcciones de envío | — |
| `notifications` | Notificaciones | 7 |
| `marketcaches` | Caché del buscador de mercado | migrada |
| `audit_logs` | Auditoría de acciones | 15 |

> La colección `cards` es *schemaless*: algunos documentos traen campos extra (`condition`, `edition`, `rarity`). Siempre conviene un `findOne()` antes de asumir nombres de campo.

---

## 3. Sección 0 — Descubrir los campos

```javascript
use("cardtrade");

db.users.findOne();
db.cards.findOne();
db.orders.findOne();
db.notifications.findOne();
db.collection_items.findOne();
db.conversations.findOne();
db.addresses.findOne();
db.marketcaches.findOne();
db.audit_logs.findOne();
db.favourites.findOne();
db.follows.findOne();
```

---

## 4. Inventario general (auditoría de migración)

```javascript
use("cardtrade");

// Conteo de todas las colecciones
[
  "users", "cards", "orders", "collection_items",
  "conversations", "favourites", "follows", "addresses",
  "notifications", "marketcaches", "audit_logs"
].forEach((c) => {
  console.log(c + ": " + db.getCollection(c).countDocuments());
});

// Listar colecciones existentes
db.getCollectionNames();
```

**Valores esperados tras la migración:** `users: 20`, `cards: 13`, `audit_logs: 15`, `notifications: 7`, `collection_items: 1`, `orders: 1`.

---

## 5. Usuarios

```javascript
use("cardtrade");

// El usuario administrador
db.users.find({ email: "admin@cardtrade.market" }).pretty();

// Conteo por rol (ajustar el campo a `role` si `rol` no existe)
db.users.aggregate([
  { $group: { _id: "$rol", total: { $sum: 1 } } }
]);

// Buscar por nombre de usuario
db.users.find({ username: "admin" }).pretty();

// Últimos usuarios registrados
db.users.find().sort({ _id: -1 }).limit(5);
```

---

## 6. Cartas

```javascript
use("cardtrade");

// Disponibles a la venta
db.cards.find({ status: "PUBLICADO" }).pretty();

// Vendidas
db.cards.find({ status: "VENDIDO" });

// Por juego
db.cards.find({ tipo: "Pokemon" });
db.cards.find({ tipo: "Magic" });
db.cards.find({ tipo: "YuGiOh" });

// Rango de precios
db.cards.find({ precio: { $gte: 50, $lte: 200 } });

// Contar por estado
db.cards.aggregate([
  { $group: { _id: "$status", total: { $sum: 1 } } }
]);

// Contar por juego con precio promedio
db.cards.aggregate([
  { $group: { _id: "$tipo", total: { $sum: 1 }, precioProm: { $avg: "$precio" } } }
]);

// Más vistas primero
db.cards.find().sort({ vistas: -1 }).limit(5);

// Más caras primero
db.cards.find().sort({ precio: -1 }).limit(5);

// Sin stock
db.cards.find({ stock: { $lte: 0 } });

// Cartas de un vendedor
db.cards.find({ vendedorId: "10adb50b-ff19-44c1-837c-c1e2910b9e7b" });

// Búsqueda por nombre (sin importar mayúsculas)
db.cards.find({ nombre: { $regex: "carta", $options: "i" } });

// Publicadas en octubre 2026
db.cards.find({
  fechaPublicacion: { $gte: ISODate("2026-10-01"), $lt: ISODate("2026-11-01") }
});
```

---

## 7. Órdenes de compra

```javascript
use("cardtrade");

db.orders.find().pretty();
db.orders.find().sort({ _id: -1 }).limit(5);

// Contar por estado (ajustar campo: status / estado / orderStatus)
db.orders.aggregate([
  { $group: { _id: "$status", total: { $sum: 1 } } }
]);
```

---

## 8. Colección personal, favoritos y follows

```javascript
use("cardtrade");

// Ítems de la colección
db.collection_items.find().pretty();

// Valor pagado por juego
db.collection_items.aggregate([
  { $group: { _id: "$juego", items: { $sum: 1 }, pagado: { $sum: "$precioPagado" } } }
]);

// Favoritos
db.favourites.find().limit(10);

// Seguidos
db.follows.find().limit(10);
```

---

## 9. Chat y conversaciones

```javascript
use("cardtrade");

db.conversations.find().limit(5).pretty();

// Conversaciones con mensajes no leídos (ajustar campo: unread / noLeidos)
db.conversations.countDocuments({ unread: { $gt: 0 } });
```

---

## 10. Notificaciones

```javascript
use("cardtrade");

db.notifications.find().limit(10).pretty();

// Cuántas por tipo (ajustar campo: tipo / type)
db.notifications.aggregate([
  { $group: { _id: "$tipo", total: { $sum: 1 } } }
]);
```

---

## 11. Auditoría

```javascript
use("cardtrade");

// Últimos 10 eventos
db.audit_logs.find().sort({ _id: -1 }).limit(10).pretty();

// Acciones agrupadas (ajustar campo: accion / action)
db.audit_logs.aggregate([
  { $group: { _id: "$accion", total: { $sum: 1 } } }
]);
```

---

## 12. Caché del buscador de mercado

```javascript
use("cardtrade");

db.marketcaches.countDocuments();
db.marketcaches.find().limit(10).pretty();

// Entradas relacionadas con "pikachu"
db.marketcaches.find({ _id: /pikachu/i });
```

> El índice TTL de esta colección borra automáticamente las búsquedas vacías después de su tiempo de vida (6 h) y las positivas después de 24 h.

---

## 13. Direcciones

```javascript
use("cardtrade");

db.addresses.find().pretty();
db.addresses.countDocuments();
```

---

## 14. Agregaciones de reporting

```javascript
use("cardtrade");

// Valor total del inventario publicado, por juego
db.cards.aggregate([
  { $match: { status: "PUBLICADO" } },
  { $group: { _id: "$tipo", cantidad: { $sum: 1 }, valorTotal: { $sum: "$precio" } } },
  { $sort: { valorTotal: -1 } }
]);

// Promedio de vistas por estado
db.cards.aggregate([
  { $group: { _id: "$status", vistasProm: { $avg: "$vistas" } } }
]);
```

---

## 15. Escrituras (con su «deshacer»)

```javascript
use("cardtrade");

// Subir 1 vista
db.cards.updateOne({ nombre: "Carta F7" }, { $inc: { vistas: 1 } });

// Revertir
db.cards.updateOne({ nombre: "Carta F7" }, { $inc: { vistas: -1 } });

// Cambiar estado (guardar el valor anterior para revertir)
db.cards.updateOne(
  { nombre: "Carta F7" },
  { $set: { status: "PUBLICADO", fechaActualizacion: new Date() } }
);

// Borrar un documento (irreversible)
// db.cards.deleteOne({ nombre: "Carta de Prueba" });
```

---

## 16. Errores rápidos

| Mensaje | Solución |
|---------|----------|
| `Database not found: test` | Falta `use("cardtrade");` al inicio |
| `Cannot find collection 'X'` | Verificar el nombre exacto en el panel izquierdo |
| `undefined` en un campo | El campo no existe en esa colección → ejecutar `findOne()` para ver los nombres reales |
| Resultado vacío inesperado | El filtro no coincide (p. ej. `tipo: "Pokemon"` vs `"POKEMON"`): usar `db.cards.distinct("tipo")` para ver los valores reales |

---

## Ver también

- [Home](Home) — Mapa de la documentación
- [6. Modelo de dominio y análisis UML](6.-Modelo-de-dominio-y-análisis-UML) — Clases y atributos del modelo
