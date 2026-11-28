# Backcountry Run

A 3D off-road driving game that runs in the browser. Built with Three.js.

Drive a quad, a pickup truck or a dirt bike around a valley with a river, forest trails and wildlife. The game modes are Racing (laps with medal times), Exploring, Rescue and Treasure hunt.

## Learning (gem houses)

Twelve gem houses hide around the valley. Stop at a door to get a question (read out loud), then a small counting or number job inside. Pick the subjects in Settings: Reading, Writing (spelling), Math, Science and Bible (a short character story first, then "which character is this?" later), plus Easier / Just right / Harder. A correct answer before the timer runs out earns 5 points; after the timer, 4.

- 🪙 Coins buy vehicles in the shop lot next to the garage (dune buggy, monster truck, airplane, helicopter, fighter jet).
- 💎 Gems buy upgrades at the garage workbench (engine, tires, gas tank, paint).
- ⛽ Fuel fills the tank. When it runs dry you can still crawl along slowly.
- ⭐ Stars unlock superpowers: turbo, super jump, bear buddy, fuel saver.

Each player logs in with a name, password, age and grade, and the grade sets the starting difficulty. The "Who's playing?" list shows every time the game opens. Saves stay on the device and the web address they were made on, so always open the game from the same link (and not in private browsing). A parent can reset a forgotten password with the parent PIN.

Buying anything takes a second tap, and paint colors you already bought are free to switch back to. The Parent corner lists recent points earned and spent. The log cabin and red garage from the start also stand in the valley, with a 🏠 sign you can see from anywhere. Stop in front of the garage after a ride to hop off and walk around home. The 🔊 button at the top turns sound on and off; turning it off and on again always restarts the sound.

Settings → Parent corner is behind a 4-digit parent PIN. Each day starts with 30 minutes of normal riding, where every gem house prize takes questions. He never rides more than 10 minutes without answering a question (one pops up if he skips the houses). After the 30 minutes, a 5-question school session unlocks 10 more minutes, again and again. Each chore a parent ticks adds 10 minutes. All of these numbers can be changed in the Parent corner, along with the answer timer, read-aloud and free play, and it shows what needs practice.

## Controls

- **Keyboard:** WASD or the arrow keys to drive, Space for the handbrake, R to reset, C to change the camera, H for the horn.
- **Touch:** the steering slider is on the left; the gas and brake slider is on the right.
- **Game controller:** RT or A for gas, LT or B to brake, left stick steers, RB handbrake, Y camera, X horn, LB reset, left stick click jump, right stick click turbo, View steps the arrow through the gems and home, Menu opens the menu, D-pad left/right highlights a vehicle (A switches to it at the start, B cancels), right stick looks around, left stick up/down also drives. At home: D-pad or LB/RB picks the rider, A chooses, X or Y rides the vehicle you're standing next to. In menus and windows the D-pad moves, A presses (and steps a dropdown to its next choice), B closes. Settings → Game controller shows a live button test.

## Flying

The airplane, helicopter and fighter jet start at the airstrip beside home. Hold the gas: the engine revs up first, then the plane rolls down the runway and lifts off once it is fast enough (it needs a much longer run on grass). The helicopter spins up its rotor and lifts straight up. Steering turns, and brake slows to landing speed and comes down gently.

The right stick (up and down only), the ▲ ▼ touch buttons or the E and Q keys change the height without changing speed; let go and it holds that height and stays clear of the hills.

Two gauges show while flying: an artificial horizon (how level the wings and nose are) and an altimeter (how high). Letting the speed drop too low stalls the plane and it falls until the gas is back on. A landing that is too hard, a dive into the ground, or touching down with the wings banked is a crash; how hard a landing can be follows the crash setting in Settings.

At home, the ⚙️ button at the top right opens Settings, the Parent corner, the player list and "Change rider".

## 3D models

The deer, stags, foxes and the dog are free public-domain (CC0) models by [Quaternius](https://quaternius.com), stored in `models/` (each .glb file is packed as text inside a small script so any web host can serve it). The quad, dirt bike, dune buggy, 4x4, light aircraft and helicopter are free public-domain (CC0) models from [tevy](https://tevy.dev), converted to plain glTF textures so three.js r128 can read them. The five riders, the rescue victims and the fighter jet are tevy models too. They load after the game starts; if they can't be fetched the game falls back to its built-in block animals. `lib/` holds the three.js r128 glTF loader (MIT license). The world is about 2.8 km across: the detailed home valley with the trail sits in the middle, surrounded by hills, pine forests and snowy mountains on a coarser grid. The river runs downhill the whole way and leaves through a canyon in the mountains.

## Emergencies

While you ride, a red alarm can go off. Race to the red beam. On the ground, stop next to the person and bring them to the 🏥 rescue base near home. In the helicopter, hover 10 to 30 m over them while the crew lowers a rescuer on the hoist rope (radio messages tell you what's happening), then land on the 🏥 pad. In the plane or jet, fly low over the beam to drop supplies by parachute. Rescues pay coins and stars. Alarms can be turned off in Settings.

Planes and the helicopter only taxi when you press the gas. They take off only when you press ▲ (or push the right stick up), and planes need to be going fast enough first.

## Airport

Beside the runway there is an apron with a hangar you can taxi into, a control tower and a fuel stop. Stop under the fuel canopy to fill up (1 coin buys 2 litres). A glowing ring floats above every gem house: fly an aircraft through it for 2 points of that house's kind.

## On foot

Stop anywhere (land first in an aircraft) and press GET OUT, the F key, or hold Y on a controller for half a second. Walk with the same steering and gas controls (hold the handbrake button to run), then go back to the vehicle and press GET IN.

## Sound

All engine sounds are made in the browser (no sound files): each vehicle has its own engine voice, the helicopter has a rotor thump and turbine whine, the plane a propeller buzz, and the jet a roar.

## Play

Open `index.html` in a browser, or visit the GitHub Pages address for this repository.
