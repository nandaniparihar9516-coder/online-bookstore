# BookVerse — Online Bookstore

A responsive multi-page bookstore front-end built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open the extracted `BookVerse-Online-Bookstore` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. No npm install or build command is required.

## Included pages
Home, Books, Categories, Book Details, Bestsellers, New Arrivals, Sign In, Sign Up, Profile, Cart, Wishlist, Checkout, About, Contact, FAQs, 404, Features, Offers, Authors, Testimonials and Newsletter.

## Features
- Responsive navigation and layouts for desktop, tablet and mobile.
- Book catalogue with search, category filtering and sorting.
- Book detail page with URL-based book selection.
- Add-to-cart, quantity updates and remove-from-cart.
- Wishlist toggling.
- Cart and wishlist persistence in browser localStorage.
- Demo sign-in/sign-up and profile flow.
- Demo checkout form and order summary.
- Contact and newsletter demo forms.
- Shared header, footer, typography and Forest Green & Ivory theme.

## Important limitations
This is a front-end demonstration. Sign-in/sign-up are not secure real authentication; there is no database, admin panel, real order processing, inventory, email delivery or payment gateway. Checkout only displays a demo confirmation. A production store needs a backend, database, authentication and a trusted payment provider.

## Project structure
- `index.html` and other page files: individual pages
- `css/style.css`: shared theme and component styling
- `css/responsive.css`: responsive breakpoints
- `js/books.js`: sample catalogue data
- `js/app.js`: front-end interactions and localStorage
- `images/`: place local image assets here if you replace the sample remote cover images

## Design
Forest Green `#173F35`, Ivory `#F7F5E9`, Muted Bronze `#B78B59`, Sage `#D9E4D5`.
Headings use Playfair Display; body text uses Lato.
