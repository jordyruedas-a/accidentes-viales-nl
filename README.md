# Cuándo, dónde y qué tan grave

Accidentes viales en Nuevo León (2021–2025) con regresión, clasificación y agrupamiento sobre una misma base.
Proyecto integrador · Samsung Innovation Campus × UDEM.

**[Ver el informe y presentación](https://jordyruedas-a.github.io/accidentes-viales-nl/)** · **[Abrir el cuaderno](notebooks/accidentes_viales_nl.ipynb)**

| Técnica | Pregunta | Resultado en 2025 |
|---|---|---|
| Regresión | ¿Cuántos accidentes por municipio y día? | MAE 3.11 (referencia: 3.60), R² 0.918 |
| Clasificación | ¿Habrá víctimas? | ROC-AUC 0.916, PR-AUC 0.699, detecta 79% |
| Agrupamiento | ¿Qué perfiles hay? | 8 grupos, silueta 0.457 |

## Reproducir

```bash
pip install -r requirements.txt
jupyter notebook notebooks/accidentes_viales_nl.ipynb
```

El cuaderno busca el paquete del INEGI en `datos_crudos/` o en Descargas y, si no lo encuentra, lo descarga (~120 MB).
Al ejecutarlo exporta los resultados a `data/` y actualiza `docs/index.html`.

En la presentación: botón **Presentar** o tecla **P**, flechas para avanzar, **Esc** para salir.

## Contenido

- `notebooks/` cuaderno ejecutado
- `docs/` informe y presentación (GitHub Pages)
- `data/` tablas agregadas en CSV y JSON

## Fuente

INEGI, *Accidentes de Tránsito Terrestre en Zonas Urbanas y Suburbanas*, datos abiertos.

<!-- instalador -->
## Instalación en una PC nueva (sin Claude ni nada previo)

1. Descarga el repositorio (`Code` → `Download ZIP`, descomprime) o clónalo con `git clone`.
2. Haz doble clic en **`Instalar.bat`**.
3. Espera a que termine: prepara el entorno (Python/Node y librerías si hacen falta) y deja el proyecto listo para usarse.

Si algo falla, el instalador copia solo un **diagnóstico** al portapapeles (versión, sistema y registro de la instalación, sin datos personales). Pégalo en el chat para que te ayuden. El registro completo queda en `instalacion.log`.

Requisitos: Windows 10/11 con internet. Todo lo demás lo instala el propio `Instalar.bat` (usa `winget`).

<!-- readme-completo -->

## Requisitos

- Windows 10 u 11 con conexión a internet (para la primera instalación).
- Python 3.10+ (el instalador lo pone si falta) y las librerías del proyecto en un entorno virtual `.venv`.

## Uso

Ejecuta `Iniciar.bat` para abrir Jupyter en `notebooks/`.

## Cómo funciona (diagrama)

```mermaid
flowchart LR
  A[(data/*.csv)] --> B[Limpieza pandas]
  B --> C[Analisis cuando/donde/gravedad]
  C --> D[Graficas y modelo]
```

## Pruebas

Los cuadernos se ejecutan de arriba a abajo (Kernel > Restart & Run All) sin errores.

## Solución de problemas

- Si `Instalar.bat` falla, pega en el chat el diagnóstico que quedó en el portapapeles (o abre `instalacion.log`).
- Vuelve a ejecutar `Instalar.bat`: es seguro repetirlo, no duplica nada.
- Si falta un CSV, revisa la carpeta `data/` y la sección Fuente.

## Diagnóstico

El instalador guarda un registro en `instalacion.log` (versión de Windows, pasos y errores) y, si algo falla, lo copia al portapapeles listo para pegar. No incluye contraseñas ni datos personales.

## Licencia

MIT, ver [`LICENSE`](LICENSE).
