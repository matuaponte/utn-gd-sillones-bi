# 🛋️ Sistema de Gestión de Datos & Business Intelligence — Fábrica y Comercialización de Sillones

> **Trabajo Práctico Integrador — Gestión de Datos (UTN FRBA)**  
> **Curso:** K3052 | **Grupo:** 75 (`LOS_DBS`)  
> **Motor de Base de Datos:** Microsoft SQL Server (T-SQL)  
> **Arquitectura:** Modelo Transaccional OLTP (3NF) + Modelo Dimensional OLAP (Data Warehouse / Star Schema)  

---

## 📌 Descripción del Proyecto

Este proyecto consiste en el diseño, implementación y migración integral de un sistema de base de datos para una empresa dedicada a la fabricación, compra de insumos y comercialización de sillones con múltiples sucursales a nivel nacional.

El desarrollo abarca dos grandes etapas arquitectónicas:

1. **Modelo Transaccional (OLTP):** Normalización en Tercera Forma Normal (3NF) y migración de datos desestructurados provenientes de una tabla maestra mediante Stored Procedures idempotentes en T-SQL.
2. **Modelo de Inteligencia de Negocios (OLAP / BI):** Construcción de un Data Warehouse basado en un Esquema en Estrella (*Star Schema*) con Tablas de Hechos y Dimensiones, acompañado de un conjunto de Vistas Analíticas para el cálculo de Indicadores Clave de Rendimiento (KPIs).

---

## 🏗️ Componentes del Proyecto

### 📂 1. Modelo Transaccional (OLTP)
El modelo relacional gestiona la operación diaria del negocio a través de las siguientes entidades principales:

- **Catálogo y Producción de Sillones:** Configuración modular de sillones según su modelo (`Modelo_Sillon`), dimensiones (`Medida_Sillon`) y desglose de materiales insumidos (`MaterialPorSillon`: Madera, Tela y Relleno).
- **Cadena de Suministro y Compras:** Gestión de Proveedores (`Proveedor`), registros de órdenes de compra (`Compra`) y detalle de materiales adquiridos (`Detalle_compra`) por sucursal.
- **Ventas y Clientes:** Administración de Clientes (`Cliente`), Sucursales (`Sucursal`), Direcciones, Localidades y Provincias normalizadas.
- **Gestión de Pedidos y Cancelaciones:** Registro de pedidos de clientes (`Pedido`), su detalle (`DetallePedido`), estados del ciclo de vida (`EstadoPedido`) y seguimiento de cancelaciones (`PedidoCancelacion`).
- **Facturación y Logística de Envíos:** Emisión de comprobantes (`Factura`, `DetalleFactura`) y control del servicio de entrega a domicilio (`Envio`) incluyendo costos de traslado y subida.

---

### 🔄 2. Migración de Datos
- **Automatización mediante Stored Procedures:** Creación de procedimientos almacenados idempotentes que extraen, transforman y cargan (*ETL*) la información desorganizada desde la tabla `gd_esquema.Maestra`.
- **Lógica de Normalización:** Uso de funciones escalares auxiliares (`LOS_DBS.fn_GetCalle`, `LOS_DBS.fn_GetNumero`) para atomizar direcciones y garantizar la integridad referencial mediante Foreign Keys explícitas.

---

### 📊 3. Inteligencia de Negocios (BI / Data Warehouse)
Diseño de un Data Warehouse estructurado en **Esquema en Estrella** para la toma de decisiones estratégicas:

#### 📐 Tablas de Dimensiones
- `bi_tiempo`: Dimensionado temporal por año, cuatrimestre y mes.
- `bi_Ubicacion`: Dimensión geográfica (Provincia, Localidad).
- `bi_sucursal`: Sucursales operativas de la cadena.
- `bi_material`: Catálogo de insumos y materiales.
- `bi_EstadoPedido`: Transiciones de estado de los pedidos.
- `bi_turno_ventas`: Franjas horarias de operación (`8-14hs` y `14-20hs`).
- `bi_modelo_sillon`: Modelos comercializados.
- `bi_rango_etario_clientes`: Segmentación por edad (`<25`, `25-35`, `35-50`, `>50`).

#### 📈 Tablas de Hechos
- `bi_Venta`: Métrica de ventas totales, volumen y tiempos de fabricación.
- `bi_Pedido`: Conteo y volumen de pedidos procesados por turno y estado.
- `bi_Factura`: Facturación acumulada por ubicación y sucursal.
- `bi_Compra`: Egresos por compras de insumos por sucursal y tipo de material.
- `bi_Envio`: Costos totales de logística y envíos cumplidos en término.

---

### 📊 Vistas Analíticas (KPIs)

El sistema expone 10 vistas analíticas optimizadas para la generación de reportes gerenciales:

1. `vista_ganancias`: Calcula la ganancia mensual neta por sucursal $\text{Ganancia} = (\text{Ventas} + \text{Envíos}) - \text{Compras}$.
2. `vista_promedio_mensual`: Facturación promedio mensual acumulada por cuatrimestre y provincia.
3. `vista_rendimiento_modelos`: Ranking (Top 3) de los modelos de sillones más vendidos por año, cuatrimestre, localidad y rango etario.
4. `vista_volumen_de_pedidos`: Medición del volumen de pedidos registrados según la franja horaria/turno y sucursal.
5. `vista_conversion_de_pedidos`: Porcentaje de pedidos en cada estado relativo al total de pedidos por sucursal y cuatrimestre.
6. `vista_tiempo_promedio_de_fabricacion`: Tiempo promedio (en días) transcurrido entre el registro del pedido y la facturación.
7. `vista_importe_promedio_de_ventas`: Importe promedio de las compras mensuales de insumos realizadas a proveedores.
8. `vista_compras_por_tipo_material`: Total de inversión acumulada en insumos desglosada por tipo de material y sucursal.
9. `vista_cumplimiento_envios`: Porcentaje de entregas de envíos realizadas exactamente en la fecha programada.
10. `vista_localidades_mayor_costo_envio_combinada`: Top 3 de localidades con mayor costo promedio de envío (flete + subida).

---

## 🛠️ Tecnologías Utilizadas

- **Motor de Base de Datos:** Microsoft SQL Server 2019 / 2022
- **Lenguaje:** T-SQL (Transact-SQL)
- **Modelado:** Diagramas Entidad-Relación (DER Transaccional y DER BI)
- **Herramientas de Administración:** SQL Server Management Studio (SSMS) / Azure Data Studio

---

## 📂 Estructura del Repositorio

```
TP1C2025 k3052 LOS_DBS 75/
├── 📄 README.md                            # Documentación principal del proyecto
├── 📄 ESTRATEGIAS.pdf                      # Documentación y justificación técnica de diseño
├── 📄 Enunciado.pdf                       # Especificación oficial de requerimientos UTN
├── 🖼️ DER.jpg                              # Diagrama Entidad-Relación (Modelo OLTP 3NF)
├── 🖼️ DER_BI.jpg                           # Modelo Dimensional (Star Schema OLAP)
├── 📄 readme.txt                           # Integrantes del grupo y legajos
└── 📂 Data/
    ├── 📜 script_creacion_inicial.sql      # Creación del modelo OLTP, tablas y Stored Procedures ETL
    └── 📜 script_creacion_BI.sql           # Creación del modelo BI, funciones y Vistas Analíticas
```

---

## 🚀 Instalación y Uso

### 1. Prerrequisitos
Tener instalado **Microsoft SQL Server** (versión 2019 o superior) y **SQL Server Management Studio (SSMS)**.

### 2. Creación de la Base de Datos
Abrir SSMS, conectarse a la instancia local y asegurarse de contar con la base de datos `GD1C2025` y la tabla maestra de la facultad `gd_esquema.Maestra`.

```sql
CREATE DATABASE GD1C2025;
GO
```

### 3. Ejecución de Scripts

#### Paso A: Modelo Transaccional (OLTP) y Migración
Ejecutar el script `Data/script_creacion_inicial.sql`. Este script creará el esquema `LOS_DBS`, las tablas relacionales, las restricciones Foreign Key y ejecutará los Stored Procedures de migración:

```bash
sqlcmd -S localhost -d GD1C2025 -U tu_usuario -P tu_password -i Data/script_creacion_inicial.sql
```

#### Paso B: Modelo Dimensional (BI) y Vistas KPIs
Ejecutar el script `Data/script_creacion_BI.sql`. Este script creará las tablas de Hechos y Dimensiones, poblará el Data Warehouse y generará todas las Vistas Analíticas:

```bash
sqlcmd -S localhost -d GD1C2025 -U tu_usuario -P tu_password -i Data/script_creacion_BI.sql
```

---

## 📊 Ejemplo de Consultas a Vistas BI

Una vez ejecutados los scripts, podés consultar las métricas del negocio ejecutando:

```sql
-- Consultar Ganancias Netas Mensuales por Sucursal
SELECT * FROM LOS_DBS.vista_ganancias;

-- Top 3 Modelos de Sillones Más Vendidos por Rango Etario y Localidad
SELECT * FROM LOS_DBS.vista_rendimiento_modelos;

-- Porcentaje de Cumplimiento de Envíos en Fecha Programada
SELECT * FROM LOS_DBS.vista_cumplimiento_envios;

-- Porcentaje de Conversión de Pedidos por Sucursal
SELECT * FROM LOS_DBS.vista_conversion_de_pedidos;
```

---

## 👨‍💻 Integrantes (Grupo 75 - `LOS_DBS`)

- **Agustín Manuel Gualtieri** (Legajo: `207581-7`)
- **Matías Fabián Aponte** (Legajo: `208878-2`)
- **Ezequiel Dante Aruquipa Vargas** (Legajo: `164257-1`)
- **Ramón Valenzuela** (Legajo: `204131-5`)

- **Universidad:** Universidad Tecnológica Nacional (UTN FRBA)
- **Materia:** Gestión de Datos
- **Curso:** K3052
