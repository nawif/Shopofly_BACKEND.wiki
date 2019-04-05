### url : {{url}}/api/users/orders
### Method : GET
### Headers : Authorization 

### Returned Body example:
```
[
    {
        "items": [
            {
                "key": "NTkzNjY4Mjk",
                "itemName": "Nylon Braided Lightning Cable",
                "price": "$12.99",
                "description": "Apple MFi certified charging and syncing cable for your Apple devices Apple MFi certification ensures complete charge and sync",
                "quantity": 94,
                "created_at": "2019-02-04 12:34:01",
                "updated_at": "2019-04-05 18:39:49",
                "supplier": {
                    "id": 1,
                    "supplierName": "Nawaf store",
                    "description": "this is nawaf store, best store in shopofly",
                    "created_at": "this is nawaf store, best store in shopofly"
                },
                "image_url": [
                    "http://127.0.0.1:8000/storage/listingsImages/MTQ1Mjc4ODY.jpg",
                    "http://127.0.0.1:8000/storage/listingsImages/ODM2MDQwMDk.jpg",
                    "http://127.0.0.1:8000/storage/listingsImages/NzIxMzg5NjQ.jpg"
                ]
            },
            {
                "key": "NTkzNjY4Mjk",
                "itemName": "Nylon Braided Lightning Cable",
                "price": "$12.99",
                "description": "Apple MFi certified charging and syncing cable for your Apple devices Apple MFi certification ensures complete charge and sync",
                "quantity": 94,
                "created_at": "2019-02-04 12:34:01",
                "updated_at": "2019-04-05 18:39:49",
                "supplier": {
                    "id": 1,
                    "supplierName": "Nawaf store",
                    "description": "this is nawaf store, best store in shopofly",
                    "created_at": "this is nawaf store, best store in shopofly"
                },
                "image_url": [
                    "http://127.0.0.1:8000/storage/listingsImages/MTQ1Mjc4ODY.jpg",
                    "http://127.0.0.1:8000/storage/listingsImages/ODM2MDQwMDk.jpg",
                    "http://127.0.0.1:8000/storage/listingsImages/NzIxMzg5NjQ.jpg"
                ]
            }
        ],
        "total": {
            "total": 38.97,
            "vat": 1.95,
            "total_with_vat": 40.92
        },
        "address": {
            "status": "active",
            "city": "Riyadh",
            "country": "Saudi Arabia",
            "district": "Aqiq",
            "street": "Zawr Harith",
            "house_number": "6262"
        },
        "customer": {
            "full_name": "NAWAF ALQUAID",
            "mobile_number": "0504244460"
        }
    }
]
