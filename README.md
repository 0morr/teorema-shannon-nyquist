# Teorema de muestreo de Shannon-Nyquist

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Proyecto didáctico de procesamiento digital de señales que ilustra el criterio de muestreo de **Shannon-Nyquist**, el fenómeno de *aliasing* y la reconstrucción mediante interpolación sinc.

## Descripción

Se estudia una señal formada por dos componentes senoidales de 2 Hz y 5 Hz:

$$x(t)=\sin(2\pi\,2t)+0.6\sin(2\pi\,5t)$$

La frecuencia máxima presente es $f_{\max}=5\,\text{Hz}$, por lo que la frecuencia de Nyquist es $2f_{\max}=10\,\text{Hz}$. El proyecto compara un muestreo por debajo de ese umbral ($f_s=8\,\text{Hz}$) con otro por encima ($f_s=20\,\text{Hz}$).

## Objetivos

- Comprender el criterio de muestreo de Shannon-Nyquist.
- Observar el efecto del *aliasing* cuando la frecuencia de muestreo es insuficiente.
- Comparar la representación de una señal con distintas frecuencias de muestreo.
- Implementar una reconstrucción numérica mediante interpolación sinc.

## Resultados

### Señal original

![Señal original](docs/images/senal-original.png)

### Muestreo insuficiente: 8 Hz

Como $8\,\text{Hz} < 10\,\text{Hz}$, no se satisface el criterio para la componente de 5 Hz y aparece aliasing.

![Muestreo insuficiente](docs/images/muestreo-insuficiente.png)

### Muestreo adecuado: 20 Hz

Como \(20\,\text{Hz} > 10\,\text{Hz}\), se satisface el criterio de muestreo considerado en esta simulación.

![Muestreo adecuado](docs/images/muestreo-adecuado.png)

### Reconstrucción mediante interpolación sinc

La reconstrucción ideal se expresa como:

$$x_r(t)=\sum_{n=-\infty}^{\infty}x[n]\,\operatorname{sinc}\left(\frac{t-nT_s}{T_s}\right)$$

En el notebook se utiliza una suma finita de muestras. Por ello, pueden aparecer diferencias, especialmente cerca de los extremos del intervalo.

![Reconstrucción sinc](docs/images/reconstruccion-sinc.png)

## Estructura del repositorio

```text
teorema-shannon-nyquist/
├── docs/
│   └── images/
│       ├── senal-original.png
│       ├── muestreo-insuficiente.png
│       ├── muestreo-adecuado.png
│       └── reconstruccion-sinc.png
├── teorema-shannon-nyquist.ipynb
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Requisitos

- Python 3.9 o superior.
- NumPy.
- Matplotlib.
- Jupyter Notebook.

## Instalación y ejecución

Clona el repositorio:

```bash
git clone https://github.com/TU-USUARIO/teorema-shannon-nyquist.git
cd teorema-shannon-nyquist
```

Crea y activa un entorno virtual (opcional, recomendado):

```bash
python -m venv .venv
```

En Windows:

```bash
.venv\Scripts\activate
```

En macOS/Linux:

```bash
source .venv/bin/activate
```

Instala las dependencias:

```bash
pip install -r requirements.txt
```

Inicia Jupyter:

```bash
jupyter notebook
```

Abre `teorema-shannon-nyquist.ipynb` y ejecuta las celdas en orden.

También puedes abrir el notebook directamente en [Google Colab](https://colab.research.google.com/).

## Conclusiones

- La señal contiene componentes de 2 Hz y 5 Hz.
- La frecuencia máxima es 5 Hz y el doble de esta frecuencia es 10 Hz.
- Con \(f_s=8\,\text{Hz}\) aparece aliasing.
- Con \(f_s=20\,\text{Hz}\) se cumple el criterio de muestreo utilizado.
- La interpolación sinc permite aproximar la reconstrucción ideal; en esta implementación la suma es finita y el intervalo de observación también lo es.

> **Nota:** la simulación es una demostración numérica. En sistemas reales, el muestreo suele ir precedido de un filtro antialias analógico para limitar las componentes por encima de la banda de interés.

## Autor

**0morr**

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).
