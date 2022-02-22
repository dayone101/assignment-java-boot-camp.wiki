# API
| Method  | Url | Description | Sample Valid Request Body | Sample Valid Response Body |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Get | /user/{username} | get user info |
| Get | /products | get list of all products |
| Get | /products/{name} | search products by name |
| Get | /product/{productId} | get detail of specific product |
| Post | /cart/add | add product to cart |
| Get | /cart/{userId} | see products in cart | 
| Post | /cart/checkout | make an order |
| Get | /order/user-id/{userId} | get purchased order's id |
| Get | /order/order-id/{orderId} | get order summary |

***

# Flow
1. Search products
3. Add product to cart
4. Review shopping cart
5. Checkout
6. See order summary

***

# Pre-inserted Data
1. User => 1 user with username = tester1
2. Product => 9 products