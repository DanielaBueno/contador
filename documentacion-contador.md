# 📊 Aplicación de Contador Personal

## Descripción

Una aplicación web minimalista que permite crear y gestionar múltiples contadores personalizados. Ideal para llevar el seguimiento de diferentes métricas, objetivos o cualquier cosa que necesites contar en tu día a día.

## ¿Qué hace la aplicación?

La aplicación te permite:

- **Crear múltiples contadores**: Puedes tener tantos contadores como necesites, cada uno con su propio nombre personalizado
- **Incrementar y decrementar**: Cada contador tiene botones (+) y (-) para ajustar su valor
- **Resetear contadores**: Puedes volver cualquier contador a cero con un solo clic
- **Eliminar contadores**: Cuando ya no necesites un contador, puedes eliminarlo
- **Persistencia de datos**: Todos tus contadores se guardan automáticamente en el navegador, por lo que no perderás tu información al cerrar la página

## Tecnologías Utilizadas

### HTML5
- Estructura semántica del documento
- Formularios para entrada de datos
- Meta tags para responsive design

### CSS3
- **Flexbox**: Para el layout y alineación de elementos
- **Gradientes**: Fondo degradado atractivo
- **Animaciones**: Transiciones suaves y efectos hover
- **Media Queries**: Diseño responsive que se adapta a diferentes tamaños de pantalla
- **Variables CSS personalizadas**: Para mantener consistencia en colores y estilos
- **Box Shadow**: Efectos de profundidad en las tarjetas

### JavaScript Vanilla (ES6+)
- **LocalStorage API**: Para persistencia de datos en el navegador
- **Array Methods**: `map()`, `filter()`, `find()` para manipulación de datos
- **Template Literals**: Para generar HTML dinámico
- **Arrow Functions**: Sintaxis moderna de JavaScript
- **Event Listeners**: Para manejar interacciones del usuario

## Características Técnicas

### Almacenamiento Local
La aplicación utiliza `localStorage` del navegador para guardar:
- Lista de contadores con sus nombres y valores
- ID autoincremental para identificar cada contador
- Los datos persisten incluso después de cerrar el navegador

### Estructura de Datos
Cada contador se almacena como un objeto con:
```javascript
{
  id: Number,      // Identificador único
  name: String,    // Nombre del contador
  value: Number    // Valor actual
}
```

### Funciones Principales

1. **addCounter()**: Crea un nuevo contador
2. **increment(id)**: Aumenta el valor en 1
3. **decrement(id)**: Disminuye el valor en 1
4. **reset(id)**: Reinicia el contador a 0
5. **deleteCounter(id)**: Elimina un contador
6. **renderCounters()**: Actualiza la interfaz visual
7. **saveCounters()**: Guarda el estado en localStorage
8. **loadCounters()**: Carga el estado desde localStorage

## Diseño y UX

### Paleta de Colores
- **Fondo principal**: Gradiente violeta (#667eea → #764ba2)
- **Botón incrementar**: Verde (#51cf66)
- **Botón decrementar**: Rojo (#ff6b6b)
- **Botón agregar**: Violeta (#667eea)
- **Tarjetas**: Blanco con sombras

### Responsive Design
- Se adapta a pantallas móviles (< 480px)
- Ajusta tamaños de fuente y botones automáticamente
- Layout flexible que funciona en cualquier dispositivo

### Animaciones
- Efecto de entrada (slide-in) al crear contadores
- Transiciones suaves en botones al hacer hover
- Escalado en botones al hacer clic
- Sombras dinámicas para feedback visual

## Ventajas de la Implementación

✅ **Sin dependencias**: No requiere librerías externas, todo es código nativo  
✅ **Ligero**: Un solo archivo HTML de ~8KB  
✅ **Offline-first**: Funciona sin conexión a internet  
✅ **Rápido**: Carga instantánea y respuesta inmediata  
✅ **Mantenible**: Código limpio y bien estructurado  
✅ **Portable**: Se puede usar en cualquier navegador moderno  

## Requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- JavaScript habilitado
- Soporte para localStorage (todos los navegadores modernos)

## Uso

1. Abre el archivo `contador.html` en tu navegador
2. Escribe el nombre de tu contador en el campo de texto
3. Haz clic en "Agregar" o presiona Enter
4. Usa los botones circulares para incrementar (+) o decrementar (-)
5. Presiona "Resetear a 0" para volver el contador a cero
6. Presiona "Eliminar" para borrar un contador

## Posibles Mejoras Futuras

- Exportar/importar contadores en JSON
- Establecer metas u objetivos para cada contador
- Gráficas de histórico
- Categorías o grupos de contadores
- Temas de color personalizables
- Sincronización en la nube
- Estadísticas y reportes

## Autor

Aplicación creada para uso personal y aprendizaje de tecnologías web.

---

**Fecha de creación**: Marzo 2026  
**Versión**: 1.0
