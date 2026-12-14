# Models

3D model files (`.glb` / `.gltf`) used by `"model"` on a vehicle in `house.json`, for example
`"model": "zeekr-7x.glb"` loads `public/models/zeekr-7x.glb`.

- The model is scaled uniformly so its length matches the vehicle's `length`. Its longest horizontal
  side is taken as the car's length, it's set down on the ground, and it's centred on `position`.
  Add `"modelRotation": 180` if it faces the wrong way.
- Check the licence before using a model, especially one you'll publish in the public demo. Many
  free models on 3D sites don't allow redistribution.
- Keep files reasonably small (a few MB). Every file here is copied into the built site.

## Credits

- `zeekr_7x_2025.glb`: "Zeekr 7X 2025" by ItsDiyor (https://sketchfab.com/ItsDiyor), licensed
  CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/). Source:
  https://sketchfab.com/3d-models/zeekr-7x-2025-665a30d4c74048e4aec4749411844062. Changes: the
  display floor is removed and the white paint is recoloured green when loaded. The app also shows
  this credit on screen.
- `tesla-model-3-2024/source/2024_tesla_model_3.glb`: "2024 Tesla Model 3" by RBLXSupercars
  (https://sketchfab.com/RBLXSupercars), licensed CC-BY-4.0. Source:
  https://sketchfab.com/3d-models/2024-tesla-model-3-fd22be415215453693d67e33aa7812d0. Used
  unchanged; the app shows this credit on screen. (The `textures/` folder next to it is a copy of the
  textures already inside the .glb and isn't needed.)
- `car-trailer.glb`: "Car trailer model game ready for free PBR" by DynamicSAV
  (https://sketchfab.com/dynamicsav), licensed CC-BY-4.0. Source:
  https://sketchfab.com/3d-models/car-trailer-model-game-ready-for-free-pbr-f254b5c289dd4a318d11672cdc218aa2.
  Used unchanged (file renamed); the app shows this credit on screen.
