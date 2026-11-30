# Software FJ – Sistema integral de gestión de clientes, servicios y reservas

**Curso:** Programación (213023) – UNAD · **Actividad:** Reto 4 – Fase 4 (Prácticas simuladas)
**Lenguaje:** Python 3.10 o superior · **Dependencias externas:** ninguna (solo librería estándar)

Aplicación de consola orientada a objetos que gestiona clientes, servicios y reservas de la empresa
*Software FJ* **sin base de datos** (solo objetos y listas; los archivos se usan únicamente para el log)
y con manejo avanzado de excepciones: el programa sigue funcionando aunque ocurran errores.

## Cómo ejecutarlo

```bash
python main.py                                  # simulación de 23 operaciones (válidas e inválidas)
python -m unittest discover -s pruebas -v       # 17 pruebas automáticas
```

El registro de eventos y errores queda en `logs/eventos.log`.

## Estructura

```
software_fj/
├── main.py                 # Punto de entrada
├── README.md
├── GUIA_GITHUB.md          # Reparto de trabajo y commits del grupo
├── fj/
│   ├── excepciones.py      # Jerarquía de excepciones personalizadas
│   ├── registro.py         # Configuración del archivo de logs
│   ├── utilidades.py       # Formato de moneda
│   ├── entidad.py          # EntidadBase (clase abstracta)
│   ├── cliente.py          # Cliente (validaciones y encapsulación)
│   ├── servicios.py        # Servicio (abstracta) + ReservaSala, AlquilerEquipo, AsesoriaEspecializada
│   ├── reserva.py          # Reserva (confirmar, cancelar, procesar)
│   ├── gestor.py           # Gestor con listas internas
│   └── simulacion.py       # 23 operaciones de demostración
├── pruebas/test_software_fj.py
└── logs/eventos.log        # Generado al ejecutar
```

## Cumplimiento de los requisitos del Anexo 3

| Requisito | Dónde se cumple |
|---|---|
| Clase abstracta de entidades generales | `EntidadBase` (`entidad.py`) |
| Clase Cliente con validaciones y encapsulación | `Cliente` (`cliente.py`): atributos privados, propiedades con validación, documento de solo lectura y enmascarado |
| Clase abstracta Servicio + 3 servicios | `Servicio`, `ReservaSala`, `AlquilerEquipo`, `AsesoriaEspecializada` (`servicios.py`) |
| Polimorfismo y métodos sobrescritos (costos, descripción, validación) | `calcular_costo()`, `describir()`, `validar_parametros()` sobrescritos en cada servicio |
| Clase Reserva (cliente, servicio, duración, estado) | `Reserva` con `confirmar()`, `cancelar()` y `procesar()` (`reserva.py`) |
| Métodos sobrecargados | `costo_total()` con `singledispatchmethod` (int, float, timedelta) y `calcular_costo(horas, impuesto=0.0, descuento=0.0)` con parámetros opcionales |
| Excepciones personalizadas | 8 clases que heredan de `SoftwareFJError` (`excepciones.py`) |
| `try/except`, `try/except/else`, `try/except/finally` | `Reserva.procesar()` usa `try/except/else/finally`; `Gestor` usa `try/except/else` |
| Encadenamiento de excepciones | `raise ... from ...` en `Cliente`, `Reserva` y `Gestor` (el log muestra "causada por ...") |
| Archivo de logs con errores y eventos | `logs/eventos.log` (`registro.py`) |
| Sin base de datos | Listas internas en `Gestor` |
| Al menos 10 operaciones completas (válidas e inválidas) | 23 operaciones en `simulacion.py`: 11 exitosas y 12 fallos controlados |

## Reglas de negocio principales

- **Cliente:** nombre solo letras (3–60), documento numérico (5–12 dígitos, único), correo con formato válido, celular de 10 dígitos que inicia en 3.
- **ReservaSala:** de 1 a 12 h; la tarifa se multiplica por 1.0 (hasta 10 personas), 1.3 (hasta 30) o 1.6 (más).
- **AlquilerEquipo:** de 1 a 168 h; hasta 24 h cobra por hora, más de 24 h cobra por día (8 h de tarifa); seguro opcional (+10 %).
- **AsesoriaEspecializada:** de 1 a 8 h; nivel `junior` ×1.0, `senior` ×1.5, `experto` ×2.0.
- **Costo final:** `subtotal × (1 − descuento) × (1 + impuesto)`, con impuesto y descuento entre 0 y 1.
- **Estados de reserva:** `PENDIENTE → CONFIRMADA → CANCELADA`, o `FALLIDA` si el procesamiento falla.

