# Plataforma web para el seguimiento de entrenamiento aeróbico en Zona 2

**Trabajo de grado – Ingeniería de Software**
Institución Universitaria Politécnico Grancolombiano · Grupo de Investigación E-TIC

| | |
|---|---|
| **Autor** | Esteban Alejandro Piñeros Niño (código 100383218) |
| **Asesor** | Carlos David Seligmann Trujillo |
| **Versión** | Entrega Final – Fases 3 a 6 (backend, registro, tablero gráfico y pruebas) |
| **Fecha** | Diciembre de 2026 |
| **Repositorio** | <https://github.com/estebantjx/Trabajo-de-grado-> |

---

## Contenido

1. [Descripción](#1-descripción)
2. [Contenido de la entrega](#2-contenido-de-la-entrega)
3. [Requisitos](#3-requisitos)
4. [Inicio rápido en Windows](#4-inicio-rápido-en-windows)
5. [Instalación detallada en Windows](#5-instalación-detallada-en-windows)
6. [Ejecución de la aplicación](#6-ejecución-de-la-aplicación)
7. [Guía de uso](#7-guía-de-uso)
8. [Pruebas y verificación del cálculo](#8-pruebas-y-verificación-del-cálculo)
9. [Instalación en Mac o Linux](#9-instalación-en-mac-o-linux)
10. [Solución de problemas](#10-solución-de-problemas)
11. [Estructura del proyecto](#11-estructura-del-proyecto)
12. [Documentación de la API](#12-documentación-de-la-api)
13. [Decisiones técnicas y limitaciones](#13-decisiones-técnicas-y-limitaciones)

---

## 1. Descripción

La aplicación permite a una persona que entrena de forma recreativa:

- Registrar sus datos básicos: nombre, edad y frecuencia cardíaca en reposo.
- Conocer automáticamente su **rango de zona 2** de frecuencia cardíaca.
- Registrar sesiones de entrenamiento: fecha, duración y frecuencia cardíaca promedio.
- Consultar un histórico y ver si cada sesión quedó **dentro, debajo o encima** de la zona 2.
- Ver un **tablero de progreso** con gráficas e indicadores (Chart.js).

El cálculo usa la **fórmula de Karvonen**:

```
FC máxima teórica = 220 − edad
Reserva de FC     = FC máxima − FC en reposo
Zona 2            = FC en reposo + reserva × 60 %   hasta   FC en reposo + reserva × 70 %
```

Los valores se redondean al entero más cercano, con 0,5 hacia arriba. Ejemplo: una persona de 24 años con
frecuencia cardíaca en reposo de 65 lpm tiene FC máxima de 196, reserva de 131 y zona 2 de **144 a 157 lpm**.

**Abreviaturas:** FC = frecuencia cardíaca · lpm = latidos por minuto.

> Proyecto académico de apoyo al entrenamiento. No es un dispositivo médico ni reemplaza la valoración de
> un profesional de la salud.

## 2. Contenido de la entrega

| Fase | Contenido | Ubicación |
|---|---|---|
| 3. Backend | API REST con Flask, cálculo de zona 2, base de datos y validaciones | `app/` |
| 4. Frontend de registro | Página web con formularios de usuario y de sesión, e histórico | `app/templates/`, `app/static/` |
| 5. Tablero | Tablero con tres gráficas e indicadores, y endpoint de resumen | `app/static/`, `app/calculo.py` |
| Pruebas | 46 pruebas automáticas, con cobertura del 99 % | `tests/` |

## 3. Requisitos

| Requisito | Detalle |
|---|---|
| Sistema operativo | Windows 10 u 11 (también funciona en Mac y Linux, ver sección 9) |
| Python | Versión 3.10 o superior (probado con 3.13) |
| Navegador | Chrome, Edge o Firefox |
| Base de datos | No requiere instalación: usa SQLite, que crea un archivo local |
| Conexión a internet | Solo para instalar Python y las dependencias |

## 4. Inicio rápido en Windows

Para quien ya tiene Python instalado (si no, ver la sección 5.1):

1. Descargue el proyecto: botón verde **Code → Download ZIP** y extráigalo.
2. Haga doble clic en **`instalar.bat`** (una sola vez; crea el entorno e instala las dependencias).
3. Haga doble clic en **`iniciar.bat`**. Se abre el navegador en <http://localhost:5000>.

Para verificar el proyecto con las pruebas automáticas, ver la sección 8.

## 5. Instalación detallada en Windows

### 5.1. Instalar Python (solo la primera vez)

1. Ingrese a <https://www.python.org/downloads/> y descargue la versión más reciente para Windows.
2. Ejecute el instalador. **Antes de presionar "Install Now", marque la casilla "Add python.exe to PATH"**,
   ubicada en la parte inferior de la primera ventana.
3. Al terminar, abra **PowerShell** (tecla Windows, escriba `PowerShell`, Enter) y verifique:

   ```powershell
   python --version
   ```

   Debe mostrar algo como `Python 3.13.x`. Si aparece un error, ver la sección 10.

### 5.2. Descargar el proyecto

1. En la página del repositorio presione el botón verde **Code → Download ZIP** y extraiga el archivo
   (clic derecho → "Extraer todo…") en una carpeta sencilla, por ejemplo `C:\proyectos\zona2`.
   Se recomienda evitar rutas dentro de OneDrive o con muchos caracteres especiales.
2. Abra esa carpeta en el Explorador de archivos, haga clic en la barra de direcciones, escriba `powershell`
   y presione Enter. Se abrirá una terminal ubicada en la carpeta del proyecto.

### 5.3. Crear el entorno virtual e instalar las dependencias

Ejecute los siguientes comandos, uno por uno:

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

- El segundo comando activa el entorno; aparecerá `(venv)` al inicio de la línea.
- Si PowerShell indica que la ejecución de scripts está deshabilitada, ver la sección 10.

Estos tres comandos equivalen a hacer doble clic en `instalar.bat`.

## 6. Ejecución de la aplicación

Con el entorno activado (`(venv)` visible en la terminal):

```powershell
python scripts/cargar_datos_ejemplo.py
python run.py
```

| Comando | Qué hace |
|---|---|
| `python scripts/cargar_datos_ejemplo.py` | **Opcional.** Crea el usuario "Usuario de prueba" con 15 sesiones inventadas, para ver el histórico lleno. No duplica datos si se ejecuta varias veces. |
| `python run.py` | Inicia el servidor. Abra en el navegador <http://localhost:5000>. |

- Para detener la aplicación, presione `Ctrl + C` en la terminal.
- Hacer doble clic en `iniciar.bat` equivale a ejecutar `python run.py` y abre el navegador.
- Los datos se guardan en `instance\zona2.db`. Para empezar de cero, detenga la aplicación y borre ese archivo.

## 7. Guía de uso

La página tiene cuatro secciones, que siguen el orden natural de uso:

1. **Usuario.** Abra *Registrar un usuario nuevo*, complete nombre, edad (10–100 años) y frecuencia
   cardíaca en reposo (30–120 lpm) y presione *Guardar usuario*. La aplicación muestra de inmediato la
   zona 2 calculada, junto con la FC máxima teórica y la reserva.
2. **Registrar sesión.** Indique la fecha, la duración en minutos y la frecuencia cardíaca promedio.
   Opcionalmente, indique cuántos minutos estuvo dentro de la zona 2 para obtener el porcentaje de la sesión.
3. **Tablero de progreso.** Muestra cuatro indicadores (sesiones, minutos totales, sesiones dentro de zona 2 y
   porcentaje de tiempo en zona 2) y tres gráficas: FC promedio por sesión frente a los límites de la zona 2,
   porcentaje de cada sesión en zona 2 y minutos de entrenamiento por semana. Se actualiza al registrar o eliminar sesiones.
4. **Histórico de sesiones.** Muestra las sesiones ordenadas por fecha, con la etiqueta *Dentro*, *Debajo* o
   *Encima* de zona 2. Permite filtrar por rango de fechas y eliminar sesiones.

Si algún dato es inválido (por ejemplo, una fecha futura o más minutos en zona 2 que la duración total), la
aplicación muestra un mensaje en rojo que explica el problema y no guarda nada.

## 8. Pruebas y verificación del cálculo

Con el entorno activado:

```powershell
pytest
pytest --cov=app
```

El primer comando ejecuta las 46 pruebas; el segundo, además, muestra la cobertura del código.
**Resultado esperado:** `46 passed` y una cobertura total cercana al 99 %.

| Archivo | Pruebas | Qué verifica |
|---|---|---|
| `tests/test_calculo.py` | 25 | 10 casos de zona 2 con valores calculados aparte, rechazo de datos inválidos y clasificación de sesiones |
| `tests/test_api.py` | 21 | Usuarios y sesiones, validaciones, orden y filtros del histórico, eliminación, resumen del tablero y carga de la página principal |

Las pruebas usan una base de datos en memoria, por lo que **no modifican** los datos de la aplicación.

**Ejemplos de verificación del cálculo** (los primeros cinco de los diez casos de prueba):

| Edad (años) | FC reposo (lpm) | FC máxima (lpm) | Reserva (lpm) | Zona 2 (lpm) |
|---|---|---|---|---|
| 22 | 60 | 198 | 138 | 143 – 157 |
| 24 | 65 | 196 | 131 | 144 – 157 |
| 30 | 70 | 190 | 120 | 142 – 154 |
| 35 | 70 | 185 | 115 | 139 – 151 |
| 45 | 75 | 175 | 100 | 135 – 145 |

También puede comprobarse sin la interfaz, con la API en ejecución:
`http://localhost:5000/api/zona2?edad=24&fc_reposo=65`

## 9. Instalación en Mac o Linux

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 scripts/cargar_datos_ejemplo.py     # opcional
python3 run.py
```

Luego abra <http://localhost:5000>. Las pruebas se ejecutan con `pytest`.

## 10. Solución de problemas

**`python` no se reconoce como comando, o se abre la Microsoft Store.**
Python no está en el PATH. Reinstálelo marcando *Add python.exe to PATH*. Si persiste, desactive los alias
de "python.exe" en *Configuración → Aplicaciones → Configuración avanzada → Alias de ejecución de
aplicaciones*. También puede probar con `py` en lugar de `python`.

**PowerShell indica que la ejecución de scripts está deshabilitada al activar `venv`.**
Ejecute `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`, responda `S` y repita la
activación. El cambio solo vale para esa ventana. Como alternativa, use `venv\Scripts\activate.bat` desde el
Símbolo del sistema (cmd).

**Aparece `No module named flask`.**
El entorno virtual no está activado. Actívelo y repita `pip install -r requirements.txt`.

**Aparece `Address already in use`, o el puerto 5000 está ocupado.**
Otro programa usa ese puerto. Ciérrelo, o en `run.py` cambie la última línea por
`app.run(debug=True, port=5001)` y abra <http://localhost:5001>.

**La página abre, pero la lista de usuarios está vacía.**
Aún no hay datos. Registre un usuario nuevo o ejecute `python scripts/cargar_datos_ejemplo.py`.

**Quiero borrar todos los datos.**
Detenga la aplicación y borre el archivo `instance\zona2.db`.

## 11. Estructura del proyecto

```
Trabajo-de-grado-/
├── app/
│   ├── __init__.py        Fábrica de la aplicación y configuración de la base de datos
│   ├── calculo.py         Fórmula de Karvonen, clasificación de sesiones y validaciones
│   ├── models.py          Tablas Usuario y Sesion (SQLAlchemy)
│   ├── routes.py          Endpoints de la API REST (prefijo /api)
│   ├── templates/         Página web (HTML)
│   └── static/            Estilos (CSS), lógica del navegador (JavaScript) y Chart.js local
├── tests/                 Pruebas automáticas (pytest)
├── scripts/               Carga de datos de ejemplo
├── run.py                 Punto de entrada del servidor
├── requirements.txt       Dependencias
├── .gitignore             Archivos que no se suben al repositorio
├── instalar.bat           Atajo de instalación para Windows
└── iniciar.bat            Atajo de ejecución para Windows
```

## 12. Documentación de la API

Todas las respuestas son JSON. Los errores devuelven `{"error": "mensaje"}` con código 400 (datos
inválidos) o 404 (recurso inexistente).

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/zona2?edad=24&fc_reposo=65` | Calcula la zona 2 sin guardar nada |
| POST | `/api/usuarios` | Crea un usuario; devuelve también su zona 2 |
| GET | `/api/usuarios` | Lista los usuarios |
| GET | `/api/usuarios/<id>` | Consulta un usuario |
| GET | `/api/usuarios/<id>/zona2` | Zona 2 de un usuario |
| POST | `/api/usuarios/<id>/sesiones` | Registra una sesión |
| GET | `/api/usuarios/<id>/sesiones?desde=AAAA-MM-DD&hasta=AAAA-MM-DD` | Histórico, con filtro opcional por fechas |
| GET | `/api/usuarios/<id>/resumen` | Indicadores del tablero (mismos filtros de fecha) |
| DELETE | `/api/usuarios/<id>/sesiones/<sid>` | Elimina una sesión |

**Ejemplo de solicitud y respuesta**

```
GET /api/zona2?edad=24&fc_reposo=65

{
  "edad": 24, "fc_reposo": 65, "fc_maxima": 196, "reserva": 131,
  "zona2_inferior": 144, "zona2_superior": 157
}
```

**Cuerpo para registrar una sesión** (`minutos_zona2` es opcional)

```json
{ "fecha": "2026-11-03", "duracion_min": 60, "fc_promedio": 150, "minutos_zona2": 45 }
```

**Rangos válidos:** edad 10–100 años · FC en reposo 30–120 lpm · FC promedio 30–230 lpm · duración
1–600 min · la fecha no puede ser futura · `minutos_zona2` entre 0 y la duración de la sesión.

## 13. Decisiones técnicas y limitaciones

| Tema | Decisión |
|---|---|
| Framework | Flask con SQLAlchemy: ligero y gratuito, adecuado para una API de alcance acotado. |
| Base de datos | SQLite por defecto, sin instalación. Para usar PostgreSQL se instala `psycopg2-binary` y se define la variable de entorno `DATABASE_URL` (por ejemplo, `postgresql+psycopg2://usuario:clave@localhost:5432/zona2`); no hay que cambiar el código. |
| Redondeo | Aritmética entera, para evitar errores de coma flotante en valores como 150,5. |
| Seguridad | La interfaz escribe los datos con `textContent` (no interpreta HTML) y las consultas pasan por el ORM, lo que evita inyección de HTML y de SQL. |
| Gráficas | Chart.js se incluye como archivo local (`app/static/vendor/`), por lo que el tablero funciona sin conexión a internet. |
| Servidor | `python run.py` es un servidor de desarrollo; no está pensado para exponerse en internet. |
| Alcance | No incluye autenticación de usuarios ni integración con relojes o bandas de frecuencia cardíaca. |
