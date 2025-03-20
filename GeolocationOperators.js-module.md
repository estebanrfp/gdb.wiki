```javascript
import { GraphDB } from "./GraphDB.js";
import { withGeolocationOperators } from "./GeolocationOperators.js";

// Crear una instancia de GraphDB
const graphDB = new GraphDB("myDatabase");

// Extender GraphDB con operadores de geolocalización
withGeolocationOperators(graphDB);

// Ejemplo de consulta con operadores de geolocalización
graphDB.map({
  query: {
    location: {
      $near: { latitude: 40.7128, longitude: -74.006, radius: 50 } // 50 km
    }
  }
}).then(({ results }) => {
  console.log("Nodos cercanos:", results);
});
```