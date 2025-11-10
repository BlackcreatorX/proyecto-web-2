
#  Proyecto Web: GOTY Awards

Este proyecto es una página web temática sobre los **"Game of the Year (GOTY)"**, creada como práctica de diseño web responsivo.  
Incluye un menú lateral colapsable, una página principal con los **últimos 10 ganadores del GOTY**, y un sistema de inicio de sesión básico con validación en JavaScript.

---

##  Estructura del proyecto

```

 goty-awards/
├── index.html          → Página principal (lista de ganadores)
├── login.html          → Página de inicio de sesión
├── styles.css          → Hoja de estilos personalizada
└── README.md           → Documentación del proyecto

```

---

##  Descripción general

La página principal presenta los **10 últimos ganadores del GOTY**, mostrando su título, año y una breve descripción.  
El diseño utiliza **Bootstrap 5** para lograr una experiencia **responsiva** en dispositivos móviles y de escritorio.

### ✨ Secciones principales:
- **Header:** título principal “GOTY Awards”.
- **Menú lateral (offcanvas):** contiene navegación y botón de cerrar sesión.
- **Contenido principal:** tarjetas con los ganadores del GOTY.
- **Footer:** créditos del sitio.
- **Login page:** acceso al contenido protegido con validación básica.

---

##  Tecnologías utilizadas

- **HTML5**  
- **CSS3**  
- **Bootstrap 5.3.2**  
- **JavaScript (ES6)**  

El sitio utiliza componentes de Bootstrap como:
- `offcanvas` para el menú lateral colapsable.  
- `container`, `row`, y `col` para la distribución del contenido.  
- Clases utilitarias (`mb-*`, `p-*`, `text-*`, `bg-*`, etc.) para espaciado y estilos.

---

##  Sistema de Login

El acceso al `index.html` está protegido mediante **validación local con JavaScript**.  
Si el usuario intenta ingresar directamente sin iniciar sesión, será redirigido a `login.html`.

###  Credenciales de prueba:
```

Usuario: [admin@goty.com](mailto:admin@goty.com)
Contraseña: goty2025

```

Una vez validado, el sistema guarda el estado de sesión en `localStorage`.  
El usuario puede cerrar sesión desde el menú lateral, lo cual borra la sesión y lo redirige al login.

---

##  Diseño responsivo

El diseño se adapta automáticamente a:
- **Teléfonos y tablets:** el menú se oculta y puede abrirse mediante un botón.  
- **Escritorio:** el menú lateral se muestra accesible y el contenido se ajusta en un grid limpio.

Se usaron:
- **Bootstrap grid system**  
- **Clases de espaciado (`mt-`, `mb-`, `p-`)**  
- **Media Queries personalizadas** en `styles.css`

---

##  Personalización visual

- Fondo con imagen temática de videojuegos.  
- Colores oscuros (`#111`, `#222`) con detalles dorados (`#ffc107`) para dar una estética de premios.  
- Tipografía moderna con alto contraste.  
- Efectos de sombra y bordes redondeados.

---

##  Créditos

Proyecto desarrollado como práctica para el **Parcial de Diseño Web Responsivo**.  
Autor: *Carlos Gustavo Valladares Corral*  
Tema: *"GOTY Awards – Los mejores videojuegos de la década"*

---

##  Instrucciones de uso

1. Abre el archivo `login.html` en tu navegador.  
2. Ingresa las credenciales de prueba:  
   - **Usuario:** `admin@goty.com`  
   - **Contraseña:** `goty2025`  
3. Una vez dentro, podrás navegar por los ganadores del GOTY.  
4. Para salir, usa el botón **"Cerrar sesión"** en el menú lateral.

---

##  Vista previa

*(Puedes incluir capturas de pantalla del login y de la página principal en esta sección si se requiere en la entrega)*

---

##  Conclusión

El proyecto cumple con los requisitos del parcial:
- Estructura modular y clara.  
- Menú lateral colapsable funcional en móvil y escritorio.  
- Estilos personalizados y bien organizados.  
- Uso correcto de `padding`, `margin`, `background-image`, y `selectores globales`.  
- Diseño visual coherente con la temática GOTY.

---
