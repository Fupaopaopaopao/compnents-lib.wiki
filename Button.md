## Button
[Button Component](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/src/app/components/button/index.tsx)  

![Button](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/public/btn.gif)

As the very first component in this library, the Button serves as a way for me to revisit and reinforce my understanding of Tailwind CSS. While I’m already well-versed in vanilla CSS and React from past work experience, the complexity of Tailwind's utility class names still takes some time to get used to. Therefore, in designing this Button component, I intentionally incorporated a variety of animations and transitions to help familiarize myself with class naming in Tailwind.

### Ping Animation

I wanted to create a ripple-like effect that spreads outward when the button is clicked. To achieve this, I used Tailwind’s `animate-ping` class. It’s important to ensure that the ping layer is synchronized in position with the button itself. This is done by setting the parent container to `relative` and the ping layer (child element) to `absolute`. The use of `inset-0` allows the child element to fully cover the parent, thereby creating the desired spreading animation effect.

> `hover:-translate-y-1`: Moves the element upward by 0.25rem (4px) on hover.
> `-translate-y-1` is a transform utility that shifts the element in the Y-axis. The `-` indicates upward direction, and `1` corresponds to `0.25rem` in Tailwind’s spacing scale.

```ts
const handleClickPing = () => {
  setShowPing(true);
  setTimeout(() => setShowPing(false), 400);

  if (props.onClick) {
    props.onClick();
  }
};
```

When the button is clicked, `showPing` is set to `true`, and a `setTimeout` resets it back to `false` after 400ms to control the animation duration.

### Simplified Component Example

```ts
const handleShowPing = () => {};

<button onClick={handleShowPing} className="relative overflow-hidden ...">
  {showPing && (
    <span className="absolute inset-0 animate-ping ..." />
  )}
  {label}
</button>
```

---

Button 作为组件库中的第一个组件，主要作用是帮我回忆Tailwind.css的具体内容。尽管在过去的工作经历中，我已经充分了解了原生css以及react，然而过于复杂的tailwind css name还是需要一段时间去回忆。因此对于Button的设计，我引入了相当多的动画以及transition来熟悉classname。

### Ping动效
我希望实现一种在点击按钮时扩散开的效果，因此引入了tailwind当中的`animate-ping`。值得注意的是，这个Ping图层必须与button的位置同步。因此我们在父组件中加入`relative`并在子组件也就是Ping图层中加入`absolute`，使得子组件和button父组件的位置保持同步。`inset-0`的引入可以使得子组件填满父容器已营造扩散效果。

> `hover:-translate-y-1` y轴向上移动1
-translate-y-1 是一个变换类，表示在 Y 轴方向上向上移动 0.25rem（4px）；负号（-）表示方向：向上；数字 1 是 Tailwind 的尺度单位，对应 0.25rem。

```ts
  const handleClickPing = () => {
    setShowPing(true);
    setTimeout(() => setShowPing(false), 400);

    if(props.onClick){
      props.onClick();
    }
  };
```
当点击按钮时，我们讲showPing设置为true，并定时400ms自动设置为false来控制动画时长。

### 组件简化实现
```ts
const handleShowPing=()=>{};

<button onClick={handleShowPing} className="relative overflow-hidden...">
{showPing && (
    <span className="absolute inset-0 animateping...."/>
)}
{label}
</button>
```