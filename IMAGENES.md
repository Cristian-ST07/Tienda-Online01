# 📸 Guía de Imágenes - Tienda Online

## 📁 Estructura de Carpetas

```
tu-proyecto/
├── images/
│   ├── hero.jpg                    # Imagen de fondo del hero
│   ├── ropa.jpg                    # Categoría ropa
│   ├── zapatos.jpg                 # Categoría zapatos
│   ├── electronica.jpg             # Categoría electrónica
│   ├── hogar.jpg                   # Categoría hogar
│   ├── camiseta-basica.jpg         # Producto camiseta
│   ├── zapatillas-deportivas.jpg   # Producto zapatillas
│   ├── smartphone-pro.jpg          # Producto smartphone
│   ├── auriculares-inalambricos.jpg # Producto auriculares
│   ├── portatil-ultrabook.jpg      # Producto portátil
│   ├── reloj-inteligente.jpg       # Producto reloj
│   ├── product1.jpg                # Producto adicional 1
│   ├── product2.jpg                # Producto adicional 2
│   ├── product3.jpg                # Producto adicional 3
│   ├── product4.jpg                # Producto adicional 4
│   ├── product5.jpg                # Producto adicional 5
│   ├── product6.jpg                # Producto adicional 6
│   ├── product7.jpg                # Producto adicional 7
│   ├── product8.jpg                # Producto adicional 8
│   ├── product9.jpg                # Producto adicional 9
│   ├── product10.jpg               # Producto adicional 10
│   ├── product11.jpg               # Producto adicional 11
│   └── product12.jpg               # Producto adicional 12
└── [otros archivos...]
```

## 🎯 Imágenes Requeridas

### **Hero Section**
- **`hero.jpg`** - Imagen de fondo para la sección principal
  - **Tamaño recomendado**: 1920x1080px o 1600x900px
  - **Formato**: JPG
  - **Descripción**: Imagen atractiva que represente una tienda online o productos

### **Categorías**
- **`ropa.jpg`** - Imagen representativa de ropa/moda
- **`zapatos.jpg`** - Imagen de calzado
- **`electronica.jpg`** - Imagen de dispositivos electrónicos
- **`hogar.jpg`** - Imagen de productos para el hogar

### **Productos Destacados (Página Principal)**
- **`camiseta-basica.jpg`** - Camiseta básica
- **`zapatillas-deportivas.jpg`** - Zapatillas deportivas
- **`smartphone-pro.jpg`** - Smartphone
- **`auriculares-inalambricos.jpg`** - Auriculares
- **`portatil-ultrabook.jpg`** - Portátil
- **`reloj-inteligente.jpg`** - Reloj inteligente

### **Productos Adicionales (Página Productos)**
- **`product1.jpg`** hasta **`product12.jpg`** - Productos variados

## 📏 Especificaciones Técnicas

### **Tamaños Recomendados**
- **Hero**: 1920x1080px (16:9)
- **Categorías**: 400x300px (4:3)
- **Productos**: 400x400px (1:1) o 400x300px (4:3)

### **Formatos**
- **JPG**: Para fotografías de productos
- **PNG**: Para iconos o imágenes con transparencia
- **WebP**: Para mejor optimización (opcional)

### **Optimización**
- **Tamaño de archivo**: Máximo 200KB por imagen
- **Compresión**: Usar herramientas como TinyPNG o ImageOptim
- **Calidad**: Mantener buena calidad visual

## 🔧 Cómo Añadir las Imágenes

### **Paso 1: Crear la carpeta**
```bash
mkdir images
```

### **Paso 2: Descargar imágenes**
Puedes encontrar imágenes gratuitas en:
- **Unsplash** (unsplash.com)
- **Pexels** (pexels.com)
- **Pixabay** (pixabay.com)

### **Paso 3: Renombrar las imágenes**
Asegúrate de que los nombres coincidan exactamente con los especificados arriba.

### **Paso 4: Optimizar**
Comprime las imágenes para mejorar el tiempo de carga.

## 🎨 Consejos de Diseño

### **Hero Image**
- Usa una imagen que transmita confianza y profesionalidad
- Evita texto sobre la imagen (ya hay overlay)
- Colores que complementen la paleta del sitio

### **Categorías**
- Imágenes representativas de cada categoría
- Estilo consistente entre todas
- Colores vibrantes pero no abrumadores

### **Productos**
- Fondo limpio (blanco o gris claro)
- Producto centrado y bien iluminado
- Múltiples ángulos si es posible

## 🚀 Implementación

Una vez que tengas las imágenes en la carpeta `images/` con los nombres correctos, el sitio las cargará automáticamente. No necesitas hacer ningún cambio adicional en el código.

## 🔍 Verificación

Para verificar que todo funciona:
1. Abre `index.html` en tu navegador
2. Verifica que el hero muestre la imagen de fondo
3. Comprueba que las categorías muestren sus imágenes
4. Revisa que los productos tengan sus imágenes correspondientes

## 📝 Notas Importantes

- **Nombres de archivo**: Deben coincidir exactamente (sensible a mayúsculas/minúsculas)
- **Extensiones**: Usar `.jpg` o `.png` según corresponda
- **Rutas**: Las imágenes se referencian como `images/nombre.jpg`
- **Fallback**: Si una imagen no existe, se mostrará un gradiente de color

---

**¡Con estas imágenes tu tienda online se verá mucho más profesional y atractiva!** 🎉 