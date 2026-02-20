# Tareas propuestas tras la revisión del código base

## 1) Corrección de error tipográfico
**Problema detectado:** el título del README está en minúsculas y formato de identificador (`# clase-devops`), lo que se ve como nombre técnico de repositorio en lugar de título legible para usuarios.

**Tarea propuesta:** actualizar el encabezado principal a un título editorial (por ejemplo, `# Clase DevOps`) y revisar subtítulos para mantener consistencia de estilo.

**Criterio de aceptación:**
- El README inicia con un título legible para personas, consistente con el nombre del proyecto.
- Los encabezados usan una convención uniforme (capitalización y acentos).

---

## 2) Corrección de una falla funcional
**Problema detectado:** `sumar(a, b)` no valida tipos. Si recibe strings (`"2"`, `"3"`) concatena (`"23"`) en lugar de sumar numéricamente.

**Tarea propuesta:** reforzar `sumar(a, b)` con validación de tipos numéricos (`int`/`float`) y lanzar una excepción clara (`TypeError`) ante tipos inválidos.

**Criterio de aceptación:**
- `sumar(2, 3)` devuelve `5`.
- `sumar(2.5, 1.5)` devuelve `4.0`.
- `sumar("2", "3")` lanza `TypeError` con mensaje entendible.

---

## 3) Corrección de discrepancia en documentación
**Problema detectado:** el pipeline etiqueta un paso como "Ejecutar pruebas", pero el comando ejecuta solo un archivo específico (`python tests/test_calculadora.py`), no una ejecución global/discovery de pruebas.

**Tarea propuesta:** alinear nombre y comportamiento del paso de CI:
- O bien cambiar el comando a `python -m unittest discover -s tests -p 'test_*.py'`.
- O bien renombrar el paso para reflejar que corre un único archivo.

**Criterio de aceptación:**
- Nombre del paso y comando describen lo mismo.
- Si se agregan nuevas pruebas bajo `tests/`, el pipeline las ejecuta automáticamente (si se elige discovery).

---

## 4) Mejora de pruebas
**Problema detectado:** la suite actual cubre solo dos casos básicos de suma y no incluye casos límite ni entradas inválidas.

**Tarea propuesta:** ampliar `tests/test_calculadora.py` con pruebas para:
- Ceros y números grandes.
- Flotantes.
- Tipos inválidos (comprobando excepción, tras la corrección de la tarea 2).

**Criterio de aceptación:**
- La suite incluye casos positivos y negativos.
- Se valida el contrato de tipos de la función.
- La ejecución de pruebas en CI permanece verde.
