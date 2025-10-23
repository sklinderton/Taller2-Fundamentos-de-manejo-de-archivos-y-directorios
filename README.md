# Taller2-Fundamentos-de-manejo-de-archivos-y-directorios 

la grabacion del video capturando la pantalla con la ejecución de los comandos se encuentra ene l siguiente enlace:
🔗 https://youtu.be/CJ3hH7FJrZU  

## 📝 Comandos del Editor **vi** - Guía de Referencia

### 📚 Tabla de Comandos Esenciales

| **Acción**                  | **Comando/Tecla**        | **Explicación**                               |
| --------------------------- | ------------------------ | --------------------------------------------- |
| Entrar en modo inserción    | `i`                      | Permite comenzar a escribir texto             |
| Salir del modo inserción    | `Esc`                    | Regresa al modo comando                       |
| Guardar y salir             | `:wq`                    | Guarda los cambios y cierra el editor         |
| Guardar sin salir           | `:w`                     | Guarda los cambios pero sigue editando        |
| Salir sin guardar           | `:q!`                    | Cierra el editor descartando cambios          |
| Mover cursor                | `↑ ↓ ← →` o `h, j, k, l` | Navegación por el texto                       |
| Borrar una línea            | `dd`                     | Elimina la línea actual                       |
| Deshacer último cambio      | `u`                      | Revierte la última acción                     |
| Buscar palabra              | `/palabra` + `Enter`     | Busca "palabra" en el texto                   |
| Siguiente coincidencia      | `n`                      | Salta a la siguiente coincidencia de búsqueda |
| Insertar al inicio de línea | `I`                      | Inserta texto al principio de la línea        |
| Insertar al final de línea  | `A`                      | Inserta texto al final de la línea            |
| Eliminar carácter           | `x`                      | Elimina el carácter bajo el cursor            |
| Copiar línea                | `yy`                     | Copia la línea actual                         |
| Pegar línea                 | `p`                      | Pega la línea copiada                         |
| Mostrar número de línea     | `:set nu`                | Muestra números de línea                      |
| Ocultar número de línea     | `:set nonu`              | Oculta números de línea                       |

---

### ⚙️ Modos de Trabajo

#### 🔧 **Modo Comando (Normal)**

* **Estado por defecto** al abrir *vi*
* **Para qué sirve:** Ejecutar comandos, navegar, eliminar texto
* **Indicador:** Sin texto especial en la parte inferior

#### ✏️ **Modo Inserción**

* **Cómo activar:** Presionar `i`, `a`, `o`, etc.
* **Para qué sirve:** Escribir y editar texto
* **Indicador:** `-- INSERT --` en la parte inferior

#### 📋 **Modo Línea de Comandos**

* **Cómo activar:** Presionar `:` desde el modo comando
* **Para qué sirve:** Ejecutar comandos avanzados
* **Ejemplos:** `:w`, `:q`, `:wq`
