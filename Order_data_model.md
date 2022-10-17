JSON data

 OrderHeader    
                             
[{
   "orderId": "ORD1111",
   "orderTypeId": "PURCHASE_ORDER",
   "salesChannelEnumId": "PHONE_SALES_CHANNEL",
   "statusId": "ORDER_APPROVED",
   "currencyUom": "USD",
   "remainingSubTotal": "$190",
   "grandTotal": "$190"
},
{
   "orderId": "ORD1112",
   "orderTypeId": "SALES_ORDER",
   "salesChannelEnumId": "EMAIL_SALES_CHANNEL",
   "statusId": "Rejected",
   "currencyUom": "USD",
   "remainingSubTotal": "$250",
   "grandTotal": "$250"
}
]


======================
OrderItem

[{
    "orderId": "ORD1111",
    "orderItemSeqId": "100",
    "orderItemTypeId": "PRODUCT_ORDER_ITEM",
    "productId": "ZUCA12",
    "supplierProductId": "ZUCA00",
    "quantity": "1",
    "unitPrice": "$65",
    "statusId": "ITEM_APPROVED"
},
{
    "orderId": "ORD1112",
    "orderItemSeqId": "101",
    "orderItemTypeId": "RENTAL_ORDER_ITEM",
    "productId": "ZUCA11",
    "supplierProductId": "ZUCA01",
    "quantity": "1",
    "unitPrice": "$100",
    "statusId": "ITEM_REJECTED"
}
]

# SQL Query

