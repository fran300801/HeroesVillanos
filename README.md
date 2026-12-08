# 🦸 Héroes y Villanos

Aplicación de consola en **Python** (programación orientada a objetos) que genera héroes y villanos de aula con datos aleatorios, permite listarlos, buscarlos con filtros y emparejarlos para ver si el combate está equilibrado. Toda la actividad queda registrada en un fichero de log.

## ✨ Funcionalidades

- **Crear héroes y villanos** con nombre, apellidos, fecha de nacimiento e identificador generados aleatoriamente (con [Faker](https://faker.readthedocs.io/) en español).
- **Cualidades aleatorias** (0-100) distintas para cada tipo, con una **puntuación total** calculada como la media de sus cualidades.
- **Listado** de todas las personas con sus cualidades y puntuación.
- **Búsqueda** por cualquier atributo (incluida la edad) usando operadores `=`, `!=`, `>`, `<`, `>=`, `<=`.
- **Emparejamiento** aleatorio de un héroe contra un villano, indicando si están equilibrados o si hay una alta desviación.
- **Logging** de todas las operaciones y errores en `heroes_villanos.log`.

## 🧬 Cualidades

| Tipo | Cualidades (0-100) |
|------|--------------------|
| 🦸 **Héroe** | `codigo_limpio`, `bien_documentado`, `gitgod`, `arquitecto`, `detalla` |
| 🦹 **Villano** | `chatgepeteador`, `entregator_tardio`, `ausencias`, `hablador` |

La **puntuación total** es la media aritmética de las cualidades de cada uno (÷5 para héroes, ÷4 para villanos).

## ⚔️ Emparejamiento

Se elige un héroe y un villano al azar y se calcula la diferencia absoluta entre sus puntuaciones:

- Diferencia **≤ 15** (`UMBRAL_EQUILIBRIO`) → **equilibrado**.
- Diferencia **> 15** → **alta desviación**, indicando quién es más poderoso.

Hace falta al menos un héroe y un villano para poder emparejar.

## 📁 Estructura del proyecto

```
HeroesVillanos/
├── main.py                # Punto de entrada: configura el logging y arranca el programa
├── menu.py                # Interfaz de consola: menú, entrada y salida de datos
├── controlador.py         # Lógica: crear, listar, buscar y emparejar
├── models.py              # Clases Persona, Heroe y Villano
└── heroes_villanos.log    # Log generado al ejecutar (se crea automáticamente)
```

### Diseño (POO)

```
Persona
├── Heroe
└── Villano
```

- `Persona`: atributos comunes (`nombre`, `apellidos`, `fecha_nacimiento`, `identificador`), cálculo de la edad y representación en texto.
- `Heroe` y `Villano`: heredan de `Persona`, añaden sus cualidades aleatorias y calculan su puntuación total.
- `Controlador`: guarda las personas en un diccionario `{identificador: persona}` y contiene toda la lógica de negocio.
- `menu`: se encarga únicamente de interactuar con el usuario, separado de la lógica.

## 🚀 Instalación y ejecución

### Requisitos

- Python 3.10 o superior
- [Faker](https://pypi.org/project/Faker/)

### Pasos

```bash
# 1. Clonar o descargar el proyecto
cd HeroesVillanos

# 2. (Opcional) Crear y activar un entorno virtual
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

# 3. Instalar la dependencia
pip install faker

# 4. Ejecutar
python main.py
```

Al iniciar, el programa crea **10 personas aleatorias** (entre héroes y villanos) para no empezar con la lista vacía.

## 🕹️ Uso

```
--- HÉROES Y VILLANOS ---
1. Crear héroe
2. Crear villano
3. Listar personas
4. Buscar
5. Emparejar héroe y villano
0. Salir
```

### Ejemplos de búsqueda

La opción **4** pide cuatro datos: tipo (`h`/`v`), atributo, operador y valor.

| Qué quiero buscar | Tipo | Atributo | Operador | Valor |
|-------------------|------|----------|----------|-------|
| Héroes mayores de 30 años | `h` | `edad` | `>` | `30` |
| Héroes con `gitgod` de al menos 80 | `h` | `gitgod` | `>=` | `80` |
| Villanos con menos de 20 ausencias | `v` | `ausencias` | `<` | `20` |
| Personas llamadas «Marta» | `h` | `nombre` | `=` | `marta` |

Atributos disponibles: `nombre`, `apellidos`, `fecha_nacimiento`, `identificador`, `edad`, `puntuacion_total` y las cualidades propias de cada tipo. Si el atributo no existe para ese tipo, simplemente no se devuelven resultados. Con valores de texto, la comparación no distingue mayúsculas de minúsculas.

### Ejemplo de emparejamiento

```
Héroe: ID-9024 - Lucía Pérez Gómez (27 años) -> 41.20
Villano: ID-5806 - Javier Ruiz Soto (31 años) -> 51.75
Diferencia: 10.55 -> equilibrado
```

## 📝 Logs

El programa escribe en `heroes_villanos.log` (UTF-8) con el formato:

```
2026-10-10 16:40:17,054 [INFO] controlador: Creado heroe ID-6721 (puntuación 27.00)
```

Se registran: inicio y fin del programa, creación de personas, búsquedas y su número de resultados, emparejamientos, avisos (por ejemplo, faltan héroes o villanos) y errores con su traza completa.

## 🛠️ Tecnologías

- Python 3
- [Faker](https://faker.readthedocs.io/) (datos aleatorios en `es_ES`)
- Módulos estándar: `logging`, `random`, `datetime`

## 📚 Contexto

Práctica de Python centrada en **programación orientada a objetos** (herencia), búsquedas con filtros, aleatoriedad, logging y separación de responsabilidades entre modelo, controlador y vista.
