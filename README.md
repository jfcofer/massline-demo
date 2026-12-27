# SmartStock

A prototype app for finding, receiving and dispatching products in a warehouse with QR codes.

Team **MotoTrack** designed it for [*Bodega sin Fronteras*](https://www.i3lab.org/desafio-massline), an innovation challenge organized by i3lab, the entrepreneurship and innovation center of ESPOL, with the company Massline. We were [one of the five finalist teams](https://www.espol.edu.ec/en/noticias/cinco-grupos-estudiantes-espol-finalistas-desafio-bodegas-fronteras), where ESPOL names every member.

**[Try the demo](https://jfcofer.github.io/massline-demo/)** (the app is in Spanish). Sign in as `operator` with the password `operator123`.

## The problem

The challenge asked how to make a warehouse's stock visible and traceable: less time counting, fewer errors, and products that are quick to find.

## What you can do in it

- **Receive:** open a purchase order, scan its products and give each one a location.
- **Dispatch:** choose an order, pick its products, pack them and confirm.
- **Look up:** search for a product and see its stock and where it is.

## What is real and what is not

This is a prototype to show an idea, not a system in use.

- The screens and the flows between them work.
- The data is invented and lives in the app. There is no server.
- Scanning is simulated: the app does not use the camera.
- The accounts exist only for the demo.

The documents in [`guides/`](guides/) describe the full design, including parts that were never built. Their figures are goals, not results.

## Run it

You need Node.js and npm.

```sh
npm install
npm run dev
```

It is built with React, TypeScript, Vite, Tailwind CSS and Zustand.

## Rights

The Massline name and logo belong to Massline. This repository does not include an open source license.
