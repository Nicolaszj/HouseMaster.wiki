# Logo
<img width="379" height="375" alt="image" src="https://github.com/user-attachments/assets/81a34048-70ea-4265-9ccb-ef4d8869f6fe" />

# Modelo verbal definitivo 
## Descripción del Proyecto 
El proyecto "HouseMaster" consiste en el desarrollo de una aplicación web para la gestión y promoción de bienes raíces. La plataforma permitirá a la empresa HouseMaster presentar su catálogo de propiedades (casas, apartamentos, etc.) disponibles para venta o alquiler. El sistema se dividirá en dos secciones principales: una sección pública para el usuario final y una sección de administración privada para el personal de la empresa. La aplicación será desarrollada utilizando el framework Django con una base de datos SQLite3. 

## Alcance del Proyecto
El alcance del proyecto se define por las siguientes características: 
- Sección del Usuario Final: 
Permitirá a los visitantes navegar y visualizar el listado completo de propiedades. 
Ofrecerá herramientas de búsqueda y filtrado para que los usuarios encuentren propiedades según sus criterios (ej. nombre, ubicación, precio). 
Los usuarios podrán ver los detalles de cada propiedad, pero no podrán crearlas, modificarlas ni borrarlas. 
- Sección del Administrador: 
Requerirá un sistema de autenticación (Login) para garantizar el acceso restringido al personal autorizado. 
Permitirá a los administradores (agentes) de las propiedades, las funcionalidades tradicionales de crear, editar y borrar. 
Las vistas y paneles de esta sección serán diferentes a las de la sección pública, con un diseño enfocado en la gestión de datos. 
- Funcionalidades Adicionales: 
El proyecto incluirá la implementación de al menos "4 funcionalidades interesantes" que aporten valor más allá de las operaciones básicas.

## Actores Involucrados
Los principales actores que interactuarán con el sistema son: 
- Usuario Final: Personas interesadas en comprar o alquilar una propiedad. Su principal objetivo es consultar la oferta disponible y encontrar inmuebles que se ajusten a sus necesidades. Este actor no necesita iniciar sesión y solo tiene permisos de lectura. 
- Administrador: Empleado o agente de HouseMaster responsable de mantener el catálogo de propiedades actualizado. Este actor debe iniciar sesión para acceder a las funciones de gestión, que incluyen la creación, edición y eliminación de las propiedades listadas en la plataforma. 

## Beneficio de la Propuesta 
La implementación de la plataforma web "HouseMaster" traerá los siguientes beneficios: 
- Para la Inmobiliaria (HouseMaster): Centralizará la gestión de su portafolio de propiedades en una única plataforma, optimizando la eficiencia y reduciendo errores manuales. Además, ampliará su alcance de mercado al tener una vitrina digital disponible 24/7, lo que potenciará la captación de nuevos clientes. 
- Para el Cliente (Usuario Final): Facilitará el proceso de búsqueda de vivienda al ofrecer una herramienta intuitiva y accesible desde cualquier lugar. Permitirá a los potenciales clientes filtrar propiedades según sus intereses y acceder a información detallada de forma inmediata, ahorrándoles tiempo y esfuerzo. 

# Diagrama de clases 
<img width="1133" height="510" alt="image" src="https://github.com/user-attachments/assets/72037169-4174-49f4-9c1b-f16d3e479682" />

# Diagrama de arquitectura
<img width="648" height="391" alt="image" src="https://github.com/user-attachments/assets/d8032d34-19aa-46d8-a08f-50e6a4b87611" />

# Implementación en Django 
## Repartición de clases a programar
- Cliente & Agente: Nicolás Zapata
- Propiedad & Visita: Samuel López
- Pago & Contacto: Santiago Sanchez

## Roles del equipo
- Arquitecto: Nicolás Zapata
- Desarrolladores: Santiago Lara & Samuel López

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