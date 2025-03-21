# Geolocation Operators in GraphDB
![image](https://github.com/user-attachments/assets/1bdc3856-c780-47e2-8b15-7dcb66946ad9)

This document explains the purpose of geolocation operators (`$near` and `$bbox`) in `GraphDB` and provides examples of how to use them effectively. These operators are designed to simplify queries involving geographic data, such as finding nodes near a specific location or within a defined area.

---

## **Purpose of Geolocation Operators**

Geolocation operators allow you to filter nodes based on their geographic coordinates (latitude and longitude). These operators are particularly useful for applications that involve maps, location-based services, or spatial data analysis.

### **Key Use Cases**
1. **Find Nearby Nodes**: Identify nodes within a certain radius of a given location.
2. **Filter by Area**: Retrieve nodes within a rectangular bounding box.
3. **Real-Time Location Queries**: Dynamically query nodes based on the user's current location.

---

## Installl

```javascript
import { GraphDB } from "gdb";
import { withGeolocationOperators } from "gdb/GeolocationOperators.js";

// Create an instance of GraphDB
const graphDB = new GraphDB("myDatabase");

// Extend GraphDB with geolocation operators
withGeolocationOperators(db);
```

## **Operator Details**

### 1. `$near`
The `$near` operator finds nodes whose geographic coordinates are within a specified radius (in kilometers) of a given point.

#### **Syntax**
const { results } = await db.map({
  query: {
    location: {
      $near: { latitude: 40.7128, longitude: -74.006, radius: 50 } // 50 km
    }
  }
})

console.log("Nearby nodes:", results);

```javascript
{
  location: {
    $near: { latitude: number, longitude: number, radius: number }
  }
}
```

#### **Example 1: Find Restaurants Near a User**
Suppose you have a database of restaurants, and each node contains the restaurant's name and coordinates:
```javascript
await db.put({ name: "Restaurant A", latitude: 40.7128, longitude: -74.006 });
await db.put({ name: "Restaurant B", latitude: 40.7306, longitude: -73.9352 });
await db.put({ name: "Restaurant C", latitude: 40.6501, longitude: -73.9496 });
```

To find restaurants within 10 km of a user's location:
```javascript
const userLocation = { latitude: 40.7128, longitude: -74.006 };
const { results } = await db.map({
  query: {
    location: {
      $near: { ...userLocation, radius: 10 } // Radius in kilometers
    }
  }
});
console.log("Nearby restaurants:", results);
```

#### **Example 2: Real-Time Search**
If the user's location changes dynamically, you can update the query:
```javascript
navigator.geolocation.getCurrentPosition(async (position) => {
  const userLocation = {
    latitude: position.coords.latitude,
    longitude: position.coords.longitude
  };
  const { results } = await db.map({
    query: {
      location: {
        $near: { ...userLocation, radius: 5 } // Find nodes within 5 km
      }
    }
  });
  console.log("Updated nearby nodes:", results);
});
```

---

### 2. `$bbox`
The `$bbox` operator finds nodes whose geographic coordinates fall within a rectangular bounding box defined by minimum and maximum latitude and longitude values.

#### **Syntax**
```javascript
{
  location: {
    $bbox: {
      minLat: number, maxLat: number,
      minLng: number, maxLng: number
    }
  }
}
```

#### **Example 1: Filter Nodes in a City**
Suppose you want to find all nodes within the boundaries of New York City:
```javascript
const newYorkBounds = {
  minLat: 40.4774, maxLat: 40.9176,
  minLng: -74.2591, maxLng: -73.7004
};
const { results } = await db.map({
  query: {
    location: {
      $bbox: newYorkBounds
    }
  }
});
console.log("Nodes in New York City:", results);
```

#### **Example 2: Dynamic Area Selection**
You can dynamically adjust the bounding box based on user input or other conditions:
```javascript
const dynamicBounds = {
  minLat: 40.700, maxLat: 40.800,
  minLng: -74.020, maxLng: -73.980
};
const { results } = await db.map({
  query: {
    location: {
      $bbox: dynamicBounds
    }
  }
});
console.log("Nodes in the selected area:", results);
```

---

## **Combining Operators with Other Filters**

You can combine geolocation operators with other query filters to refine your results.

#### **Example: Find Restaurants in a Specific Area**
Find restaurants within a bounding box and filter by a specific property (e.g., cuisine type):
```javascript
const bounds = {
  minLat: 40.700, maxLat: 40.800,
  minLng: -74.020, maxLng: -73.980
};
const { results } = await db.map({
  query: {
    location: {
      $bbox: bounds
    },
    cuisine: "Italian" // Additional filter
  }
});
console.log("Italian restaurants in the area:", results);
```

---

## **Real-Time Updates with Callbacks**

You can use real-time updates to monitor changes in the dataset dynamically.

#### **Example: Monitor Nearby Nodes**
Track nearby nodes as the dataset changes:
```javascript
navigator.geolocation.getCurrentPosition(async (position) => {
  const userLocation = {
    latitude: position.coords.latitude,
    longitude: position.coords.longitude
  };
  await db.map({
    query: {
      location: {
        $near: { ...userLocation, radius: 10 }
      }
    },
    realtime: true // Enable real-time updates
  }, (newResults) => {
    console.log("Updated nearby nodes:", newResults);
  });
});
```

---

## **Advanced Use Cases**

### 1. **Find Nearest Node**
Use `$near` with a small radius to find the single nearest node:
```javascript
const userLocation = { latitude: 40.7128, longitude: -74.006 };
const { results } = await db.map({
  query: {
    location: {
      $near: { ...userLocation, radius: 1 } // Small radius
    }
  },
  $limit: 1 // Limit to one result
});
console.log("Nearest node:", results[0]);
```

### 2. **Cluster Analysis**
Group nodes into clusters based on their proximity:
```javascript
const clusterCenters = [
  { latitude: 40.7128, longitude: -74.006 },
  { latitude: 40.7306, longitude: -73.9352 }
];
for (const center of clusterCenters) {
  const { results } = await db.map({
    query: {
      location: {
        $near: { ...center, radius: 5 }
      }
    }
  });
  console.log(`Nodes near ${center.latitude}, ${center.longitude}:`, results);
}
```

---

Visit the following link to see the geolocation example: [Geolocation with GraphDB](https://estebanrfp.github.io/gdb/examples/geo.html)

## **Conclusion**

The geolocation operators (`$near` and `$bbox`) provide powerful tools for querying spatial data in `GraphDB`. They enable you to:
- Find nodes near a specific location.
- Filter nodes within a defined area.
- Combine geolocation queries with other filters for more precise results.
- Enable real-time updates for dynamic datasets.

These operators are ideal for applications like mapping services, logistics, social networks, and location-based games. By leveraging these operators, you can build robust and efficient location-aware applications.