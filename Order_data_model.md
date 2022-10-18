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


***

OrderItem

[{
    "orderId": "ORD1111",
    "orderItemSeqId": "100",
    "orderItemTypeId": "PRODUCT_ORDER_ITEM",
    "productId": "ZUDIO1",
    "supplierProductId": "ZUDIO10",
    "quantity": "1",
    "unitPrice": "$65",
    "statusId": "ITEM_APPROVED"
},
{
    "orderId": "ORD1112",
    "orderItemSeqId": "101",
    "orderItemTypeId": "RENTAL_ORDER_ITEM",
    "productId": "ZUDIO2",
    "supplierProductId": "ZUDIO20",
    "quantity": "1",
    "unitPrice": "$100",
    "statusId": "ITEM_REJECTED"
}
]

***


# SQL Query for OrderHeader

 insert into order_header(order_id, orderTypeId, salesChannelEnumId, statusId, currencyUom, remainingSubTotal, grandTotal)
  values('ORD1111', 'PURCHASE_ORDER', 'PHONE_SALES_CHANNEL', 'ORDER_APPROVED','USD' ,'$190','$190');

 insert into order_header(order_id, orderTypeId, salesChannelEnumId, statusId, currencyUom, remainingSubTotal, grandTotal)
  values('ORD1112', 'SALES_ORDER', 'EMAIL_SALES_CHANNEL', 'Rejected', 'USD', '$250', '$250');

 select * from order_header where(order_id='RD1111');

 select * from order_header where(order_id='RD1111', statusId='ORDER_APPROVED');

 select * from order_header where(order_id='RD1111', statusId='ORDER_APPROVED', remainingSubTotal='$190');


***


# SQL Query for OrderItem

 insert into OrderItem(order_id, orderItemSeqId, orderItemTypeId, productId, supplierProductId, quantity, unitPrice, statusId)
  values('ORD1112', '100', 'PRODUCT_ORDER_ITEM', 'ZUDIO1', '1', '$65', 'ITEM_APPROVED');

 insert into OrderItem(order_id, orderItemSeqId, orderItemTypeId, productId, supplierProductId, quantity, unitPrice, statusId)
  values('ORD1112', '101', 'RENTAL_ORDER_ITEM', 'ZUDIO2', '1', '$100', 'ITEM_REJECTED');

 select * from order_header where(order_id='ORD1112');

 select * from order_header where(order_id='ORD1112', statusId='ITEM_APPROVED');

 select * from order_header where(order_id='ORD1112', productId='ZUDIO2', statusId='ITEM_REJECTED');





