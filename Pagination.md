Método `map` con todas las funcionalidades integradas (operadores avanzados, paginación, tiempo real y ordenamiento):

### Características Principales:
1. **Búsquedas Complejas**  
```javascript
// Operadores lógicos combinados
db.map({
  $and: [
    { price: { $gt: 100 } },
    { $or: [
      { category: 'electronics' },
      { tags: { $in: ['premium'] } }
    ]}
  ]
});
```

2. **Paginación con Rendimiento**  
```javascript
// Paginación clásica
db.map({}, { $skip: 20, $limit: 10, field: 'name' });
```

3. **Tiempo Real Inteligente**  
```javascript
// Monitorizar cambios con límite
const subscription = db.map(
  { status: 'active' },
  { 
    $limit: 5, 
    realtime: true, 
    field: 'lastActivity', 
    order: 'desc' 
  },
  (items) => console.log('Top 5 activos:', items)
);

// Desuscribirse
subscription.unsubscribe();
```

4. **Ordenamiento Avanzado**  
```javascript
// Ordenar por fechas
db.map({}, { field: 'createdAt', order: 'asc' });
```

5. **Manejo de Tipos**  
```javascript
// Búsqueda por texto (case-insensitive)
db.map({ title: { $text: 'urgente' } });
```

### Mejoras Clave:
1. **Validación Automática:**  
   - Convierte `$skip` y `$limit` a números  
   - Maneja valores negativos/incorrectos  

2. **Optimización de Memoria:**  
   - Usa `JSON.stringify` para comparaciones rápidas  
   - Elimina duplicados en actualizaciones  

3. **API Consistente:**  
   - Mismo método para todos los casos de uso  
   - Retorno polimórfico (array/objeto)  

4. **Seguridad de Tipos:**  
   - Protege contra `undefined`/`null`  
   - Validación estricta de operadores  