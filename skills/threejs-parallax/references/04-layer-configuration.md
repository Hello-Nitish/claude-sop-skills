## Layer Configuration

To define a layer, compute the aspect ratio from the asset's pixel dimensions:

```
aspectRatio = pixelWidth / pixelHeight
```

Then call:
```javascript
makeLayer(texture, SIZE, SIZE / aspectRatio, [X, Y, Z], PARALLAX_FACTOR, RENDER_ORDER)
```

### Example 1 — "AI Glasses" card (3 layers, assets spread diagonally)

```javascript
// bg.png:          896×680 → aspect 1.318
const bgLayer  = makeLayer(bgTex,  4.44, 4.44 / 1.318,  [ 0.28, -0.05, -1],   0.06, 0);

// MRB-display.png: 812×692 → aspect 1.174 — lower-right
const mrbLayer = makeLayer(mrbTex, 3.50, 3.50 / 1.174,  [ 0.90, -1.40, -0.5], 0.20, 1);

// RBM.png:         738×500 → aspect 1.476 — upper-left
const rbmLayer = makeLayer(rbmTex, 3.00, 3.00 / 1.476,  [-1.00,  1.20,  0],   0.38, 2);

// Scroll: foreground layers spread apart diagonally
bgLayer.userData.scrollFX  =  0.00; bgLayer.userData.scrollFY  =  0.06;
mrbLayer.userData.scrollFX =  0.45; mrbLayer.userData.scrollFY = -0.20;  // drifts right + down
rbmLayer.userData.scrollFX = -0.40; rbmLayer.userData.scrollFY =  0.30;  // drifts left + up
```

### Example 2 — "Quest Cash" card (4 layers, characters + floating object)

```javascript
// bg_2.png:      1320×990 → aspect 1.333
const bgLayer     = makeLayer(bgTex,     4.80, 4.80 / 1.333,  [ 0.00,  0.00, -1],   0.06, 0);

// person 1.png:   818×1186 → aspect 0.69 — LEFT character
const personLayer = makeLayer(personTex, 3.23, 3.23 / 0.69,   [-1.40,  0.60, -0.9], 0.20, 1);

// TAYA user.png:  854×1140 → aspect 0.749 — RIGHT character
const tayaLayer   = makeLayer(tayaTex,   2.64, 2.64 / 0.749,  [ 1.40, -0.05,  0.5], 0.20, 2);

// wallet.png:     866×868 → aspect 1.0 — floating foreground object
const walletLayer = makeLayer(walletTex, 2.40, 2.40 / 1.0,    [-0.05,  0.80,  0.0], 0.38, 3);

// Scroll: characters split left/right, wallet floats up
bgLayer.userData.scrollFX     =  0.00; bgLayer.userData.scrollFY     =  0.06;
personLayer.userData.scrollFX = -0.55; personLayer.userData.scrollFY =  0.00;  // drifts left
tayaLayer.userData.scrollFX   =  0.55; tayaLayer.userData.scrollFY   =  0.00;  // drifts right
walletLayer.userData.scrollFX =  0.00; walletLayer.userData.scrollFY =  0.36;  // floats up
```
