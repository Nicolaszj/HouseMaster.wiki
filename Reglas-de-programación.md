## Reglas de programación
### Reglas para Modelos
- Mantener los nombres de campos en inglés (title, price, created_at)
- Evitar lógica de negocio dentro del modelo
### Reglas para Vistas (Views)
- El código de una vista debe ser corto
- Todas las vistas que muestren contenido deben renderizar un template
- Si una vista requiere login, usar el decorador @login_required
### Reglas para Rutas (URLs)
- Cada aplicación debe tener su propio urls.py
- Las rutas deben estar nombradas (name="property_list", name="visit_create")
### Reglas para Templates
- Todos los templates deben ser HTML
- Los textos visibles al usuario deben estar en español, pero el código en inglés