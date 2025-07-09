
# Dropdown

This component implements a dropdown menu that appears when the user hovers over a specified element. See：[DropDown Component Code](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/src/app/components/dropdown/index.tsx)

![dd](https://github.com/Fupaopaopaopao/compnents-lib/blob/main/public/dd.gif)
 

## Using `absolute` for positioning the floating menu

The dropdown container is positioned with `absolute`, allowing it to break out of the normal text flow and float independently. This prevents it from affecting the layout of surrounding elements. To ensure the dropdown appears above other elements, `z-50` is applied for higher stacking priority.

```tsx
<div className="relative" onMouseEnter={handleMouseEnter} onMouseLeave={handleMouseLeave}>
  <div>{props.children}</div>
  <AnimatePresence>
    {showDrop && (
      <motion.div
        className="absolute mt-2 rounded shadow-lg bg-white border border-slate-200 p-2 z-50 w-50"
        initial={{ scale: 0.9, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        exit={{ scale: 0.9, opacity: 0 }}
        transition={{ duration: 0.2 }}
      >
        ...
      </motion.div>
    )}
  </AnimatePresence>
</div>
```

## [Framer Motion](https://www.framer.com/motion/) Integration

This component uses [Framer Motion](https://www.framer.com/motion/) to animate the dropdown menu when it becomes visible — scaling up and fading in smoothly. As shown in the code above, this animation library works well alongside Tailwind CSS.

## Simplified Logic

```tsx
const handleMouseEnter = () => {
  // clear existing timer
  // setShowDrop = true
};

const handleMouseLeave = () => {
  // start a timeout to hide dropdown after delay
};

<div className="relative" onMouseEnter={...} onMouseLeave={...}>
  {/* showDrop must be controlled here to prevent the dropdown from disappearing immediately when the cursor leaves the trigger */}
  {/* It's important to clear the timer on mouse enter, otherwise the dropdown will still hide after the delay */}
  {children}
  {showDrop && (
    // render dropdown items
    // after clicking an item, setShowDrop = false
  )}
</div>
```

---

# Dropdown
这个组件实现了一个通过hover某元素可以出现一个悬浮菜单。
## 使用`absolute`是容器整体脱离文本流从而实现悬浮。
使用absolute的元素将不会影响其他元素的排布，并使用`z-50`尽量让菜单覆盖在其他元素之上。
```ts
<div className='relative' onMouseEnter={handleMouseEnter} onMouseLeave={handleMouseLeave}>
        <div>{props.children}</div>
        <AnimatePresence>
            {showDrop &&(
            <motion.div className='absolute mt-2 rounded shadow-lg bg-white border border-slate-200 p-2 z-50 w-50'
               initial={{ scale: 0.9, opacity: 0 }}
            animate={{ scale: 1, opacity: 1 }}
            exit={{ scale: 0.9, opacity: 0 }}
            transition={{ duration: 0.2 }}> ...
```
## framer motion
在这里，引入了一个动画效果包来实现当下拉菜单visiable，放大且淡入的效果。具体可以查看上文代码，这个动画效果库与tailwind兼容。
## 简化实现
```ts
const handleMouseEnter = () => { // clearTimer; setShowDrop = true};
const handleMouseLeave = () => { // SetTimer to trunoff Dropdown}
<div className="relative" onMouseEnter={} onMouseLeave={}> 
// showDrop必须在这里设置，不然当鼠标移出按钮的时候，dropdown会消失，并且我们需要设置一个timeout来方式鼠标离开区域，下拉菜单立即消失
// 进入的时候记得清除计时器，不然时间到了之后菜单还是会消失
{children}
{showDrop && {
  // render items
  // after click item, setshowDrop = false
}}
</div>
```