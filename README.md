# Winter road, test environment

A 6.7 km road that loops around an empty town: past the blocks, over a river, up through pine hills, through an abandoned hamlet and back. There is no car and no driving physics in it yet. All files sit in one folder.

## Put it online
1. Unzip.
2. On GitHub, make a repository, choose Add file, Upload files, and drag in **all the files** (not the zip, not a folder). There are fewer than 100 and none is over 25 MB.
3. Settings, Pages, Deploy from a branch, `main`, `/ (root)`, Save. The address appears after a minute or two.

Opening index.html by double-click does not work: browsers block it. To try it at home, run `python3 -m http.server` in the folder and open http://localhost:8000.

## Controls
| Key | What it does |
|---|---|
| W A S D or arrows | move |
| Shift | faster |
| Drag | look |
| Right mouse button or Z | zoom |
| Q, E | camera lower, higher |
| F | dash-cam look on or off |
| R | ride around the loop, W and S change speed |
| V | fly |
| 1 to 9 | places to look at |
| C | settings: every camera effect by itself, haze, grey surfaces, detail, sharpness, "30 pictures a second" limit |
| H | hide the text and buttons |

Phone: stick to move, drag to look, buttons for the rest. Hold it sideways. Phones start in Light detail; `?q=full` or `?q=light` at the end of the address forces one.

| Key | Place | Metres from the start |
|---|---|---|
| 1 | Start, past the town | 0 |
| 2 | Pothole with water | 8 |
| 3 | Town across the valley | 100 |
| 4 | Pines and rock, climbing | 1760 |
| 5 | The town from the hills | 2190 |
| 6 | The empty factory | 3765 |
| 7 | The abandoned hamlet | 4400 |
| 8 | Village on the far slope | 5030 |
| 9 | Tree trunks and forest floor | 62 |

## What is real and what is made
- **Photographed or scanned (CC0):** the sky, and all the light, which is worked out from that sky; road, ground, wall, roof and bark surfaces; stones, boulders, rock faces, logs, stumps, roots, branches, tyres, barrels, bags, bench, cabinets, wooden poles, concrete barriers, pines and spruces, grass blades, leaves, dry stalks.
- **Put together from a ready-made kit:** the empty factory, from Poly Haven's Modular Factory Facade. It is a generic old factory and not a particular Soviet building.
- **Made by code or modelled for this scene:** bare trees and bushes, birch bark, apartment blocks, cottages, village, church, bus shelter, heating pipe, crash barrier, concrete poles, signs, bridge, river, land, town chimneys and towers.
- **Estimated by eye:** haze, wear, camera settings, building sizes. Nothing is copied from a real place or measured from a real dash camera.

## Where the speed comes from
- Only things inside the camera's view are sent to the graphics chip.
- From about 200 m, one flat picture stands for a group of trees. Closer trees step down in three stages.
- Far ground and far road use a much simpler surface.
- Haze is worked out at triangle corners instead of at every pixel.
- Ground and plants are built in the background as you move, and dropped behind you.
- The picture is capped at about 2.1 million pixels (1080p) on large screens. Raise Sharpness in settings to go past that; it costs speed.

Compared with the first version on the same software renderer (no graphics card, 1280 x 720): about 0.27 to 0.67 million triangles a frame instead of 2.4 to 2.8 million, and a frame takes about 15 to 30 percent less time. The gain on a real graphics card has not been measured.

## Known weak spots
- Forest floor is flat pictures with loose leaves on top. It looks soft from close up.
- Tufts of grass are crossing flat cards. You can see that from straight above.
- Pines and spruces are pictures at every distance. They fade out if the camera gets within a few metres.
- Bare trees further than about 50 m are pictures too, and can be seen to swap, most of all when flying.
- The church, village and factory are meant for a distance. They are plain if you zoom in or fly close.
- Trees do not move in the wind.
- Puddle reflections are simplified: sky and a rough tree line, not a true mirror.
- Speed on a real graphics card or phone has not been measured.

## Joining it to the driving simulator
`world.js` has no graphics in it. `height(x, z)` gives the ground under a wheel. `locate(x, z)` finds the nearest point of the road and sets `LT` (metres right of the middle) and `LV` (metres along; it counts down as you drive from the start, so metres driven = 40 - LV). `pos(v, t)` and `heading(v)` go the other way. `bend(v)` and `lean(v)` give the curve and the cross slope. `treeBlock` lists the trunks. The steepest part is 9.4 percent and the tightest bend has a radius of 113 m. Axes here: x right, y up, z towards the start. The simulator uses x forward, y left, z up. The physics still needs hills, camber and solid trees and barriers first.

## Sources
Poly Haven and ambientCG publish everything under CC0 (no conditions). The files were fetched from a public GitHub copy of both libraries (github.com/zuujis-cc0), then resized and recoloured. Links lead to the originals.

| Item | Library | Author | Used for | Page |
|---|---|---|---|---|
| asphalt_02 | Poly Haven | Rob Tuytel | road, long cracks | https://polyhaven.com/a/asphalt_02 |
| asphalt_04 | Poly Haven | Jenelle van Heerden, Sergej Majboroda | road | https://polyhaven.com/a/asphalt_04 |
| barrel_03 | Poly Haven | Serhii Khromov | barrels | https://polyhaven.com/a/barrel_03 |
| boulder_01 | Poly Haven | Rico Cilliers | boulders | https://polyhaven.com/a/boulder_01 |
| brown_mud_02 | Poly Haven | Rob Tuytel | ditch and mud | https://polyhaven.com/a/brown_mud_02 |
| concrete_road_barrier | Poly Haven | Amal Kumar | barriers | https://polyhaven.com/a/concrete_road_barrier |
| concrete_road_barrier_02 | Poly Haven | Amal Kumar | barriers | https://polyhaven.com/a/concrete_road_barrier_02 |
| damaged_plaster | Poly Haven | Amal Kumar | cottage walls | https://polyhaven.com/a/damaged_plaster |
| dead_tree_trunk | Poly Haven | Rob Tuytel | logs | https://polyhaven.com/a/dead_tree_trunk |
| dead_tree_trunk_02 | Poly Haven | Jenelle van Heerden, Rico Cilliers | logs | https://polyhaven.com/a/dead_tree_trunk_02 |
| dry_branches_medium_01 | Poly Haven | Rico Cilliers | branches | https://polyhaven.com/a/dry_branches_medium_01 |
| dry_decay_leaves | Poly Haven | Amal Kumar | forest floor | https://polyhaven.com/a/dry_decay_leaves |
| fir_sapling_medium | Poly Haven | Rico Cilliers, Rob Tuytel | fir trees (pictures) | https://polyhaven.com/a/fir_sapling_medium |
| fir_tree_01 | Poly Haven | Rico Cilliers, Rob Tuytel | spruce (pictures) | https://polyhaven.com/a/fir_tree_01 |
| forest_leaves_03 | Poly Haven | Dimitrios Savva, Rob Tuytel | forest floor | https://polyhaven.com/a/forest_leaves_03 |
| grass_medium_01 | Poly Haven | Rico Cilliers, Rob Tuytel | grass tufts | https://polyhaven.com/a/grass_medium_01 |
| grass_medium_02 | Poly Haven | Rico Cilliers | grass tufts | https://polyhaven.com/a/grass_medium_02 |
| modular_electricity_poles | Poly Haven | James Ray Cock | wooden poles in the hamlet | https://polyhaven.com/a/modular_electricity_poles |
| modular_factory_facade | Poly Haven | James Ray Cock | the empty factory (picture on a simple shape) | https://polyhaven.com/a/modular_factory_facade |
| old_tyre | Poly Haven | MP | tyres | https://polyhaven.com/a/old_tyre |
| overcast_soil_puresky | Poly Haven | Jarod Guest, Sergej Majboroda | sky and all the light | https://polyhaven.com/a/overcast_soil_puresky |
| painted_wooden_bench | Poly Haven | Kirill Sannikov | bus shelter bench | https://polyhaven.com/a/painted_wooden_bench |
| pine_tree_01 | Poly Haven | Rico Cilliers, Rob Tuytel | pine trees (pictures) | https://polyhaven.com/a/pine_tree_01 |
| rock_face_01 | Poly Haven | Dario Barresi | rock cuttings | https://polyhaven.com/a/rock_face_01 |
| rock_moss_set_01 | Poly Haven | Kless Gyzen | stones | https://polyhaven.com/a/rock_moss_set_01 |
| rock_moss_set_02 | Poly Haven | Kless Gyzen | stones in the hills | https://polyhaven.com/a/rock_moss_set_02 |
| rocky_trail | Poly Haven | Amal Kumar | shoulder and potholes | https://polyhaven.com/a/rocky_trail |
| roof_09 | Poly Haven | Rob Tuytel | roofs | https://polyhaven.com/a/roof_09 |
| root_cluster_01 | Poly Haven | Jenelle van Heerden, Rico Cilliers | roots on earth banks | https://polyhaven.com/a/root_cluster_01 |
| rough_concrete | Poly Haven | Dimitrios Savva | concrete | https://polyhaven.com/a/rough_concrete |
| rusty_metal_02 | Poly Haven | Rob Tuytel | heating pipe | https://polyhaven.com/a/rusty_metal_02 |
| sparse_grass | Poly Haven | Amal Kumar | verge | https://polyhaven.com/a/sparse_grass |
| tarred_gravel | Poly Haven | Dimitrios Savva | road, dark repairs | https://polyhaven.com/a/tarred_gravel |
| trashbag | Poly Haven | Benny Weimer | rubbish | https://polyhaven.com/a/trashbag |
| tree_stump_01 | Poly Haven | Rob Tuytel | stumps | https://polyhaven.com/a/tree_stump_01 |
| tree_stump_02 | Poly Haven | Rob Tuytel | stumps | https://polyhaven.com/a/tree_stump_02 |
| utility_box_01 | Poly Haven | James Ray Cock | roadside cabinets | https://polyhaven.com/a/utility_box_01 |
| weathered_brown_planks | Poly Haven | Dimitrios Savva, Rico Cilliers | cottage boards | https://polyhaven.com/a/weathered_brown_planks |
| weathered_planks | Poly Haven | Dario Barresi, Dimitrios Savva | cottage boards | https://polyhaven.com/a/weathered_planks |
| withered_grass | Poly Haven | Charlotte Baglioni | verge | https://polyhaven.com/a/withered_grass |
| wood_peeling_paint_weathered | Poly Haven | Dimitrios Savva, Rob Tuytel | cottage trim and doors | https://polyhaven.com/a/wood_peeling_paint_weathered |
| worn_mossy_plasterwall | Poly Haven | Amal Kumar | cottage walls | https://polyhaven.com/a/worn_mossy_plasterwall |
| worn_plaster_wall | Poly Haven | Dimitrios Savva | cottage trim | https://polyhaven.com/a/worn_plaster_wall |
| Asphalt021 | ambientCG |  | road, crazed | https://ambientcg.com/a/Asphalt021 |
| Bark007 | ambientCG |  | bark | https://ambientcg.com/a/Bark007 |
| Bark012 | ambientCG |  | bark | https://ambientcg.com/a/Bark012 |
| Bark014 | ambientCG |  | base of birch bark | https://ambientcg.com/a/Bark014 |
| Foliage002 | ambientCG |  | dry stalks | https://ambientcg.com/a/Foliage002 |
| LeafSet030 | ambientCG |  | fallen leaves | https://ambientcg.com/a/LeafSet030 |

three.js 0.170.0, MIT licence, see three-LICENSE.txt.
