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