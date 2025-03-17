Estas reglas establecen convenciones básicas para el desarrollo del proyecto, asegurando coherencia y facilidad de mantenimiento sin ser demasiado estrictas.  

### 1. Reglas para Modelos  
- Cada modelo debe heredar de `models.Model`.  
- Los nombres de las clases de los modelos deben seguir el formato PascalCase.  
- Siempre definir un campo `id` si no se usa el predeterminado de Django.  
- Utilizar `__str__()` para representar modelos de forma legible en el panel de administración.  

### 2. Reglas para Vistas  
- Cada vista debe estar en `views.py` dentro de su respectiva aplicación.  
- Se recomienda usar views basadas en funciones (FBV), pero si es necesario, pueden usarse views basadas en clases (CBV).  
- Si una vista necesita datos de la base de datos, debe obtenerlos mediante los modelos y no directamente desde la base de datos.  

### 3. Reglas para Rutas (URLs)  
- Cada URL debe estar definida en `urls.py`.  
- Se recomienda usar `path()` en lugar de `re_path()`, a menos que sea estrictamente necesario.  
- Mantener nombres de rutas en `snake_case`.  

### 4. Reglas para Templates  
- Todos los templates deben estar en la carpeta `templates/`.  
- Se recomienda extender `base.html` para mantener un diseño uniforme.  

### 5. Otras Consideraciones  
- El código debe mantenerse limpio y organizado.  
- Si se hace un `push` con cambios que no sigan estas reglas, se pedirá que se corrijan antes de ser aceptados.  
