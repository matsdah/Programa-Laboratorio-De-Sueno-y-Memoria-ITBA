# Programa Open Source — Laboratorio de Sueño y Memoria ITBA

Software libre y multiplataforma para trabajar con **polisomnografías**: visualizar
las señales, clasificar las fases del sueño y analizar bioseñales, sin escribir código.

![Señales con eventos anotados, espectro por bandas y tabla de potencias](docs/captura.png)

*Captura con un registro sintético, sin datos de pacientes.*

## Qué se puede hacer

- **Abrir** registros EDF y BrainVision, y continuar un scoring existente.
- **Clasificar** las fases del sueño a mano y marcar eventos sobre la señal.
- **Pedir sugerencias** al clasificador automático de [YASA](https://github.com/raphaelvallat/yasa). Quedan aparte hasta que alguien las confirma.
- **Analizar** la señal: filtros, ICA, impedancia, espectro, complejidad y conectividad.
- **Exportar** el scoring, las anotaciones y un informe de sueño.

Desarrollado con el Laboratorio de Sueño y Memoria del
[Instituto Tecnológico de Buenos Aires (ITBA)](https://www.itba.edu.ar/).
**No es un dispositivo médico:** las sugerencias automáticas no reemplazan el criterio
de un profesional.

---

## Instalación

**Python 3.11 o superior** requerido.
> Se puede descargar desde: [python.org/downloads](https://www.python.org/downloads/). Para Windows: durante la instalación marcá la casilla **"Add Python to PATH"**.

```bash
# 1. Ubicate en la carpeta del proyecto
cd Programa-Laboratorio-De-Sueno-y-Memoria-ITBA


# 2. Creá un entorno virtual
python -m venv .venv          # Windows y macOS
python3 -m venv .venv         # Debian, Ubuntu y WSL; si falla: sudo apt install python3-venv


# 3. Activalo

# Para Windows (PowerShell):
.venv\Scripts\Activate.ps1

# macOS / Linux:
source .venv/bin/activate


# 4. Comprobá que estás adentro: tiene que imprimir la carpeta .venv del proyecto
python -c "import sys; print(sys.prefix)"


# 5. Instalá las dependencias
pip install -r requirements.txt
pip install -r requirements-dev.txt
pip install -r requirements-analysis.txt
brew install libomp             # para macOS
```

> **Si `Activate.ps1` falla** con *"la ejecución de scripts está deshabilitada"*,
> es la Execution Policy de PowerShell. Se arregla una sola vez, sin
> administrador, con `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. O se
> evita activar: `.venv\Scripts\python.exe -m pip install ...` hace lo mismo.
> No lo ignores: sin el entorno activo, `pip` instala en el Python global.

> **Un `.venv` por sistema operativo, por versión de Python y por ruta.** Correr
> `python -m venv .venv` sobre uno que ya existe —desde WSL, o con otro Python—
> le reescribe el `pyvenv.cfg` y lo rompe sin avisar. Los paquetes ya
> instalados **no se pierden** y se repara desde el sistema que lo creó, sin
> reinstalar nada:
>
> ```bash
> python -m venv --upgrade .venv
> ```
>
> Para WSL usá otro directorio (`python3 -m venv .venv-linux`). Si renombrás o
> movés la carpeta del proyecto, borrá `.venv` y rehacelo.

> **En Windows, el proyecto va en una ruta corta**, como `C:\PSGLab`. Windows
> limita las rutas a 260 caracteres y las librerías de Qt quedan varias carpetas
> adentro de `.venv`: en una carpeta muy profunda PySide6 no carga, y el error
> dice *"El nombre del archivo o la extensión es demasiado largo"*.

> **Si Windows bloquea una librería** con *"Una directiva de Control de
> aplicaciones bloqueó este archivo"*, es el Control inteligente de aplicaciones
> de Windows 11. Bloquea las DLL sin firma que todavía no tienen reputación, y
> las de pandas, numba y scipy que instala `pip` no vienen firmadas: falla sobre
> todo la Parte 2. No admite excepciones por programa, así que desde el código
> no se puede evitar. **La salida es instalar por WSL**, como se explica justo
> abajo: ahí corre la versión Linux del programa, que ese control no revisa. Si
> WSL no se puede usar, el control se ve en *Seguridad de Windows → Control de
> aplicaciones y navegador*: si el equipo lo administra el ITBA, el permiso para
> la carpeta del proyecto lo da sistemas; si es personal, se puede apagar, y
> desde Windows 11 25H2 se vuelve a encender sin reinstalar.

### En Windows, sin instalar Python: WSL

Es la forma de instalarlo en Windows sin Python ni `pip`, y la que no choca con
el Control inteligente de aplicaciones. El programa queda en el escritorio y en
el menú Inicio, como cualquier otro.

1. Si WSL no está instalado, en PowerShell **como administrador**:
   `wsl --install`. Reiniciá y elegí un usuario y una contraseña de Ubuntu.
2. Abrí «Ubuntu» desde el menú Inicio y pegá, sin `sudo`:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/matsdah/Programa-Laboratorio-De-Sueno-y-Memoria-ITBA/Master/scripts/install_wsl.sh | bash
   ```

   Instala la versión más nueva y te pide la contraseña de Ubuntu para lo que
   le falte al sistema. Para una versión puntual, terminá el comando con
   `| bash -s -- v0.1.0`. Correrlo de nuevo actualiza.
3. Abrí «PSGLab» desde el escritorio o desde el menú Inicio.

Los registros se abren desde el disco de Windows, que en Ubuntu se ve como
`/mnt/c`. Qué deja el instalador, dónde y cómo se desinstala está en
[`scripts/README.md`](scripts/README.md).

## Ejecución

```bash
python main.py
```

## Estructura del proyecto

**Cada carpeta tiene su propio README** con el mapa de sus archivos, las reglas
que la gobiernan y cómo extenderla.

| Carpeta | Responsabilidad | |
|---|---|---|
| `main.py` | Punto de entrada. Sólo orquesta: crea la app y abre la ventana. | |
| [`psglab/`](psglab/README.md) | El paquete del programa: capas, `app.py` y `config.py`. | [→](psglab/README.md) |
| [`psglab/readers/`](psglab/readers/README.md) | Importación de archivos (BrainVision, EDF, scoring existente). | [→](psglab/readers/README.md) |
| [`psglab/core/`](psglab/core/README.md) | Modelo de datos y reglas de negocio. *No depende de la interfaz.* | [→](psglab/core/README.md) |
| [`psglab/ui/`](psglab/ui/README.md) | Interfaz gráfica: visualizador de ondas, navegación, panel de scoring. | [→](psglab/ui/README.md) |
| [`psglab/tools/`](psglab/tools/README.md) | Lupa, Übersicht, amplitud, ocupación, histograma, anotación. | [→](psglab/tools/README.md) |
| [`psglab/exporters/`](psglab/exporters/README.md) | Archivos de salida: `Scoring.txt`, `Anotaciones.txt`, `Informacion.txt`. | [→](psglab/exporters/README.md) |
| [`psglab/analysis/`](psglab/analysis/README.md) | Filtrado, ICA, impedancia, PSD, complejidad, conectividad. | [→](psglab/analysis/README.md) |
| [`psglab/utils/`](psglab/utils/README.md) | Unidades (µV) y errores propios. | [→](psglab/utils/README.md) |
| [`docs/`](docs/README.md) | Documentación. | [→](docs/README.md) |
| [`tests/`](tests/README.md) | Test por componente. | [→](tests/README.md) |
| [`scripts/`](scripts/README.md) | El instalador de WSL para Windows y su verificación. No es parte del programa. | [→](scripts/README.md) |
| `.githooks/` | El hook de coautores; ver [Coautores en cada commit](#coautores-en-cada-commit). | |

Para saber qué archivo implementa cada requisito del pliego, mirá
[docs/TRAZABILIDAD.md](docs/TRAZABILIDAD.md). Para las decisiones de arquitectura,
[docs/ARQUITECTURA.md](docs/ARQUITECTURA.md). Para una explicación general del programa,
[docs/EXPLICACION.txt](docs/EXPLICACION.txt).

## Cómo contribuir

1. **Los pull requests van a la branch `Add`, nunca a `Master`**, y vienen
   comentados explicando qué cambió y por qué. La de `Add` a `Master` la
   revisa además Claude (ver [Integración continua](#integración-continua)).
2. Cada módulo declara en su docstring qué requisitos del pliego cubre.
3. `main.py` se mantiene mínimo, y cada componente nuevo viene con su test en `tests/`.

### Coautores en cada commit

Cada commit lleva al resto del equipo como `Co-authored-by:`. Las líneas las
agrega el hook [`.githooks/prepare-commit-msg`](.githooks/prepare-commit-msg),
que se activa **una vez por clon**:

```bash
git config core.hooksPath .githooks
```

Si aparecés como tu propio coautor, declarate con
`git config coautores.yo <tu-login-de-github>`. Para sumar a alguien al equipo,
se agrega una línea a la lista `MIEMBROS` del hook.

## Testeo

```bash
python -m pytest
```

**Usá `python -m pytest`, no `pytest` a secas**: sin `pyproject.toml`, `psglab`
sólo es importable porque `python -m` agrega el directorio actual al camino de
búsqueda, y con `pytest` directo falla con `No module named 'psglab'`.

Para correr un archivo o un test suelto:

```bash
python -m pytest tests/test_scoring.py
python -m pytest tests/test_scoring.py::test_el_arousal_es_independiente_de_la_fase
```

Para ver qué se salteó y por qué:

```bash
python -m pytest -rs
```

## Integración continua

[El workflow de GitHub Actions](.github/workflows/ci.yml) corre:

- **Tests en Windows, macOS y Linux**, con Python 3.11 y 3.14.
- **Verificación de licencias**, que falla si entra una dependencia GPL.
- **El instalador de WSL**, en Ubuntu con su `python3`: instala con
  `scripts/install_wsl.sh` el árbol de la pull request y lo verifica con
  `scripts/verify_install_wsl.sh`.
- **Cobertura**, con Python 3.14, que sube a
  [Codecov](https://app.codecov.io/gh/matsdah/Programa-Laboratorio-De-Sueno-y-Memoria-ITBA)
  y se comenta en la pull request. Es informativa: no bloquea el merge.

**Sólo dispara en `Add` y en `Master`**: un push a tu rama de trabajo no corre
nada hasta que abras la pull request, así que antes de pushear corré
`python -m pytest`. Si reapuntás una pull request a otra base, cerrala y
reabrila: cambiar la base no vuelve a disparar el CI.

Las pull requests contra `Master` pasan además por
[una revisión de Claude](.github/workflows/claude-review.yml), que comenta el
diff y **bloquea el merge** si encuentra un bug o una regla dura de
`CLAUDE.md` rota. Necesita el secret `CLAUDE_CODE_OAUTH_TOKEN`.

## Licencia

[MIT](LICENSE).

Todas las dependencias son compatibles con MIT (LGPL, BSD-3 y MIT).
Las tipografías IBM Plex que trae el programa van bajo la SIL Open Font License 1.1,
que permite distribuirlas con él; su licencia viaja con los archivos, en
[`psglab/resources/fonts/OFL.txt`](psglab/resources/fonts/OFL.txt).
Usa PySide6, que es el binding oficial de Qt bajo LGPL.
**No se puede agregar PyQt5 ni PyQt6**: son GPL y forzarían a relicenciar el proyecto.
