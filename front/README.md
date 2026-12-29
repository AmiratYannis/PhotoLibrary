# photolibrary

A photolibrary app that allow to create as many albums as you like, and upload, view, and manage pictures in each one.

## Features

All pages except login, sign up and password reset need you to be signed in. If you aren't, you are sent back to the login page.

### Home page (`/home`)

The starting point once you are signed in. It has a theme toggle and a disconnect button, plus three actions:

- **Browse albums**: opens the Browse album modal.
- **Configure an album**: opens the configuration page to create a new album.
- **Consult albums**: opens the Photolibrary page.

### Browse album modal

A dialog that loads your albums each time it opens (`GET /api/albums`) and lists them by title.

- While the albums load, it shows a progress bar. If the request fails, it shows an error message.
- If you have no albums yet, it says "You have no album yet."
- Clicking an album closes the dialog and opens that album on the configuration page, in edit mode.
- **Close** shuts the dialog without opening anything.

### Configuration page (`/manage-album`)

One form handles both creating and editing an album.

**Create mode** (opened from "Configure an album"):

1. Enter an album name. You can't save without one.
2. Choose one or more pictures. You see a preview of each and can remove any of them before saving.
3. **Save** creates the album and uploads the pictures, then takes you to the Photolibrary page. **Cancel** goes back to the home page.

**Edit mode** (opened from the Browse album modal or the edit button on an album):

- The album's name and current pictures are filled in already.
- You can rename the album, add pictures, or remove existing ones.
- **Update** asks you to confirm, then saves your changes. If nothing changed, it goes straight to the Photolibrary page.
- **Delete** asks you to confirm, then deletes the album and all its pictures permanently.
- **Go back** returns to the home page.

Each picture is uploaded in three steps: the app asks the backend for a signed upload URL, sends the file straight to storage with a `PUT`, and then records the picture in the backend.

### Photolibrary page (`/albums`)

Shows all your albums, one card per album, with each album's pictures in a grid.

- A picture zooms in when you hover over it or move to it with the keyboard.
- The pencil button on a card opens that album on the configuration page, in edit mode.
- If you have no albums, the page shows "No album to display".

### Development setup

## Docker

To run container for front-end and back-end by using Docker, you should first [install Docker](https://docs.docker.com/get-docker/). 

Once Docker is installed, you can run all the container at the same time by using this following command at the root of the projet: 

```sh
docker-compose up --build
```



## Node.-js

Photolibrary is developped with Node.js and Vue.js and runs with Node.js. [Install Node.js](https://nodejs.org/en/) on your environment.

Once Node.js is installed, install npm dependencies for backend (folder back) and frontend (folder front).


```sh
npm install
```


## Run locally

Install dependencies once for each folder:

```sh
cd back
npm install
```

```sh
cd front
npm install
```

Start the backend. Run this from `back/`:

```sh
cd back
npm run dev
```

It listens on http://localhost:3000.

Start the frontend in a second terminal. Run this from `front/`:

```sh
cd front
npm run dev
```

Then open http://localhost:5173.

## Build the frontend

Run this from `front/`:

```sh
cd front
npm run build
```

The output goes to `front/dist/`.
