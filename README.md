# Atlantis Trading Group

## Project Overview

Atlantis Trading Group is a responsive, single-page corporate website for Atlantis Trading Group W.L.L., a contracting and architectural engineering company in Qatar. It presents the company’s profile, stated vision and mission, a CEO message, and contact information in one branded landing page.

The site provides prospective clients and visitors with a concise introduction to the company and its services, including general contracting, design and build, project management, MEP, and BIM.

## Screenshot

![Project Screenshot](screenshot.png)
![Project Screenshot](Screenshot%20from%202026-12-07%2014-32-45.png)
![Project Screenshot](Screenshot%20from%202026-12-07%2014-32-36.png)
## Features

- Single-page company landing page with a hero and company overview.
- Vision, mission, CEO message, and corporate statements.
- Contact section with the company’s address, phone numbers, and email address.
- Responsive navigation that collapses into a Bootstrap offcanvas menu on smaller screens.
- Search fields in the navigation layout. The fields are visual inputs only; no search behavior is implemented.
- Navigation labels and “See More” controls are present, but their links do not lead to implemented pages or sections.
- Navbar styling changes after the page is scrolled.
- Responsive layout and typography, with locally stored image assets and decorative graphics.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript

### Backend

- None. The project is a static website and has no server-side application code.

### Database

- None.

### Frameworks & Libraries

- Bootstrap 5.3.3 — responsive layout, navigation, and offcanvas menu.
- Bootstrap Icons 1.11.3 — interface icons.
- jQuery 3.7.1 — scroll event handling for the navbar.
- Inter — font loaded from Google Fonts.

### Tools & APIs

- No application APIs or API integrations are present.
- Bootstrap, Bootstrap Icons, and jQuery are loaded from public CDNs; Inter is loaded from Google Fonts. An internet connection is needed for those external resources.
- PHP’s built-in development server can be used to serve the files locally; PHP is not an application dependency.

## Project Structure

```text
.
├── index.html                 # The complete single-page website
├── css/
│   └── style.css              # Brand styling, layout adjustments, and responsive rules
├── js/
│   └── min.js                 # Banner sizing and navbar scroll behavior
├── image/                     # Logo, backgrounds, photographs, and decorative graphics
├── At.wabsite.pdf             # Bundled one-page PDF document
└── documentation/
    ├── README.md              # Project documentation
    └── screenshot.png         # Screenshot captured from the running site
```

## How It Works

The browser loads `index.html`, which assembles the page content and references the local stylesheet and image assets. Bootstrap CSS, Bootstrap Icons, Bootstrap’s JavaScript bundle, jQuery, and the Inter font are fetched from external providers.

The page is arranged as a single flow from the hero and company overview through the vision and mission content, CEO message, and footer. Bootstrap’s grid and responsive navigation components adapt the layout to available screen widths. The local JavaScript sets the height of the CEO-message image area in relation to the viewport and adds or removes a fixed-navbar style when the page is scrolled.

## Installation & Setup

### Prerequisites

- A modern web browser.
- PHP CLI for the optional local-server command below, or another static-file web server.
- Internet access if you want the externally hosted stylesheets, scripts, icons, and font to load.

### Run Locally

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/MOHEYJS/At.git
   cd At
   ```

2. Start PHP’s built-in development server from the project root:

   ```bash
   php -S 127.0.0.1:8000
   ```

3. Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser.

There is no package installation or build step. The website can also be hosted as static files, preserving the `css/`, `js/`, and `image/` paths.

## Configuration

The project does not define environment variables, configuration files, credentials, or API keys. No environment setup is required. Third-party frontend dependencies are referenced directly from CDNs in `index.html` and `css/style.css`.

## Main Features Explained

### Company overview

The hero introduces the “Tag of Excellence” brand message, followed by a summary of Atlantis Trading Group and the services described in the page content.

### Vision and mission

Two content blocks present the company’s stated values and mission alongside supporting imagery.

### CEO message

A featured message area combines a background photograph and decorative graphics with a short headline and supporting company statements.

### Responsive navigation and layout

At larger widths, the navigation is displayed inline. At smaller widths, Bootstrap’s navbar toggler opens an offcanvas menu. The page uses Bootstrap responsive grid utilities and additional CSS rules for narrower layouts.

### Contact information

The footer displays the company registration and postal details, Doha location, phone numbers, and email address as text. Social media and telephone icons are decorative in the current implementation and are not linked actions.

## Future Improvements

These are suggestions, not existing functionality:

- Connect navigation items and “See More” controls to real sections or pages.
- Implement search or remove the search fields if search is not in scope.
- Make contact details actionable with `mailto:` and `tel:` links and provide working social profile links.
- Add automated checks for responsive layouts, accessibility, and broken asset links.
- Consider self-hosting third-party dependencies and fonts if offline or controlled deployments are required.

## Author

No project author or developer attribution is specified in the website source. The company and CEO names shown in the page are site content, not author attribution.
