# 📊 MODELO ESTRELLA - VENTAS MARZO 2025

## Diagrama del Esquema Estrella

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│         ┌─────────────────────────────┐                                    │
│         │    DIM_VENDEDOR             │                                    │
│         ├─────────────────────────────┤                                    │
│         │ 🔑 vendedor_id (PK)         │                                    │
│         │ • nombre                    │                                    │
│         │ ��� región                    │                                    │
│         │ • estado                    │                                    │
│         └──────────────┬──────────────┘                                    │
│                        │                                                    │
│                        │                                                    │
│    ┌───────────────────┼───────────────────┐                              │
│    │                   │                   │                              │
│    │                   │                   │                              │
│    ▼                   │                   ▼                              │
│ ┌──────────────────┐  │  ┌──────────────────────────────────────┐        │
│ │  DIM_FECHA       │  │  │        ⭐ FCT_VENTAS ⭐            │        │
│ ├──────────────────┤  │  ├──────────────────────────────────────┤        │
│ │ 🔑 fecha_id (PK) │  │  │ 🔑 venta_id (PK)                  │        │
│ │ • fecha          │  │  │ 🔑 fecha_id (FK)                 │        │
│ │ • día            │  │  │ 🔑 vendedor_id (FK)              │        │
│ │ • mes            │  │  │ 🔑 producto_id (FK)              │        │
│ │ • año            │  │  │ • cantidad                         │        │
│ │ • trimestre      │  │  │ • precio_unitario                  │        │
│ │ • semana         │  │  │ • total_venta                      │        │
│ └──────────────────┘  │  └──────────────────────────────────────┘        │
│                       │                   ▲                               │
│                       │                   │                               │
│                       │                   │                               │
│    ┌──────────────────┼───────────────────┐                              │
│    │                  │                   │                              │
│    │                  │                   │                              │
│    ▼                  ▼                   │                              │
│ ┌──────────────────┐  ┌──────────────────────┐                          │
│ │ DIM_PRODUCTO     │  │  DIM_UBICACION       │                          │
│ ├──────────────────┤  ├──────────────────────┤                          │
│ │ 🔑 producto_id   │  │ 🔑 ubicacion_id (PK) │                          │
│ │    (PK)          │  │ • ciudad             │                          │
│ │ • nombre         │  │ • departamento       │                          │
│ │ • categoría      │  │ • país               │                          │
│ │ • precio_base    │  │ • región             │                          │
│ │ • unidad         │  └──────────────────────┘                          │
│ │ • stock          │                                                      │
│ └──────────────────┘                                                      │
│                                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 📋 Diccionario de Datos Detallado

### ⭐ TABLA DE HECHOS: FCT_VENTAS
**Propósito:** Almacena los eventos de ventas (métricas cuantificables)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| **venta_id** | INT (PK) | Identificador único de cada venta |
| **fecha_id** | INT (FK) | Referencia a DIM_FECHA |
| **vendedor_id** | INT (FK) | Referencia a DIM_VENDEDOR |
| **producto_id** | INT (FK) | Referencia a DIM_PRODUCTO |
| **ubicacion_id** | INT (FK) | Referencia a DIM_UBICACION |
| **cantidad** | INT | Número de unidades vendidas |
| **precio_unitario** | DECIMAL(10,2) | Precio por unidad |
| **total_venta** | DECIMAL(10,2) | cantidad × precio_unitario |

**Cardinalidad:** 8 registros en marzo 2025

---

### 1️⃣ DIMENSIÓN: DIM_VENDEDOR
**Propósito:** Información descriptiva de los vendedores

| Campo | Tipo | Ejemplo |
|-------|------|---------|
| **vendedor_id** | INT (PK) | 1, 2, 3 |
| **nombre** | VARCHAR(100) | Jean Carlos, Antonio Vela, Liz Alva Torres |
| **región** | VARCHAR(50) | Sur, Centro, Norte |
| **estado** | VARCHAR(20) | Activo, Inactivo |

**Registros:** 3 vendedores únicos

---

### 2️⃣ DIMENSIÓN: DIM_FECHA
**Propósito:** Información temporal para análisis por período

| Campo | Tipo | Ejemplo |
|-------|------|---------|
| **fecha_id** | INT (PK) | 20250301, 20250302... |
| **fecha** | DATE | 2025-03-01 |
| **día** | INT | 1, 2, 3... 31 |
| **mes** | INT | 3 |
| **año** | INT | 2025 |
| **trimestre** | VARCHAR(10) | Q1-2025 |
| **nombre_mes** | VARCHAR(15) | Marzo |
| **semana** | INT | 1, 2, 3, 4 |

**Registros:** 8 fechas únicas en marzo

---

### 3️⃣ DIMENSIÓN: DIM_PRODUCTO
**Propósito:** Catálogo de productos y sus atributos

| Campo | Tipo | Ejemplo |
|-------|------|---------|
| **producto_id** | INT (PK) | 1, 2, 3, 4, 5 |
| **nombre** | VARCHAR(100) | Café, Leche, Azúcar, Mermelada, Mantequilla |
| **categoría** | VARCHAR(50) | Bebidas, Lácteos, Endulzantes, Conservas |
| **precio_base** | DECIMAL(10,2) | 1.5, 4.5, 3.5, 2.2, 3.0 |
| **unidad** | VARCHAR(20) | kg, litro, unidad |
| **stock_actual** | INT | Stock disponible |

**Registros:** 5 productos únicos

---

### 4️⃣ DIMENSIÓN: DIM_UBICACION
**Propósito:** Información geográfica de las ventas

| Campo | Tipo | Ejemplo |
|-------|------|---------|
| **ubicacion_id** | INT (PK) | 1, 2, 3 |
| **ciudad** | VARCHAR(100) | Bogotá, Medellín, Cali |
| **departamento** | VARCHAR(100) | Cundinamarca, Antioquia, Valle |
| **país** | VARCHAR(50) | Colombia |
| **región** | VARCHAR(50) | Andina, Caribe, Pacífica |

**Registros:** 3 ubicaciones únicas

---

## 🔗 Relaciones y Cardinalidad

```
DIM_VENDEDOR (1) ──→ (M) FCT_VENTAS
    └─ Un vendedor realiza MÚLTIPLES ventas

DIM_FECHA (1) ──→ (M) FCT_VENTAS
    └─ Una fecha puede tener MÚLTIPLES ventas

DIM_PRODUCTO (1) ──→ (M) FCT_VENTAS
    └─ Un producto se vende en MÚLTIPLES transacciones

DIM_UBICACION (1) ──→ (M) FCT_VENTAS
    └─ Una ubicación puede tener MÚLTIPLES ventas
```

---

## 📊 Métricas Calculables desde este Modelo

Con este esquema estrella puedes calcular:

| KPI | Fórmula | Valor Esperado |
|-----|---------|---|
| **Total Revenue** | SUM(FCT_VENTAS.total_venta) | $187.90 |
| **Total Units Sold** | SUM(FCT_VENTAS.cantidad) | 82 unidades |
| **Avg Order Value** | SUM(total_venta) / COUNT(venta_id) | $23.49 |
| **Revenue by Seller** | SUM(FCT_VENTAS.total_venta) GROUP BY DIM_VENDEDOR | Variable |
| **Revenue by Product** | SUM(FCT_VENTAS.total_venta) GROUP BY DIM_PRODUCTO | Variable |
| **Daily Sales** | SUM(FCT_VENTAS.total_venta) GROUP BY DIM_FECHA.fecha | Variable |

---

## ✅ Ventajas de este Diseño

✨ **Denormalización Controlada:** Mejora de rendimiento en consultas analíticas
✨ **Escalabilidad:** Fácil agregar nuevas dimensiones
✨ **Flexibilidad:** Soporta análisis multidimensionales
✨ **Mantenibilidad:** Estructura clara y organizada
✨ **Performance:** Índices optimizados en FK mejoran velocidad

---

## 💾 Script SQL para Crear el Modelo

```sql
-- TABLA DE HECHOS
CREATE TABLE FCT_VENTAS (
    venta_id INT PRIMARY KEY AUTO_INCREMENT,
    fecha_id INT NOT NULL,
    vendedor_id INT NOT NULL,
    producto_id INT NOT NULL,
    ubicacion_id INT NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario DECIMAL(10,2) NOT NULL,
    total_venta DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (fecha_id) REFERENCES DIM_FECHA(fecha_id),
    FOREIGN KEY (vendedor_id) REFERENCES DIM_VENDEDOR(vendedor_id),
    FOREIGN KEY (producto_id) REFERENCES DIM_PRODUCTO(producto_id),
    FOREIGN KEY (ubicacion_id) REFERENCES DIM_UBICACION(ubicacion_id)
);

-- DIMENSIONES
CREATE TABLE DIM_VENDEDOR (
    vendedor_id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    región VARCHAR(50),
    estado VARCHAR(20) DEFAULT 'Activo'
);

CREATE TABLE DIM_FECHA (
    fecha_id INT PRIMARY KEY,
    fecha DATE NOT NULL,
    día INT,
    mes INT,
    año INT,
    trimestre VARCHAR(10),
    nombre_mes VARCHAR(15),
    semana INT
);

CREATE TABLE DIM_PRODUCTO (
    producto_id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    categoría VARCHAR(50),
    precio_base DECIMAL(10,2),
    unidad VARCHAR(20),
    stock_actual INT
);

CREATE TABLE DIM_UBICACION (
    ubicacion_id INT PRIMARY KEY AUTO_INCREMENT,
    ciudad VARCHAR(100),
    departamento VARCHAR(100),
    país VARCHAR(50),
    región VARCHAR(50)
);
```

---

**Este modelo está optimizado para tu dashboard de análisis de ventas de marzo 2025** ⭐
