# 🔌 Urban Grocers — Automatización y Pruebas de API REST

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pytest](https://img.shields.io/badge/Pytest-Testing%20Framework-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Requests](https://img.shields.io/badge/Requests-HTTP%20Client-2CA5E0?logo=python&logoColor=white)](https://requests.readthedocs.io/)

## 🎯 Objetivo del Proyecto
Automatizar la validación funcional, el manejo de errores y el cumplimiento de reglas de negocio del endpoint de creación de kits de productos (`POST /api/v1/kits`) en la API REST de **Urban Grocers**. La suite verifica la respuesta del servidor ante pruebas de valores límite, caracteres especiales, tipos de datos estrictos y parámetros faltantes mediante generación dinámica de usuarios y tokens de autenticación (`Bearer`).

---

## 🛠️ Tecnologías y Técnicas Utilizadas

- **Lenguaje de Programación:** Python 3.10+
- **Framework de Pruebas:** Pytest
- **Cliente HTTP:** Requests (validación de códigos de estado HTTP y payloads JSON)
- **Técnicas de Diseño de Pruebas:** Partición de equivalencia, análisis de valores límite (1, 511, 512 caracteres), pruebas negativas y validación de esquema/tipos de datos
- **Documentación de Referencia:** Urban Grocers API Docs (`/docs/`)
- **Control de Versiones:** Git y GitHub

---

## 📁 Estructura del Proyecto

```text
qa-project-Urban-Grocers-app-es/
├── assets/
│   └── pytest_api_execution.png   # Evidencia visual de ejecución y hallazgos de la suite
├── configuration.py               # URL base del servidor y rutas de los endpoints (/api/v1/users, /api/v1/kits)
├── data.py                        # Payloads base en formato JSON y encabezados HTTP
├── sender_stand_request.py        # Funciones HTTP modulares para creación de usuarios y envío de peticiones
├── create_kit_name_kit_test.py    # Suite de 9 casos de prueba automatizados con Pytest
├── .gitignore                     # Exclusión de entornos virtuales y archivos temporales de Git
└── README.md                      # Documentación técnica, hallazgos e instrucciones de ejecución
```

### Arquitectura y Componentes Clave

1. **`sender_stand_request.py`**:
   Encapsula las peticiones `POST` hacia la API. Gestiona el flujo previo de alta de usuario (`get_new_user_token`) para obtener dinámicamente el `authToken` e inyectarlo en el encabezado `Authorization: Bearer <token>` al crear cada kit (`post_new_client_kit`).
2. **`create_kit_name_kit_test.py`**:
   Implementa funciones auxiliares reutilizables (`get_kit_body`, `positive_assert` y `negative_assert_code_400`) para evitar duplicación de código y validar de forma limpia los códigos de respuesta (`201` vs `400`) y el cuerpo JSON devuelto.
3. **`data.py` y `configuration.py`**:
   Separan los datos de prueba y las rutas de los endpoints de la lógica de validación para facilitar su mantenimiento.

---

## 🧪 Matriz de Escenarios de Prueba (9 Tests — Campo `name`)

| # | Prueba | Condición Evaluada | Esperado | Obtenido | Estado |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | `test_create_kit_1_letter_in_name_get_success_response` | Límite inferior permitido: **1 carácter** (`"a"`). | `201` | `201` | ✅ PASS |
| 2 | `test_create_kit_511_letter_in_name_get_success_response` | Límite superior permitido: **511 caracteres**. | `201` | `201` | ✅ PASS |
| 3 | `test_create_kit_empty_name_get_error_response` | Cadena vacía: **0 caracteres** (`""`). | `400` | `201` | ❌ FAIL (Bug API) |
| 4 | `test_create_kit_512_letter_in_name_get_error_response` | Exceso de longitud: **512 caracteres**. | `400` | `201` | ❌ FAIL (Bug API) |
| 5 | `test_create_kit_has_special_symbol_in_name_get_success_response` | Caracteres especiales permitidos (`"\"№%@,"`). | `201` | `201` | ✅ PASS |
| 6 | `test_create_kit_has_spaces_in_name_get_success_response` | Cadena con espacios intermedios (`" A Aaa "`). | `201` | `201` | ✅ PASS |
| 7 | `test_create_kit_has_numbers_in_name_get_success_response` | Números enviados como cadena de texto (`"123"`). | `201` | `201` | ✅ PASS |
| 8 | `test_create_kit_no_name_get_error_response` | Ausencia del parámetro `name` en el JSON (`{}`). | `400` | `500` | ❌ FAIL (Bug API) |
| 9 | `test_create_kit_number_type_name_get_error_response` | Tipo de dato inválido: entero en lugar de string (`123`). | `400` | `201` | ❌ FAIL (Bug API) |

---

## 📊 Resumen de Resultados y Defectos Detectados

- **Total de escenarios ejecutados:** 9 pruebas (`5 passed, 4 failed in 18.41s`)
- **Cobertura positiva (100% aprobada):** El endpoint crea correctamente los kits cuando el parámetro `name` cumple con las reglas de negocio (1 a 511 caracteres, símbolos, espacios y dígitos como cadena).
- **Hallazgos críticos detectados en la API (4 defectos):**
  1. **Falta de validación de longitud mínima y máxima:** El backend devuelve `201 Created` en lugar de `400 Bad Request` al recibir una cadena vacía (`""`) o cadenas de `512` caracteres.
  2. **Falta de validación de tipo de dato:** El servidor acepta valores enteros (`123`) en el campo `name` devolviendo `201 Created` en vez de rechazar la solicitud (`400`).
  3. **Excepción no controlada (`500 Internal Server Error`):** Al enviar un cuerpo JSON vacío (`{}`) sin la clave `name`, el servidor falla con error `500` en lugar de retornar una respuesta controlada `400 Bad Request`.

![Ejecución de pruebas API en Pytest](assets/pytest_api_execution.png)

---

## 🚀 Instalación y Ejecución

### 1. Clonar el repositorio e instalar dependencias
```bash
git clone [https://github.com/miguel-almazan-qa/qa-project-Urban-Grocers-app-es.git](https://github.com/miguel-almazan-qa/qa-project-Urban-Grocers-app-es.git)
cd qa-project-Urban-Grocers-app-es
pip install pytest requests
```

### 2. Configurar la URL del servidor
Inicia el entorno de pruebas de **Urban Grocers**, abre `configuration.py` y actualiza la constante `URL_SERVICE` con la URL activa del servidor.

### 3. Ejecutar las pruebas con Pytest
- **Ejecutar toda la suite en modo detallado (recomendado):**
  ```bash
  pytest -v create_kit_name_kit_test.py
  ```
- **Ejecutar una prueba específica:**
  ```bash
  pytest -v create_kit_name_kit_test.py -k "test_create_kit_511_letter"
  ```
