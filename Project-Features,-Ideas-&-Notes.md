# Shop Features, Ideas & Notes

## Backend REST API
- Express/Node.js
- Template for API-Documentation:
https://docs.google.com/spreadsheets/d/1C4RKOPynq8UO5x-s2YrunLIh1KALguQ2-6gwJC0wKps/edit#gid=0
- Use Angular In-memory Web API during development

## Product Service
- Product {productNo, active, title, summary, description, price, priceNormal, images, sale?, availability? }
- ProductGroup { title }
- ProductDetails? (Key, value list)
- Article? (For different product Options like, sizes, colours etc.)
- Handle Product Stock?
- Shopify offers some nice dummy data CSVs: https://github.com/shopifypartners/shopify-product-csvs-and-images/tree/master/csv-files

## Products List View
- Filtering (By attribute)
- Sorting (Price asc/desc, Name asc/desc, Date asc/desc)

## Product Detail View
- Show all product details
- Amount selector
- Add to cart button

## Search
- Full Text Search with Typeahead, Results shown as products, grouped by Groups, click goes to Product Detail

## Authentication
- Decide about authentication, OAUTH?

## Account Creation
- Create new Account
- Email, Password
- Address
- Payment methods?

## Login
- Email/Password
- Forgot Password Functionality
- Create Account Link

## Cart
- Show products with subtotals = amount * price
- Show totals with and without MwSt.
- Remove item from cart
- Clear cart function
- Go to checkout button

## Checkout
- Needs login, or order as a guest?
- Summary of the cart
- Add voucher?
- Payment methods
- Choose address? (add. feature) Order / Delivery Address(es)

## Shop Admin
- Administrate Products, Groups and Articles
- Edit User Accounts
- Show latest Orders
- Edit Orders (states: new, in progress, payment error, done)
- Delete Orders

## User Account Admin
- Orders
- Order Detail Page
- Edit Profile Details
- Logout

## Favorites / Wishlist
- Add Products to Favorites
- Layout more or less the same as cart
- Move all favorited products to cart
- Move a product to cart
- Remove Item from list

## Featured Product on Startpage
- Section for featured Items
- Section for new Items

## Design
- http://bridge49.qodeinteractive.com/
- https://dinesen.com/shop/

## Third party libs from theme
- http://foxandxss.github.io/angular-toastr/

## Misc
- https://www.wintellect.com/yes-used-jquery-angular2-application/







