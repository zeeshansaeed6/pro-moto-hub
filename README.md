# Pro Moto Hub

Website for a two-wheeler service garage in Hyderabad. Customers can see the services on offer, browse before-and-after photos, read reviews, check opening hours and book a slot with a form that sends the details to the garage on WhatsApp.

It is a single static page: plain HTML, CSS and JavaScript, with no build step and no dependencies.

![Pro Moto Hub landing page](docs/screenshots/hero.jpg)

## What the page includes

- **Services:** general servicing, engine works, premium washing, spare parts and repair, and two-wheeler repair.
- **Brands served:** Royal Enfield, KTM, Yamaha, Honda, Suzuki, Bajaj, TVS and Hero.
- **Booking form:** the details go to the garage as a WhatsApp message. The form includes an optional pick-up and drop service.
- **Transformation gallery:** before-and-after photos for washing and engine repairs.
- **FAQs, customer reviews and a link to leave a Google review.**
- **Opening hours** with an open or closed status worked out from the current time.
- **Call and WhatsApp buttons,** plus a floating WhatsApp button.
- **Responsive layout** for phones and desktops.

![Services section](docs/screenshots/services.jpg)

## Run it locally

There is nothing to install. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The repo is a static site. The `CNAME` file points it at the custom domain `www.promotohub.in`, which is how GitHub Pages serves a site on its own domain.

## Built with

HTML, CSS and vanilla JavaScript.
