## 只播放一次的動畫
回傳特定類型的數值，例如：[ScalarSignal](https://sparkar.facebook.com/ar-studio/learn/reference/classes/reactivemodule.scalarsignal), [PointSignal](https://sparkar.facebook.com/ar-studio/learn/reference/classes/reactivemodule.pointsignal)

```JavaScript

plane0.transform.y = new PFTween(0, 1, 1000).scalar;
```

## 可重複播放的動畫
回傳 PFTweener，其控制方式與 [TimeDriver](https://sparkar.facebook.com/ar-studio/learn/reference/classes/animationmodule.timedriver#example) 相當相似

```JavaScript
const moveY = new PFTween(0, 1, 1000).bind(v => plane0.transform.y = v.scalar).apply();
// moveY.replay(); // play it again
```

## 可等待的動畫
回傳 Promise，可等待播放結束，或是使用 `PFTween.concat()` 或 `PFTween.combine()` 處理動畫的串聯、並聯，[點這裡進一步了解](https://github.com/pofulu/sparkar-pftween/wiki/串聯、並聯動畫-Clip)

```JavaScript
const moveY = new PFTween(0, 1, 1000).bind(v => plane0.transform.x = v.scalar).clip;
const moveX = new PFTween(0, 1, 1000).bind(v => plane0.transform.y = v.scalar).clip;   
moveY().then(moveX);
```