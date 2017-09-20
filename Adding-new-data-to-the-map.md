### Overview
* PDF's must be uploaded to the server
* All other content is inserted as one function call added to the source code.

### Here is the commit containing comments:
https://github.com/visual-tools/tm-globe/commit/506c9677371bb8b6966bf4ff49595592bf03c505

### To Add Content

```javascript
// This is the function that is called to add data
var addContent = 
      ( countryName, latitude, longditude, video, pdf, labelOffsetX, labelOffsetY ) =>    
      { contentByLocationDict[countryName] = 
          { "latitude": latitude, "longditude": longditude, 
            // "billboardImage": "images/countryNames/"+countryName.toLowerCase(), 
            // "billboardImage": "images/countryNames/boston.png",
            "video":    video,
            "pdf":      pdf,
            "pdfURL":   "contentAssets/SmartCityCaseStudies/"+pdf,
            "labelOffsetX": labelOffsetX,
            "labelOffsetY": labelOffsetY,
          }
    	}
```

can be called to add new data to the map

for example:
```javascript
// This is an example of a functioncall
 addContent
        ( // Name of the Location
          "Bonn", 
          // Lat / Long of the location
          50.7374, 7.0982, 
          // html content to embed in the infobox
          '<iframe src="https://player.vimeo.com/video/182895880?title=0&byline=0&portrait=0" width="100%" height="360" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>',
          // pdf download content
          "BonnCaseStudy.pdf",
          // pixel offset for the location label 
          68, 25,
        );
```
so we have:
1. The display name of the location, which is used for the label on the map, and also the heading in the info box
2. the long/lat coordinates of the location on the map
3. Any html that will be embedded inside the infobox
4. location of any PDF assets to download
    * it is expected that this file will be found at: `/Apps/contentAssets/SmartCityCaseStudies/`+pdf
      * e.g. /Apps/contentAssets/SmartCityCaseStudies/BonnCaseStudy.pdf
    * IF there is no other HTML content, and there is an image at `Apps/contentAssets/SmartCityCaseStudies/`+pdf+"`.jpg" that image will be shown in the infobox
      * e.g. /Apps/contentAssets/SmartCityCaseStudies/BonnCaseStudy.pdf.jpg
5. This is an offset IN PIXELS which is used to move Only the Label of the location to aid in positioning labels so they do not overlap

### The specific behaviour of the added content
* The rest of the behaviour is documented in the Cesium documentation, which can be found here:
https://cesiumjs.org/refdoc/
* The code is
```javascript
// Iterate through the dictionary and create the interface components
    Object.keys(contentByLocationDict)
      .forEach
      ( (locationName, index) =>
        { // get value from the dictionary  by key
          var value = contentByLocationDict[locationName];
          
          // calculate the offset in pixels of the label
          //   default is to place the label just above the location (0, -25)
          var labelOffsetX = 0;
          var labelOffsetY = -25;
          if (value.labelOffsetX) labelOffsetX += value.labelOffsetX;
          if (value.labelOffsetY) labelOffsetY += value.labelOffsetY;

          // build the Cesium Entity to add
          //   (sadly the cesium API page doesnt link to individual entries)
          //   but the API page is here: https://cesiumjs.org/refdoc/
          var entityToAdd =
            { // this is used for the infobox heading
              name: locationName,
              // long lat
              position : Cesium.Cartesian3.fromDegrees(value.longditude, value.latitude),
              // not used
              viewFrom: new Cesium.ConstantPositionProperty(Cesium.Cartesian3(0,0, 30000)),
              
              // written label on map
              label: 
              { 
                      text: locationName, 
                      font: '28pt Helvetica', 
                      
                      scale: 1.0, 
                      
                      verticalOrigin: Cesium.VerticalOrigin.CENTER, 
                      pixelOffset: new Cesium.Cartesian2(labelOffsetX, labelOffsetY),


                      style: Cesium.LabelStyle.FILL_AND_OUTLINE, 
                      fillColor: Cesium.Color.BLACK,
                      outlineColor: Cesium.Color.YELLOW,
                      
                      // this used to shrink the labels when the user zooms out
                      scaleByDistance: new Cesium.NearFarScalar(1.5e2, 1.5, 4.0e7, 0.0),
                      // this is used to make the shrinking look more accurate
                      pixelOffsetScaleByDistance: new Cesium.NearFarScalar(1.5e2, 1.0, 4.0e7, 0.1),
              },
              point: 
              {       // A red dot for the location
                      color: new Cesium.Color(1.0, 0.0, 0.0, 1.0),
                      pixelSize: 4
              },
              // insert the stylesheet into the infobox iframe
              description: 
                '<link rel="stylesheet" type="text/css" href="css/tmforum.globe.visual.tools.css">' +
                ''
                ,
          }
          // add the pdf and its image if necessary
          if (value.pdf)
          { entityToAdd.description += '<p class="description pdf"><a href="'+value.pdfURL+'" target="_blank" download >Download ' + locationName + ' PDF Case Study </a></p>';
            if (! value.video)
            { entityToAdd.description += '<p class="description video image"><img height="360px" width="90%" src="'  + value.pdfURL + '.jpg"></img></p>';
            }
          }  
          // add the embeded HTML content
          if (value.video)
          { entityToAdd.description += '<p class="description video">'  + value.video  +'</p>';
          }
          
          // add the entity to the viewer entityCollection
          viewer.entities.add(entityToAdd); 
        }
      );
```
