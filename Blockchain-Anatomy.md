# Overview

A [block transaction](#block-transaction) is the act of adding a [block](#block) to the [block chain](#block-chain).  This will contain some collection of [orders](#order) which represent the [chain of custody](#chain-of-custody) for some [item](#item) or [service](#service) type.

The process of adding a [block](#block) to the [block chain](#block-chain) is managed by the [back end](back-end).  

# Components

![components](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-component-overview.png)

# Behaviors

# Front End

## UI

### Admin Panel

### Merchant Portal

### Mobile Client

# Back End

## Block Chain

### Block Transaction

---

The [block transaction](#block-transaction) represents the [block](#block) to be added to the [block chain](#block-chain).

The [block transaction](#block-transaction) has the following properties:

- [id](#id-block-transaction)
- [index](#index)
- [timestamp](#timestamp-block-transaction)
- [previous hash](#previous-hash)
- [hash](#hash)
- [payload](#payload)

![block-transaction](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-transaction.png)

### ID Block Transaction

---

The [ID](#id-block-transaction) is the unique identifier for the [block transaction](#block-transaction).

### Index

---

The [index](#index) represents the position of the [block transaction](#block-transaction) in the [block chain](#block-chain).

### Timestamp Block Transaction

---

The [timestamp](#timestamp-block) marks the date and time of the [block](#block) creation.

### Previous Hash

---

The [previous hash](#previous-hash) holds the [hash](#hash) value of the previous [block transaction](#block-transaction).

### Hash

---

The [hash](#hash) value is the **hash** functional output of the following [block](#block) properties:

- [index](#index)
- [timestamp](#timestamp)
- [data](#data)
- [previous hash](#previous-hash)

### Payload

---

The [payload](#payload) holds the [data](#data) to be stored to the [block chain](#block-chain).

The [payload](#payload) has the following properties:

- [id](#id-payload)
- [timestamp](#timestamp-payload)
- [data](#data)

![block-payload](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-payload.png)

### ID Payload

---

The [ID](#id-payload) is the unique identifier for the [payload](#payload).

### Timestamp Payload

---

The [timestamp](#timestamp-payload) marks the date and time of the [payload](#payload) creation.

### Data

---

The [data](#data) holds the [order](#order) list to be stored to the [block chain](#block-chain).

The [data](#data) has the following properties:

- [id](#id-data)
- [timestamp](#timestamp-data)
- [orders](#order)

![block-data](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-data.png)

### ID Data

---

The [ID](#id-data) is the unique identifier for the [data](#data).

### Timestamp Data

---

The [timestamp](#timestamp-data) marks the date and time of the [data](#data) creation.

### Order

---

The [order](#order) is a collection of [items](#item) and / or [services](#service) to be stored to the [block chain](#block-chain).

The [order](#order) has the following properties:

- [id](#id-order)
- [timestamp](#timestamp-order)
- [type](#type)
- [status](#status)
- [items](#item)
- [services](#service)

![block-order](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-order.png)

### Item

---

The [item](#item) represents some item type, such as inventory, retail, or wholesale.

The [item](#item) has the following properties:

- [id](#id-item)
- [name](#name-item)
- [description](#description-item)
- [quantity](#quantity-item)
- [price](#price-item)
- [status](#status-item)

![block-item](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-item.png)

### Service

The [service](#service) represents some service type, such as clean up, construction, or delivery.

The [service](#service) has the following properties:

- [id](#id-service)
- [name](#name-service)
- [description](#description-service)
- [quantity](#quantity-service)
- [price](#price-service)
- [status](#status-service)

---

![block-service](https://github.com/hunteryavitz/Block-Chain-Project/blob/main/docs/block-chain-block-anatomy-service.png)

### Block

---

**Example of a [block transaction](#block-transaction)**

*See [block transaction](block-transaction) for more detail.*

```
   {
      "id": 1,
      "index": 1,
      "previousHash": "abc-123-xyz",
      "hash": "abc-123-xyz",
      "timeStamp": "2023-05-28 12:00:00",
      "payload": {
         "id": 10,
         "timeStamp": "2023-05-27 12:00:00",
         "data": {
            "id": 100
            "orders": [
               {
                  "id": 1000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               },
               {
                  "id": 2000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               },
               {
                  "id": 3000,
                  "type": "PURCHASE",
                  "items": [
                     {
                        "id": 10000,
                        "name": "widget",
                        "description": "really neat widget",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 20000,
                        "name": "thingy",
                        "description": "really cool thingy",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 30000,
                        "name": "stuff",
                        "description": "really awesome stuff",
                        "price": 1000,
                        "quantity": 10,
                        "status": "back ordered"
                     }
                  ],
                  "services": [
                     {
                        "id": 40000,
                        "name": "great service",
                        "description": "really great service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 50000,
                        "name": "good service",
                        "description": "really good service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "available"
                     },
                     {
                        "id": 60000,
                        "name": "fun service",
                        "description": "really fun service",
                        "price": 1000,
                        "quantity": 10,
                        "status": "discounted"
                     },
                  ],
                  "timeStamp": "2023-05-29 12:00:00",
                  "status": "pending",
                  "itemsTotal": 30000,
                  "servicesTotal": 30000,
                  "total": 60000
               }
            ],
            "messages": [],
            "references": [],
            "extra": []
         }
      }
   }
```

### Chain of Custody

---

