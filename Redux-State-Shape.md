* This is how _StoreDash’s_ Redux state will be structured.

* It's state will be kept **normalized**, storing all entities by their IDs for easy lookups and updates.

```js
{
  session: {
    user: {
      id: 1,
      firstName: "Jane",
      lastName: "Smith",
      email: "jane.smith@email.com"
    }
  },

  stores: {
    byId: {
      1: {
        id: 1,
        userId: 1,
        name: "Jane's Art Shop",
        logoUrl: "/uploads/logo1.png",
        themeColor: "#aabbcc",
        description: "Handmade art and prints.",
        created_at: "2025-07-29T10:00:00Z"
      }
      // more stores here (for multi-store support, or just one per user)
    },
    allIds: [1]
  },

  products: {
    byId: {
      101: {
        id: 101,
        storeId: 1,
        title: "Watercolor Print",
        description: "A beautiful A4 watercolor print.",
        price: 25.00,
        imageUrl: "/uploads/art1.png",
        tags: [201, 202], // tag IDs
        inStock: true,
        created_at: "2025-07-29T11:00:00Z"
      }
      // more products here...
    },
    allIds: [101, /* ...more product IDs */]
  },

  orders: {
    byId: {
      301: {
        id: 301,
        storeId: 1,
        buyerName: "Emily Green",
        buyerEmail: "emily@email.com",
        status: "pending",
        totalPrice: 25.00,
        products: [101], // array of product IDs
        created_at: "2025-07-29T12:00:00Z"
      }
      // more orders here...
    },
    allIds: [301, /* ...more order IDs */]
  },

  tags: {
    byId: {
      201: { id: 201, name: "art" },
      202: { id: 202, name: "print" }
      // more tags...
    },
    allIds: [201, 202 /* ...more tag IDs */]
  },

  ui: {
    loading: false,
    error: null,
    notifications: []
  },

  selectedProduct: {
    id: 101,
    storeId: 1,
    title: "Watercolor Print",
    description: "A beautiful A4 watercolor print.",
    price: 25.00,
    imageUrl: "/uploads/art1.png",
    tags: [201, 202],
    inStock: true,
    created_at: "2025-07-29T11:00:00Z"
  },

  selectedOrder: {
    id: 301,
    storeId: 1,
    buyerName: "Emily Green",
    buyerEmail: "emily@email.com",
    status: "pending",
    totalPrice: 25.00,
    products: [101],
    created_at: "2025-07-29T12:00:00Z"
  }
}
