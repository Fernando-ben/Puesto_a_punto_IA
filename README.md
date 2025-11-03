# 🧩 S1 — Puesta a punto y trazabilidad práctica

## 🧠 Descripción general

Este proyecto corresponde a la **Sesión 1 del módulo de Ingeniería Responsable en IA**, dedicada a la **puesta a punto del entorno de trabajo** y la **trazabilidad práctica de los experimentos**.  
El objetivo es aprender no solo a ejecutar código, sino a **garantizar reproducibilidad, transparencia y control de versiones**, principios esenciales para el trabajo científico y ético en inteligencia artificial.

---

## 🎯 Objetivos de la sesión

1. **Configurar un entorno reproducible** de trabajo (Python, librerías, metadatos del sistema).  
2. **Comprender la importancia de la trazabilidad** y su relación con la reproducibilidad científica.  
3. **Aplicar el principio WORM** (*Write Once, Read Many*) mediante commits inmutables y huellas digitales (hashes).  
4. **Documentar y versionar correctamente** un notebook de práctica con trazabilidad verificada.  
5. **Reflexionar con el modelo EEE-Gate** (Exactitud, Explicabilidad, Economía) sobre la calidad técnica del cuaderno.

---

## 📦 Contenido del repositorio

| Archivo | Descripción |
|----------|--------------|
| `00_setup_ApellidoNombre.ipynb` | Notebook base de la sesión con código para inicializar entorno, generar hash y registro JSON. |
| `registro_hash.json` | Archivo WORM lógico que guarda el hash SHA-256, la fecha y el nombre del notebook. |
| `README.md` | Este documento, que explica el propósito, estructura y criterios de evaluación. |

---

## 🧰 Requisitos técnicos

- Python 3.8 o superior  
- Jupyter Notebook, Google Colab o VS Code  
- Git instalado y cuenta en GitHub  
- Librerías estándar (`hashlib`, `json`, `datetime`, `os`, `platform`, `getpass`)

---

## 🔐 Principios aplicados

### Reproducibilidad y Trazabilidad
> Un experimento reproducible es aquel que puede ser ejecutado de nuevo y produce los mismos resultados.  
Se busca garantizar que los resultados no dependan del entorno o del momento de ejecución.

### Control de versiones y WORM
> Cada commit debe ser una versión inmutable que pueda verificarse mediante su hash SHA-256.  
Esto refuerza la trazabilidad y permite auditar los cambios.

### Cuadernos reproducibles
> Los notebooks combinan código, resultados y texto explicativo.  
Se promueve una estructura modular y clara:  
`1. DATOS → 2. MÉTODO → 3. MÉTRICAS → 4. DISCUSIÓN`

---

## 🧩 Autoevaluación EEE

Cada notebook debe incluir una autoevaluación según el modelo **EEE-Gate**:

| Métrica | Significado | Ejemplo de aplicación |
|----------|--------------|-----------------------|
| **Exactitud** | Correctitud técnica | Hash válido, commit funcional |
| **Explicabilidad** | Claridad del proceso | Celdas ordenadas, comentarios descriptivos |
| **Economía** | Simplicidad eficiente | Código limpio, sin redundancia |

Ejemplo de registro en el notebook:
```python
EEE = {
    "Exactitud": 2,
    "Explicabilidad": 2,
    "Economía": 2,
    "Comentario": "Plantilla y hash verificados correctamente"
}
