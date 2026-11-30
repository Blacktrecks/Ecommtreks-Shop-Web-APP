# Ecommtreks Shop

A small e-commerce web app built with **Node.js** and **JavaScript**. It has a product catalog, a shopping cart and user accounts, and runs on a local server. I built it to learn how a full-stack web application fits together.

![Ecommtreks Shop screenshot](screenshot.png)

> 📌 **Early project.** This repo is kept public to show where I started. It is no longer actively maintained.
>
> This is a server-side app, so it can't run on GitHub Pages. To see it, run it locally using the steps below.

---

## Features

- Product listing page
- Shopping cart
- User accounts (sign up / sign in)
- Data stored in simple JSON files (`products.json`, `users.json`, `carts.json`), so no database setup is needed
- Server-side routing and rendered views
- Styled with Bootstrap

## Built with

- **Node.js**: server runtime
- **JavaScript**: server and client logic
- **npm packages**: web server, routing and templating (see `package.json` for the full list)
- **Bootstrap / CSS**: styling
- **nodemon**: automatic server restart during development

## Project structure

```
ecommtreks-shop/
├── public/            # Static files (CSS, images, client scripts)
├── repositories/      # Data access layer (reads/writes the JSON files)
├── routes/            # Route handlers (pages and actions)
├── views/             # Page templates
├── index.js           # App entry point (starts the server)
├── products.json      # Product data
├── users.json         # User data (demo only)
├── carts.json         # Cart data
├── package.json
├── LICENSE
└── README.md
```

## Getting started

**Requirements:** [Node.js](https://nodejs.org/) (LTS version) and npm.

1. Clone the repository
   ```bash
   git clone https://github.com/Blacktrecks/Ecommtreks-Shop-Web-APP.git
   ```
2. Go into the folder
   ```bash
   cd Ecommtreks-Shop-Web-APP
   ```
3. Install the dependencies
   ```bash
   npm install
   ```
4. Start the server (with auto-restart)
   ```bash
   npx nodemon index.js
   ```
   or, without nodemon:
   ```bash
   node index.js
   ```
5. Open `http://localhost:3000` in your browser (use the port printed in the terminal if it differs).

## What I learned

- Building a web server with Node.js and organizing it into routes, views and repositories
- Separating the data layer (`repositories`) from the request handling (`routes`)
- Rendering pages on the server from templates
- Managing dependencies with npm and using nodemon during development
- Handling user input, sessions and a shopping cart flow
- Using Bootstrap for quick, consistent styling

## Limitations

This was a learning project, not a production shop:

- Data is stored in plain JSON files, not in a real database
- There is no payment processing
- Authentication is basic and should not be used for real user data

## Credits

I learned the structure of this app by following an online Node.js course. The adjustments and local setup are mine.

## Ideas for the future

- [ ] Replace the JSON files with a real database (SQLite, PostgreSQL or MongoDB)
- [ ] Hash passwords and add proper session security
- [ ] Add an admin page to manage products
- [ ] Add a checkout flow with a test payment provider
- [ ] Deploy it on a Node host such as Render or Railway

## License

Distributed under the **GPL-3.0** license. See [`LICENSE`](LICENSE) for details.

## Author

**Roman Petrică** ([@Blacktrecks](https://github.com/Blacktrecks))
Computer Science student at USV Suceava

🌐 [blacktrecks.site](https://blacktrecks.site/)
