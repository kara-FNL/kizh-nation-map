# Kizh Nation Interactive Map

Interactive ancestral territory and cultural resource map for the Gabrieleno Band of Mission Indians – Kizh Nation.

## How to Use

### Local (no server needed)
Open `index.html` directly in any web browser.

### Share via Link
Upload the `kizh-map/` folder to any web host (GitHub Pages, Netlify, etc.) and share the URL.

**Quick option — GitHub Pages (free):**
1. Create a GitHub account / repo
2. Upload `index.html` to the repo
3. Go to Settings → Pages → Deploy from branch → main
4. Your map will be live at `https://[username].github.io/[repo-name]/`

## How to Add New Markers

Open `index.html` in a text editor and find the relevant section:

### Add a Village Site
Find the `villages` array and add:
```js
{
  name: 'Village Name',
  coords: [LATITUDE, LONGITUDE],
  desc: 'Description of the village.',
  tag: 'Village Site'
},
```

### Add a Sacred/Ceremonial Site
Find the `sacredSites` array and add in the same format.

### Add a CEQA Consultation
Find `const ceqaGroup = L.layerGroup();` and before it add:
```js
const myProject = L.circle([LAT, LNG], {
  radius: 500,  // meters
  color: '#6a3d9a', weight: 2, fillColor: '#6a3d9a', fillOpacity: 0.3
}).bindPopup('<b>Project Name</b><br>Lead Agency: ...<br>Status: Active');
ceqaGroup.addLayer(myProject);
```

### Add a Sacred Lands File Site
Same pattern as CEQA, but add to `sacredLandsGroup`.

## Finding Coordinates
Go to maps.google.com, right-click any location, and the coordinates appear at the top of the context menu (latitude, longitude).

## Contact
Kara E. Grant, Esq. — kara@grant-law.net — (714) 321-7472
