# 🛍️ Tienda Online - Demo Estático

Un sitio web estático que simula una tienda online completa, desarrollado como ejemplo para mostrar habilidades de desarrollo frontend.

## 📋 Descripción

Este proyecto es una demostración de una tienda online completamente funcional en términos de interfaz de usuario. Incluye todas las características visuales y de interacción que esperarías encontrar en una tienda online real, pero sin funcionalidad de backend.

## ✨ Características

### 🎨 Diseño Moderno
- Interfaz limpia y profesional
- Diseño responsive (adaptable a móviles)
- Paleta de colores moderna y atractiva
- Tipografía legible (Inter)

### 🛒 Funcionalidades de Tienda
- **Header con navegación**: Logo, barra de búsqueda, carrito de compras
- **Menú de categorías**: Navegación principal con categorías de productos
- **Sección hero**: Banner principal con llamada a la acción
- **Categorías destacadas**: Tarjetas con diferentes categorías de productos
- **Productos**: Grid de productos con precios, descripciones y botones de compra
- **Características de la tienda**: Sección que destaca los beneficios
- **Footer completo**: Información de contacto y enlaces útiles

### 📱 Responsive Design
- Optimizado para dispositivos móviles
- Diseño adaptable a tablets y escritorio
- Navegación móvil funcional

### 🎯 Interactividad
- Botones de "Añadir al Carrito" funcionales
- Contador de carrito que se actualiza
- Barra de búsqueda interactiva
- Efectos hover en elementos

## 🚀 Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos modernos con Grid y Flexbox
- **JavaScript**: Interactividad básica
- **Font Awesome**: Iconos
- **Google Fonts**: Tipografía Inter

## 📁 Estructura del Proyecto

```
tienda-online-demo/
├── index.html          # Página principal
├── README.md           # Documentación
├── assets/
│   ├── css/
│   │   └── style.css   # Estilos del tema original (no utilizado)
│   ├── js/
│   ├── images/
│   └── vendors/
└── [archivos del tema WordPress original]
```

## 🎨 Paleta de Colores

- **Primario**: #3498db (Azul)
- **Secundario**: #2c3e50 (Azul oscuro)
- **Acento**: #e74c3c (Rojo)
- **Texto**: #333 (Gris oscuro)
- **Fondo claro**: #f8f9fa (Gris muy claro)

## 📱 Secciones del Sitio

1. **Top Bar**: Información de contacto y promociones
2. **Header**: Logo, búsqueda y acciones del usuario
3. **Navegación**: Menú principal con categorías
4. **Hero**: Banner principal con mensaje de marketing
5. **Categorías**: Tarjetas de categorías populares
6. **Productos**: Grid de productos destacados
7. **Características**: Beneficios de la tienda
8. **Footer**: Información de contacto y enlaces

## 🔧 Instalación y Uso

1. **Clona o descarga** el repositorio
2. **Abre** `index.html` en tu navegador
3. **¡Listo!** El sitio está completamente funcional

No se requiere servidor web ni configuración adicional.

## 📝 Personalización

### Cambiar Colores
Modifica las variables CSS en la sección `:root` del archivo `index.html`:

```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2c3e50;
    --accent-color: #e74c3c;
    /* ... */
}
```

### Añadir Productos
Para añadir más productos, copia y modifica la estructura del `product-card`:

```html
<div class="product-card">
    <div class="product-image">
        <i class="fas fa-[icono]"></i>
    </div>
    <div class="product-info">
        <h3 class="product-title">Nombre del Producto</h3>
        <div class="product-price">99,99 €</div>
        <p class="product-description">Descripción del producto...</p>
        <button class="add-to-cart">Añadir al Carrito</button>
    </div>
</div>
```

## 🌐 Despliegue

Este sitio estático se puede desplegar en cualquier servicio de hosting:

- **GitHub Pages**: Sube el repositorio y activa GitHub Pages
- **Netlify**: Arrastra la carpeta del proyecto
- **Vercel**: Conecta tu repositorio de GitHub
- **Cualquier servidor web**: Sube los archivos al directorio raíz

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request para sugerir mejoras.

## 📞 Contacto

- **Email**: info@tiendaonline.com (demo)
- **GitHub**: [Tu usuario de GitHub]

---

**Nota**: Este es un proyecto de demostración. No es una tienda real y no procesa pagos reales. 