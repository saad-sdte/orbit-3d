# Orbit 3D

**A Three.js kit that turns a JSON floor plan into a 3D virtual tour with indoor directions.**

[![Orbit 3D](screenshots/cover.png)](https://orbit-3d-tour-demo.vercel.app)

**[Live demo](https://orbit-3d-tour-demo.vercel.app)** · **[Get the source on Gumroad](https://saadshabbir4.gumroad.com/l/orbit-3d)**

Describe a building in one JSON file: rooms, walls, doors, windows, furniture, lifts and stairs. Orbit 3D builds the 3D model in the browser and lets visitors explore it and ask "how do I get there?". There is no 3D modelling, no build step and no backend.

Try it:

- [Boutique hotel, 2 floors](https://orbit-3d-tour-demo.vercel.app/tour.html?property=hotel)
- [Route to Suite 204 via the lift](https://orbit-3d-tour-demo.vercel.app/tour.html?property=hotel&to=room-204)
- [Real-estate apartment](https://orbit-3d-tour-demo.vercel.app/tour.html?property=apartment)
- [Apartment loaded from a .glb model](https://orbit-3d-tour-demo.vercel.app/tour.html?property=apartment-glb)

## What visitors get

- **Dollhouse view.** Orbit the whole building, show one floor at a time and cut away the walls.
- **Tour mode.** Click a hotspot or the floor to glide there, and drag to look around.
- **Walk mode.** First-person WASD and mouse-look, a touch joystick on mobile, wall and furniture collision, stairs and lifts.
- **Floor plan and minimap** with a live "you are here" marker.
- **Search and route.** Type "spa" or "204" and an A* route appears as an animated path, across floors.
- **Text directions** such as "Take the lift up to First floor, then turn right into Suite 204".
- **"Walk me there."** The camera walks the route for the visitor.
- **Info cards** for rooms: price, features, photo and a Book / Enquire button.

## What developers get

- 3 ready demos (hotel, apartment, GLB example) and a minimal starter JSON
- A documented JSON floor-plan format with 30+ furniture types, lifts, stairs and themes
- Bring your own `.glb` model and keep search, routes and directions
- Plain ES modules and Three.js, vendored. No npm install and no bundler
- Embed with an iframe, deep-link with `?to=room-204&mode=tour`, or drive it through a small `window.tour` API
- A 2D fallback when WebGL isn't available, and a low-quality mode for weak GPUs
- A command-line check that every room in your building is reachable

## Screenshots

![Route on the first floor](screenshots/screenshot-2-route-first-floor.png)
![Walk mode with the route](screenshots/screenshot-4-walk-mode-route.png)
![Floor plan and minimap](screenshots/screenshot-5-floor-plan-minimap.png)
![Real-estate info card](screenshots/screenshot-6-real-estate-info-card.png)

## Get it

The source is sold on Gumroad under a commercial license: **[Orbit 3D on Gumroad](https://saadshabbir4.gumroad.com/l/orbit-3d)**. This repository is the showcase; it does not contain the source.

## Need your own building modelled?

I'm Saad Shabbir. I build React and Three.js front ends and test automation for startups and product teams. I can model your hotel, property, venue or office in Orbit 3D and connect it to your booking or enquiry flow.

- Services and contact: https://saadshabbir-sdet.vercel.app
- LinkedIn: https://www.linkedin.com/in/saad-shabbir-6312a0159
- More products: https://saadshabbir4.gumroad.com
