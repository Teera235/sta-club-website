<div align="center">

# STA Club website

The website of the Space Technology and Astronomy Club (STA) at KMUTT, a student team that builds CubeSats and rockets.

![React 19](https://img.shields.io/badge/React_19-222222?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-222222?logo=vite&logoColor=white) ![React Router 7](https://img.shields.io/badge/React_Router_7-222222?logo=reactrouter&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-222222?logo=framer&logoColor=white)

<img src="docs/images/home.jpg" alt="STA home page: the club in front of the engineering building with a project poster" width="100%" />

</div>

## The project

STA is a club of KMUTT students who design and build small satellites and launch vehicles, and take them to competitions. The site tells new members, partners and judges what the club does, shows the teams and projects, and takes contact requests.

## What is on it

### KLONAS, the CubeSat team

A page for the KMUTT Low Orbital Nano Satellite team: the 1U platform, its six subsystems, the flight, ground and satellite segments, and the people in each role.

<img src="docs/images/klonas.jpg" alt="KLONAS page with a 1U CubeSat model and the team in the background" width="100%" />

### Articles for people new to space

Long reads that explain the basics, written for students joining the club.

| CubeSat systems | Ground station and GIS |
| :---: | :---: |
| <img src="docs/images/cubesat.jpg" alt="Article: CubeSat 101" /> | <img src="docs/images/gis.jpg" alt="Article: ground station and GIS" /> |

### Works on a phone

Most visitors arrive from Instagram on a phone, so every page is laid out for a narrow screen first.

<p align="center"><img src="docs/images/phone.jpg" alt="Home page on a phone" width="300" /></p>

## How it works

- **React 19 with Vite**, four routes with React Router: home, KLONAS, CubeSat systems and ground station.
- **Framer Motion** for section reveals.
- **Photos served as WebP**, converted at build time with imagemin, with PNG and JPEG kept as a fallback.
- **The contact form** posts to a Google Apps Script web app, so the club needs no server of its own.

## Run it

```bash
git clone https://github.com/Teera235/sta-club-website.git
cd sta-club-website
npm install
npm run dev        # http://localhost:5173
npm run build      # static files in dist/
```

## Credits

Space Technology and Astronomy Club, King Mongkut's University of Technology Thonburi. Photos are the club's own.
