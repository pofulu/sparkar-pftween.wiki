# Three Ways to Use PFTween
## One-Time Usage Animation

```javascript
plane0.transform.y = new PFTween(0, 1, 1000).scalar;
```

## Reusable Animation

```javascript
const moveY = new PFTween(0, 1, 1000).bind(v => plane0.transform.y = v.scalar).apply();
// moveY.replay(); // play it again
```

## Promise Animation

```javascript
const moveY = new PFTween(0, 1, 1000).bind(v => plane0.transform.y = v.scalar).clip;
const moveX = new PFTween(0, 1, 1000).bind(v => plane0.transform.y = v.scalar).clip;   
moveY().then(moveX);

```