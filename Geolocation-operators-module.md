```javascript
import { GraphDB } from "gdb";
import { withGeolocationOperators } from "gdb/GeolocationOperators.js";

// Create an instance of GraphDB
const graphDB = new GraphDB("myDatabase");

// Extend GraphDB with geolocation operators
withGeolocationOperators(graphDB);

// Example query using geolocation operators
graphDB.map({
  query: {
    location: {
      $near: { latitude: 40.7128, longitude: -74.006, radius: 50 } // 50 km
    }
  }
}).then(({ results }) => {
  console.log("Nearby nodes:", results);
});
```