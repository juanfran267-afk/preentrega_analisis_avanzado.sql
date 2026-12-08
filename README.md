CREATE SCHEMA IF NOT EXISTS quinta_entrega;

SET search_path TO quinta_entrega;

CREATE TABLE categorias (
    id_categoria INT PRIMARY KEY,
    nombre_categoria VARCHAR(50) NOT NULL
);

CREATE TABLE productos (
    id_producto INT PRIMARY KEY,
    nombre_producto VARCHAR(100) NOT NULL,
    id_categoria INT REFERENCES categorias(id_categoria)
);

CREATE TABLE ventas (
    id_venta INT PRIMARY KEY,
    id_producto INT REFERENCES productos(id_producto),
    fecha DATE NOT NULL,
    monto NUMERIC(12,2) NOT NULL
);

INSERT INTO categorias VALUES
(1, 'Tecnología'),
(2, 'Indumentaria'),
(3, 'Hogar');

INSERT INTO productos VALUES
(1, 'Computadora', 1),
(2, 'Celular', 1),
(3, 'Campera', 2),
(4, 'Zapatillas', 2),
(5, 'Silla', 3),
(6, 'Mesa', 3);

INSERT INTO ventas VALUES
(1, 1, '2026-01-10', 150000),
(2, 3, '2026-01-15', 80000),
(3, 5, '2026-01-20', 60000),
(4, 2, '2026-02-05', 180000),
(5, 4, '2026-02-12', 95000),
(6, 6, '2026-02-18', 75000),
(7, 1, '2026-03-03', 200000),
(8, 3, '2026-03-08', 70000),
(9, 5, '2026-03-14', 90000),
(10, 2, '2026-01-22', 100000),
(11, 4, '2026-01-25', 50000),
(12, 6, '2026-01-28', 40000),
(13, 1, '2026-02-20', 120000),
(14, 3, '2026-02-22', 110000),
(15, 5, '2026-02-25', 85000),
(16, 2, '2026-03-19', 160000),
(17, 4, '2026-03-21', 90000),
(18, 6, '2026-03-25', 65000);

WITH ventas_mensuales AS (
    SELECT
        DATE_TRUNC('month', v.fecha) AS mes,
        c.nombre_categoria AS categoria,
        SUM(v.monto) AS venta_total

    FROM ventas v

    JOIN productos p
        ON v.id_producto = p.id_producto

    JOIN categorias c
        ON p.id_categoria = c.id_categoria

    GROUP BY
        DATE_TRUNC('month', v.fecha),
        c.nombre_categoria
),

metricas_ventana AS (
    SELECT
        mes,
        categoria,
        venta_total,

        RANK() OVER(
            PARTITION BY mes
            ORDER BY venta_total DESC
        ) AS ranking,

        SUM(venta_total) OVER(
            PARTITION BY categoria
            ORDER BY mes
        ) AS acumulado,

        AVG(venta_total) OVER(
            PARTITION BY categoria
        ) AS promedio_historico

    FROM ventas_mensuales
)

SELECT
    mes,
    categoria,
    venta_total,
    ranking,
    acumulado,

    CASE
        WHEN venta_total > promedio_historico
            THEN 'Exitoso'
        ELSE 'Bajo el promedio'
    END AS comparativa

FROM metricas_ventana

ORDER BY mes, categoria;
