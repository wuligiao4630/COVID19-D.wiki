* First, we reviewed the good wikis from last class and went through the data types in JS again.
* We did a quiz related to JS, and I got 8/8.
* For the codes in Brackets, we elaborated on mapping.html.
'''
<body>
    
    <div id="mapid">style = { height: 180px; }</div>
    
</body>

<script>
    
    var mymap = L.map('mapid').setView([51.505, -0.09], 13);

    L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token={accessToken}', {
        attribution: 'Map data &copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors, <a href="https://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>, Imagery © <a href="https://www.mapbox.com/">Mapbox</a>',
        maxZoom: 18,
        id: 'mapbox/streets-v11',
        tileSize: 512,
        zoomOffset: -1,
        accessToken: 'your.mapbox.access.token'
    }).addTo(mymap);
    
    L.circle([43.65, -79.4], {
        color: 'red',
        fillColor: '#f03',
        fillOpacity: 0.5,
        radius: 500
    }).bindPopup("<img src='https://is2-ssl.mzstatic.com/image/thumb/Purple113/v4/10/0e/5d/100e5d98-fef0-c121-681c-44689505e1f7/source/256x256bb.jpg'><h1>My home town</h1>").addTo(map);
    
</script>
'''
* First step: We added the height and width of the map, as well as for the scale of zooming the map.
* Second step: We added the coordinates of the place we wanted to set as a place which has the most confirmed.
* Most of the codes that we wrote today was copied from leaflet, but we can also overwrite them if we want to customize the map.
* The last step is that we copied mapping.html to index.html and created another function called makemap.
* The final display of the map will be a world map with many small red dots on the countries, and in some areas with most confirmed people will have a red circle encircling those areas. We can also change the radii of the red circles.