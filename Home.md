# Copy On Write

## repo

https://github.com/mingzi47/starry-next/tree/cow

https://github.com/mingzi47/arceos/tree/cow

## 进度

能够复用整个 `AddrSpace` 的最底层页表项

- [x] x86_64

```text
[  1.517418 0:4 axmm::aspace:452] used_pages = 18151
[  1.517469 0:4 axmm::aspace:467] area start: VA:0x1000, end: VA:0x2000, flags : READ | USER
[  1.517690 0:4 axmm::aspace:467] area start: VA:0x2000, end: VA:0x3000, flags : READ | EXECUTE | USER
[  1.517859 0:4 axmm::aspace:467] area start: VA:0x3000, end: VA:0x4000, flags : READ | USER
[  1.518063 0:4 axmm::aspace:467] area start: VA:0x4000, end: VA:0x5000, flags : READ | USER
[  1.518242 0:4 axmm::aspace:467] area start: VA:0x5000, end: VA:0x6000, flags : READ | WRITE | USER
[  1.518489 0:4 axmm::aspace:467] area start: VA:0x4001000, end: VA:0x4098000, flags : READ | EXECUTE | USER
[  1.518894 0:4 axmm::aspace:467] area start: VA:0x4098000, end: VA:0x4099000, flags : READ | USER
[  1.519088 0:4 axmm::aspace:467] area start: VA:0x4099000, end: VA:0x409d000, flags : READ | WRITE | USER
[  1.520444 0:4 axmm::aspace:467] area start: VA:0x40000000, end: VA:0x40001000, flags : USER
[  1.520579 0:4 axmm::aspace:467] area start: VA:0x40001000, end: VA:0x40010000, flags : READ | WRITE | USER
[  1.520756 0:4 axmm::aspace:467] area start: VA:0x40010000, end: VA:0x40011000, flags : READ | EXECUTE | USER
[  1.520931 0:4 axmm::aspace:467] area start: VA:0x7ffeffff0000, end: VA:0x7fff00000000, flags : READ | WRITE | USER
[  1.521138 0:4 axmm::aspace:494] used_pages = 18161
```

### 改进

- 页面计数
- 需要一个只插入 `Memarea` 不映射页表的 api
- 需要一个遍历 `pte` 的 api, 简化大页判断



## 其他

[osdev](https://wiki.osdev.org/Exceptions#Page_Fault)

[Linux mm](https://www.cs.columbia.edu/~junfeng/13fa-w4118/lectures/l20-adv-mm.pdf?utm_source=chatgpt.com)
