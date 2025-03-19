## 1. Barra de búsqueda por nombre
**Descripción:** Permite a los usuarios buscar productos por nombre mostrando los resultados en una página dedicada.

**Ubicación en el código:**  
- **Vista de búsqueda:** `views.py`, línea **591** (`SearchView`).  
- **Plantilla de resultados de búsqueda:** `templates/pages/search_results.html`.  

## 2. Newsletter
**Descripción:** Permite a los usuarios suscribirse para recibir actualizaciones y promociones a través del correo electrónico.

**Ubicación en el código:**  
- **Vista de suscripción:** `views.py`, línea **572** (`NewsletterSubscribeView`).
- **Modelo de Newsletter:** models.py, línea **153** (Newsletter)​ 

## 3. Filtros de búsqueda
**Descripción:** Proporciona opciones para que los usuarios filtren los productos por categoría, precio y orden de listado.

**Ubicación en el código:**  
- **Vista de productos con filtros:** `views.py`, línea **52** (`ProductListView`).  
- **HTML del formulario de filtros:** `templates/pages/products.html`.  

## 4. Favoritos
**Descripción:** Permite a los usuarios agregar productos a una lista de favoritos para guardarlos y acceder fácilmente a ellos más tarde.

**Ubicación en el código:**  
- **Vista que muestra los favoritos:** `views.py`, línea **231** (`FavoriteListView`).  
- **Vista para agregar/quitar favoritos:** `views.py`, línea **244** (`FavoriteToggleView`).  
- **Plantilla que muestra los favoritos guardados:** `templates/user_fav/favorites.html`.  
