# Copy On Write

## repo

https://github.com/mingzi47/starry-next/tree/cow

https://github.com/mingzi47/arceos/tree/cow

## 进度

能够复用整个 `AddrSpace` 的最底层页表项

- [x] x86_64

### 改进

- 页面计数
- 需要一个只插入 `Memarea` 不映射页表的 api
- 需要一个遍历 `pte` 的 api, 简化大页判断



## 其他

[osdev](https://wiki.osdev.org/Exceptions#Page_Fault)

[Linux mm](https://www.cs.columbia.edu/~junfeng/13fa-w4118/lectures/l20-adv-mm.pdf?utm_source=chatgpt.com)
