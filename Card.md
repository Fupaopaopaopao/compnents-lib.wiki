


# Card

The purpose of building this Card component is to further explore how to use Tailwind CSS utility classes effectively, as well as how to create simple interactive effects with Tailwind. See: [Card Component Code ](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/src/app/components/card/index.tsx)

## Card Hover Effects

When hovering over the component, three main visual changes occur:

1. The parent container moves slightly and scales up;
2. The image section shrinks proportionally with smooth scaling;
3. The text section expands to reveal more content.

### Hover on Parent Container

We use a combination of `transition` utilities to animate the card when hovered.
[Translate utilities](https://tailwindcss.com/docs/translate)

```html
<div className="transition duration-300 ease-in-out hover:-translate-y-1 hover:scale-105">
</div>
```

Also, note the use of the `group` utility to coordinate hover effects between parent and child elements. In the example below, hovering on the parent element will trigger changes in its children:

```html
<div className="group">
  <div className="group-hover:...">...</div>
</div>
```

### Hover on Image

For the image container, we apply `aspect-[]` to dynamically change the aspect ratio on hover. Combined with `object-cover`, this enables a smooth scaling effect.
**Note:** Aspect ratios usually calculate height based on width, which works well in our current layout context.
See: [Object-fit utilities](https://tailwindcss.com/docs/object-fit)

Additionally, `object-cover` ensures the image maintains its proportions while filling the container. Alternatively, `object-fill` can be used to stretch the image to fit.

### Hover on Text Section

We use `line-clamp-[]` to truncate text when collapsed.
It’s worth noting that `flex-1` allows an element to grow and fill the available space, ignoring its intrinsic size.
This differs from `flex-auto`, which respects the intrinsic size but still allows grow/shrink behavior within the container.

## Suggestions for Improvement

Consider replacing the `paragraph` prop with `{children}` to allow greater flexibility and reusability of the component content.
---
# Card
实现卡片组件的目的是进一步了解Tailwind的样式使用方式以及了解如何通过Tailwind实现简单的动态效果。
## Card的Hover效果
当鼠标悬停在组件上方时，组件的三个部分发生了变化，包括父组件相对位置的移动，变大；图片部分占比变小且等比例缩放；文字部分展开显示文本内容。
### 父组件的Hover
在父组件中依旧使用transition组合来达到悬停触发动画的效果。 [translate transition](https://tailwindcss.com/docs/translate)
```html
<div className="trainsition duration-300 esae-in-out hover:-translate-y-1 hover:scale-105">
</div>
```
同时，需要注意到组件使用`group`来实现组件内所有部分的联动响应。以下例子当hover作用于父组件是，子组件将发生对应改变。
```html
<div className="group">
<div className="group-hover:...">...</div>
</div>
```
### img的Hover
对于图片部分，我们使用`aspect-[]`改变hover前后图片容器的长宽比，配合`object-cover`实现前后流畅的缩放。**注意**：apect-ratio可能优先根据宽度设置高度，因此这种组合在我们目前的上下文内容是可行的。[Object-fit](https://tailwindcss.com/docs/object-fit) 除此之外，`object-fit`可以调整元素在容器中的展示方式，这里我们使用`object-cover`来使图片等比缩放（或者可以使用`object-fill`让图片拉伸以覆盖容器）。
### 文本部分的Hover
使用`line-camp-[]`来省略文字。值得注意的是`flex-1`可以是元素自动占满，更准确的说法是，他会忽略元素的原始长宽根据剩余空间来grow或者shrink。与之不同的是`flex-auto`，根据元素的原始长宽但同时支持岁容器空间grow-shrink。
## 改进建议
将文本`paragraph`的部分改进为`{children}`可以增加组件编辑自由度。

![Card](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/public/card.gif)
 