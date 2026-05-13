# Excepciones en Python

### GA1-220501096-01-AA1-EV05 – Python Intermedio

## Estructura del proyecto

```
excepciones/
├── ejemplos/
│   ├── 01_try_except.py
│   ├── 02_finally_else.py
│   ├── 03_excepciones_especificas.py
│   ├── 04_raise.py
│   ├── 05_validacion_datos.py
│   └── 06_excepciones_personalizadas.py
├── reto/
│   └── dividir_numeros.py
├── images/
└── README.md
```

## ¿Qué son las excepciones?

Una excepción es un error que ocurre durante la ejecución de un programa y que interrumpe el flujo normal del código. En Python, cuando algo inesperado sucede (por ejemplo, dividir entre cero o convertir texto a número), el intérprete "lanza" una excepción.

Sin un manejo adecuado, la excepción detiene el programa por completo y muestra un mensaje de error poco amigable. El manejo de excepciones nos permite anticipar esos errores, capturarlos y reaccionar de forma controlada sin que el programa se caiga.

## Diferencia entre `except`, `else` y `finally`

- **`try`**: contiene el código que puede fallar o lanzar una excepción.
- **`except`**: se ejecuta solo si ocurre una excepción dentro del `try` (y coincide con el tipo capturado).
- **`else`**: se ejecuta solo si el `try` terminó sin ninguna excepción.
- **`finally`**: se ejecuta siempre, haya o no haya excepción; sirve para limpieza o cierre.

## Descripción de los ejemplos

### `01_try_except.py` – Estructura básica

Demuestra el uso fundamental de `try`/`except` capturando `ZeroDivisionError`, `ValueError` y la excepción genérica `Exception`.

![Captura 01_try_except](./images/01_try_except.png)

### `02_finally_else.py` – `finally` y `else`

Muestra cómo `else` se activa únicamente cuando no hay error, y cómo `finally` siempre se ejecuta independientemente del resultado.

![Captura 02_finally_else](./images/02_finally_else.png)

### `03_excepciones_especificas.py` – Captura específica

Ilustra cómo capturar distintas excepciones por separado (`ValueError`, `IndexError`, `ZeroDivisionError`) y cómo agrupar varias en una sola línea.

![Captura 03_excepciones_especificas](./images/03_excepciones_especificas.png)

### `04_raise.py` – Lanzamiento con `raise`

Usa `raise` para lanzar excepciones de forma intencional desde una función de validación, y muestra cómo re-lanzar una excepción con `raise` sin argumentos.

![Captura 04_raise](./images/04_raise.png)

### `05_validacion_datos.py` – Validación de datos

Aplica excepciones para validar nombre, correo electrónico y nota de un estudiante, mostrando mensajes de error descriptivos en cada caso.

![Captura 05_validacion_datos](./images/05_validacion_datos.png)

### `06_excepciones_personalizadas.py` – Clases de excepción propias

Define una jerarquía de excepciones (`SaldoInsuficienteError`, `CuentaBloqueadaError`, `MontoInvalidoError`) que heredan de una clase base `ErrorAplicacion`, y las usa en una clase `CuentaBancaria`.

![Captura 06_excepciones_personalizadas](./images/06_excepciones_personalizadas.png)

## Reto – `dividir_numeros()`

### Descripción

Función que solicita dos números enteros al usuario, realiza la división y maneja los errores `ValueError` y `ZeroDivisionError` con mensajes claros. Siempre imprime `"Operación finalizada"` al concluir.

![Reto: salida numérica](./images/reto_numeros.png)

![Reto: entrada con letras](./images/reto_letra.png)

## Reflexión personal

El manejo de errores es una de las habilidades más importantes en el desarrollo de software profesional. Un programa que no controla sus excepciones es frágil: basta un dato inesperado del usuario o una condición no contemplada para que todo falle.

Aprender a usar `try`, `except`, `else` y `finally` me permitió entender que **los errores no son el fin del programa, sino situaciones que se pueden prever y resolver**. El bloque `finally` garantiza que los recursos (archivos, conexiones, etc.) siempre se liberen correctamente. Las excepciones personalizadas dan claridad al código y facilitan el diagnóstico cuando algo sale mal.

En el mundo real, los programas interactúan con usuarios, bases de datos, archivos y redes, todos fuentes potenciales de errores. Prevenir y comunicar esos errores de forma amigable es la diferencia entre un software confiable y uno que frustra a quien lo usa.

## Cómo ejecutar

En la carpeta del proyecto (`excepciones/`):

```bash
# Ejemplo
python ejemplos/01_try_except.py

# Reto
python reto/dividir_numeros.py
```

En Linux o macOS puedes usar `python3` en lugar de `python` si tu sistema lo define así.

**Requisitos:** Python 3.8 o superior. No se necesitan librerías externas.
