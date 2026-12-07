# Contact App: Next.js contact list with a JSON REST backend

**A small contact manager built with Next.js 13, TypeScript and Tailwind CSS. It lists contacts (first name, last name, mobile number) rendered on the server, and has a form to add new ones, stored through a `json-server` REST API.**

| Contacts list | Add a contact |
|---|---|
| ![Contacts list table with first name, last name and mobile number](docs/screenshots/contacts.png) | ![Create New Contact form with first name, last name and phone number](docs/screenshots/new-contact.png) |

> The contacts in the screenshots are made-up sample data.

## Features

- **Contacts list** fetched with `getServerSideProps`, so the table is rendered on the server on every request.
- **Add contact** form (first name, last name, phone number, all required) that posts to the API and returns to the list.
- Navigation bar and Tailwind CSS styling with light and dark colour schemes.

## Tech stack

Next.js 13 (pages router), React 18, TypeScript, Tailwind CSS, `isomorphic-unfetch` and Axios for HTTP, and [json-server](https://github.com/typicode/json-server) as the REST backend.

## Run it locally

```bash
npm install
npm install axios                          # used by the add-contact page
npx json-server --watch db.json --port 4000 # REST API at http://localhost:4000/contacts
npm run dev                                # http://localhost:3000
```

There are no environment variables: the API address `http://localhost:4000/contacts` is set in `pages/index.tsx` and `pages/new-contact/index.tsx`. Put your own sample contacts in `db.json`.

## Project layout

```
pages/index.tsx                         contacts list (server-side rendered)
pages/new-contact/index.tsx             add-contact page
components/contact-list.component.tsx   contacts table
components/single-contactlist-row.component.tsx
components/new-contact-Form.component.tsx
components/main-nav.component.tsx       top navigation
db.json                                 json-server data
```
