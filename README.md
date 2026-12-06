# 🍟 McDonald's Store Locator – Mumbai

An interactive web-based store locator that displays McDonald's outlets across Mumbai on a map. Built using the **Leaflet JavaScript Library**, the project helps users explore different store locations, view their addresses and find contact information.

## Features

### 1. Interactive Map
- Displays McDonald's outlets across Mumbai.
- Uses Leaflet JavaScript Library for interactive map functionality.
- Uses OpenStreetMap tiles.
- Displays custom McDonald's logo markers for store locations.
- Supports map zooming and navigation.

### 2. Store Locations
- Displays a list of McDonald's outlets.
- Shows the name and address of each outlet.
- Includes multiple store locations across different areas of Mumbai.
- Store locations are displayed using geographical coordinates.

### 3. Interactive Store Selection
- Click on a store from the outlet list.
- Automatically moves the map to the selected location.
- Zooms in on the selected outlet.
- Opens a popup displaying store information.

### 4. Store Information
- Displays the outlet name.
- Shows the complete store address.
- Provides contact numbers.
- Phone numbers can be clicked to initiate a call on supported devices.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the website |
| CSS3 | Styling and layout |
| JavaScript | Interactive functionality |
| Leaflet.js | Interactive map and location markers |
| OpenStreetMap | Map tiles and geographical display |
| GeoJSON | Representing store locations and geographical coordinates |

## Project Structure

```text
McDonald-sMap-Mumbai/
│
├── McDonalds-logo.png   # Custom marker icon for outlets
│
├── index.html           # Main HTML page
│
├── app.js               # Map initialization, store list,
│                        # markers, popups and interactions
│
├── store.js             # Store location data including
│                        # names, addresses, phone numbers
│                        # and geographical coordinates
│
├── style.css            # Website styling and layout
│
└── README.md            # Project documentation
```

### File Description

- **index.html:** Defines the main webpage structure, including the store list and map container. It also loads the required Leaflet library and JavaScript files.
- **app.js:** Initializes the interactive map, generates the store list, adds custom markers, creates information popups and handles store selection.
- **store.js:** Contains the store information in GeoJSON-style format, including outlet names, addresses, phone numbers and geographical coordinates.
- **style.css:** Handles the layout, colors, typography, store list and popup styling.
- **McDonalds-logo.png:** Used as the custom marker icon to identify McDonald's outlets on the map.
- **README.md:** Contains the project overview, features, technologies and setup instructions.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/anshika555/McDonald-sMap-Mumbai.git
```

### 2. Open the Project

Open the downloaded project folder in Visual Studio Code.

### 3. Run the Website

- Install the Live Server extension in VS Code.
- Right-click on `index.html`.
- Select **Open with Live Server**.

The website will open in your default browser.

## External Libraries & Resources

- **Leaflet.js:** Used to create and manage the interactive map.
- **OpenStreetMap:** Provides map tiles for geographical visualization.
- **Google Fonts:** Uses Nunito Sans typography.

## Project Objective

The objective of this project is to create an interactive store locator that makes it easier to explore McDonald's outlets across Mumbai. By combining geographical data with an interactive map, users can quickly locate outlets, view their addresses and access contact information through a simple and user-friendly interface.
