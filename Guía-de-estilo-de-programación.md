## Guía de estilo de programación
### Organización del Proyecto
- Usar arquitectura en aplicaciones Django: core, accounts, properties, visits
- Cada aplicación debe tener: models.py, views.py, urls.py, forms.py, templates. (Si es necesario para la clase que este creando)
- Evitar poner demasiada lógica en views.py, mejor usar services o utils
- Para los Templates crear una carpeta dentro de cada app

### Buenas Prácticas
- Documentar funciones con docstrings cortos
- Comentar solo lo que no sea obvio
- Mantener código en inglés (modelos, funciones) y textos visibles al usuario en español
