# Sistema bancario de escritorio

Aplicación de escritorio en **Python + Tkinter** con base de datos **SQLite**. Permite abrir cuentas, buscarlas por número, depositar, retirar y consultar el historial de movimientos. Todos los datos son ficticios.

## Características

- Apertura de cuenta con validación de nombre completo, número único de 4 dígitos y saldo inicial de $0.00.
- Depósitos y retiros con importes positivos de hasta 2 decimales; rechazo de importes inválidos, cuentas inexistentes y fondos insuficientes.
- Persistencia en SQLite: cuentas y movimientos sobreviven al reiniciar.
- Saldo y movimiento se guardan en **una misma transacción**; una operación rechazada no modifica nada.
- Importes almacenados en centavos (enteros) y manejados con `Decimal` para evitar errores de redondeo.

## Estructura

```
.
├── banco.py                  # Código fuente (GUI + reglas + datos)
├── banco.db                  # Se crea sola al primer arranque (no se sube al repo)
├── README.md
└── docs/
    ├── guia_instalacion.md
    ├── manual_usuario.md
    ├── pruebas.md
    └── guion_presentacion.md
```

## Arquitectura (3 capas)

| Clase | Responsabilidad |
|---|---|
| `DatabaseManager` | Acceso a datos: crea las tablas, ejecuta consultas parametrizadas y maneja transacciones. |
| `BancoService` | Reglas bancarias: valida titular e importes, busca cuentas, ejecuta depósitos y retiros. |
| `BancoGUI` | Interfaz Tkinter: formularios, botones, saldo, historial y mensajes. No contiene reglas de negocio. |

## Base de datos

La base se inicializa automáticamente en `DatabaseManager.init_db()`.

- `cuentas(numero_cuenta PK, titular, saldo_centavos)`
- `movimientos(id PK, numero_cuenta FK, tipo, importe_centavos, saldo_resultante_centavos, fecha_hora)`

## Ejecución rápida

```bash
python banco.py
```

Instrucciones completas en [`docs/guia_instalacion.md`](docs/guia_instalacion.md). Uso en [`docs/manual_usuario.md`](docs/manual_usuario.md). Pruebas en [`docs/pruebas.md`](docs/pruebas.md).
