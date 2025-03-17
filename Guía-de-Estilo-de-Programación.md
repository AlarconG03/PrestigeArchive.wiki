Esta guía establece buenas prácticas para el desarrollo del proyecto, asegurando un código claro y fácil de mantener, sin ser demasiado estricta.  

### 1. Estructura del Código 
- **Indentación:** Se recomienda usar 4 espacios por nivel de indentación (siguiendo PEP 8).  
- **Longitud de líneas:** Intentar no superar 100 caracteres por línea.  
- **Comentarios:** Incluir comentarios cuando sea necesario, especialmente en partes complejas del código.  

### 2. Nombres de Variables y Funciones  
- **Variables y funciones:** Usar nombres descriptivos en snake_case (`nombre_variable`).  
- **Clases:** Usar PascalCase (`NombreClase`).  
- **Constantes:** Se recomienda escribirlas en MAYÚSCULAS_CON_GUIONES_BAJOS (`MI_CONSTANTE`).  

### 3. Organización del Código  
- **Importaciones:** Mantener un orden lógico:  
  - Librerías estándar de Python.  
  - Librerías de terceros.  
  - Módulos internos del proyecto.  

- **Funciones y clases bien organizadas:** No es obligatorio documentar cada una, pero si una función es compleja, se recomienda un docstring corto para explicarla.  

### 4. Manejo de Errores  
- **Evitar capturas de errores demasiado generales:** En lugar de `except Exception:`, tratar de manejar errores específicos.  
- **Usar logging cuando sea útil:** No es obligatorio, pero en partes críticas es mejor registrar errores en logs en lugar de imprimirlos en consola.  
