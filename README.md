# PantryPal 🌱

Know what's in your kitchen and use it before it goes bad.

**Live app:** https://pantrypal-team5.vercel.app

<p>
  <img src="docs/screenshots/scan.png" width="180" alt="Scanning a receipt" />
  <img src="docs/screenshots/review.png" width="180" alt="Reviewing scanned items" />
  <img src="docs/screenshots/home.png" width="180" alt="Home with items expiring soon" />
  <img src="docs/screenshots/swaps.png" width="180" alt="Recipe with swap ideas" />
</p>

PantryPal is a web app that keeps track of your groceries and when they expire. Snap a photo of your receipt, and the app adds every item with how long it lasts. Then it suggests recipes that use the food that's about to go bad first.

Built by a 3-person team over 3 sprints using Agile/Scrum for CS 491 at Pace University (Fall 2026).

## Features

- **Receipt scanning:** AI reads store codes like "CHKN BRST" and turns them into real food items with shelf life
- **Barcode and photo add:** add a single item by scanning it
- **Expiry tracking:** days left count down, and items expiring soon show up on Home
- **Recipes from your pantry:** sorted by what expires first, with cuisine, meal and diet filters
- **Ingredient swaps:** AI suggests something you already have when a recipe needs an item you don't
- **Shopping list:** add missing items in one tap
- **Works on phone and laptop**

<img src="docs/screenshots/desktop.png" width="720" alt="PantryPal on a laptop" />

## Tech stack

React · Vite · Firebase (Auth, Firestore, App Check) · Gemini (Firebase AI Logic) · TheMealDB API · Open Food Facts API

## My role

- Built the AI receipt reader with Gemini
- Built recipe matching, filters, search and ingredient swaps
- Designed the app's look and shared UI styles
- Made the final presentation and poster

## Team

Prachi Patel · Daima Sheikh · Jared Turney

