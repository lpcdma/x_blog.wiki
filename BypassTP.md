# 2024
## TP
1. 崩溃堆栈寄存器找到so区间的值X27？
2. 崩溃堆栈寄存器找到so区间的值X25？
3. exit_group,需要patch掉

## TERSAFE
1. 找force字符串关联的两个函数
2. 将SVC 0系统调用相关的全部干掉

# 2026 tprt
## lldb
```
breakpoint set --shlib libtprt.so --func-regex '.*' //全量跟踪
breakpoint command add
bt 5
register read pc lr
continue
DONE //手动输入
```

## AI
```
ida pro mcp已经连接
找找g_tprt_ori_array_ptr所有引用函数中反编译代码汇总包含0x2026以及0x2026xxxx的函数
```
## 人类
```
patch了两个地方,崩溃时他会创建两个线程，打印堆栈把对应的逻辑patch了
```
