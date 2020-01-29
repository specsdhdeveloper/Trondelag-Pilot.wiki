# Some details on the integration of the ESRI mapping API

In order to be able to use the ESRI JS API into an angular app, we had to make use of [esri-loader](https://github.com/Esri/esri-loader), a library that helps loading Dojo-based dependencies into the app.

We highly recommend referring to the introductory video of [esri loader in angular](https://www.youtube.com/watch?v=U8wC0O6-GZk). Our code is based on the [scaffolding examples](https://github.com/andygup/angular-plus-arcgis-javascript-presentation) they provide. We used the [7-async-observables](https://github.com/andygup/angular-plus-arcgis-javascript-presentation/tree/master/sample_apps/7-async-observables) example and started from there.

Also of interest is the [arcgis Angular documentation](https://developers.arcgis.com/javascript/latest/guide/angular/)

## Loading the ESRI JS API
Taken from the examples were `esri-map` component and `esri-map` service. The syntax is a bit different for loading components than it would be normally in angular because we are using `esri-loader`. In `esri-map-component` we do the initialization of the components and load the WebScene and the layers we need. The map features and the 3D objects are loaded through the ArcGIS Online REST API. For map we use [Feature layers](https://developers.arcgis.com/javascript/latest/api-reference/esri-layers-FeatureLayer.html) that are loaded through  a [WebScene](https://developers.arcgis.com/javascript/latest/api-reference/esri-WebScene.html). We recommend looking at the [API Samples](https://developers.arcgis.com/javascript/latest/sample-code/), especially the full **CodePen** samples to learn how to integrate new features.

## Interaction with RXJS Observables
The interaction with the map is done through **bidirectional async communication** between `esri-map-component.ts` and `esri-map-service.ts` throug **RXJS Observables**. The syntax is quite difficult to grasp in the beginning but that ensures we can notify **back and forth** between UI components and the map interface. It uses a subscription mechanism that is illustrated at [32:45](https://youtu.be/U8wC0O6-GZk?t=1965) in the video. We used this to sequentially navigate through all the destinations saved in the `esri-map-service`. In `develop` that functionality is broken at the moment but it is not needed.

## Map transitions and viewpoint edition
There is a basic viewpoint edition mechanism implemented. when you click the **viewpoint** button it prints the current position of the camera the console This info can be inserted in the `esri-map-component.ts` 's `panMap(viewpoint)` method through the other buttons.




