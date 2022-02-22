# Source Code
Branch: week1
(https://github.com/dayone101/assignment-java-boot-camp/tree/week1)

# API
| Method  | Url | Description | Sample Request Body | Sample Response Body |
| :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| Get | /user/{username} | get user info | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#get-user-info---response) |
| Get | /products | get list of all products | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#get-all-products---response) |
| Get | /products/{name} | search products by name | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#search-products-by-name---response) |
| Get | /product/{productId} | get detail of specific product | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#get-products-detail---response) |
| Post | /cart/add | add product to cart | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#add-to-cart---request) | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#add-to-cart---response) |
| Get | /cart/{userId} | see cart | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#see-cart---response) |
| Post | /cart/checkout | make an order | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#checkout---request) | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#checkout---response) |
| Get | /order/user-id/{userId} | get purchased history | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#get-purchased-history---response) |
| Get | /order/order-id/{orderId} | get order summary | | [:heavy_check_mark:](https://github.com/dayone101/assignment-java-boot-camp/wiki/Week-1-Assignment---API-sample#get-purchased-order-summary---response) |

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