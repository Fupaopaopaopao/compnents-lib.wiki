## Button
Button 作为组件库中的第一个组件，主要作用是帮我回忆Tailwind.css的具体内容。尽管在过去的工作经历中，我已经充分了解了原生css以及react，然而过于复杂的tailwind css name还是需要一段时间去回忆。因此对于Button的设计，我引入了相当多的动画以及transition来熟悉classname。

### Ping动效
我希望实现一种在点击按钮时扩散开的效果，因此引入了tailwind当中的`animate-ping`。值得注意的是，这个Ping图层必须与button的位置同步。因此我们在父组件中加入`relative`并在子组件也就是Ping图层中加入`absolute`，使得子组件和button父组件的位置保持同步。