this function

```javascript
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
addContent
        ( "Bonn", 
          50.7374, 7.0982, 
          '<iframe src="https://player.vimeo.com/video/182895880?title=0&byline=0&portrait=0" width="100%" height="360" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>',
          "BonnCaseStudy.pdf",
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

The rest of the behaviour is documented in the Cesium documentation, which can be found here:
https://cesiumjs.org/refdoc/

