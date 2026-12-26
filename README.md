# Little Lemon · React restaurant reservation and ordering interface

This Meta Front-End Developer capstone lets visitors browse a restaurant menu, choose a table reservation and review their order. React Router handles navigation. React Context shares the cart and total price across pages.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm start
```

Open [Little Lemon](http://localhost:3000). Try adding a dish from [the menu](http://localhost:3000/menu), checking [your order](http://localhost:3000/your-order) and opening [the reservation form](http://localhost:3000/reservation).

## Explore the implementation

- [Routes and shared order state](src/App.js)
- [Table reservation form](src/components/ReserveTable/ReserveTable.js)
- [Menu](src/pages/Menu/Menu.js) and [order summary](src/pages/YourOrder/YourOrder.js)

Run `npm test` for the interactive test runner or `npm run build` to create a production build in `build/`.
