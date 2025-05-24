
## 设计

### 想法

1.只在 fork 中复制 `aspace` 时开始记录页面引用计数，在结构体 A 中记录已经映射的物理页（跳过共享内存, 内核内存）。
发生page fault时，是 A 中的物理页，并且是写异常，执行 COW 的 pge fault.

2.将页面引用计数放到 `Bankend` 中

### api
复制页表
copy_mappings_from，clear_mappings

## 分析

实现 COW 特性包括三个部分，识别内存为 COW， 处理 page fault 和 物理页引用计数。

- COW flag
  - 虚拟内存标记写，物理内存标记读
- page fault
  - 判断条件：写内存失败，物理页存在，虚拟内存有写标记(需要判断是否是共享内存)
- page reference count（有两种实现方式）
  1. 全局物理页面管理器
  2. 在每个 MemArea 分别对已映射的物理页引用计数

主要分析 page reference count

## ByteOS

进程中的 `MemArea` 记录物理页计数。（简单易实现）

```rust
pub struct MemSet(Vec<MemArea>);

pub struct MemArea {
    pub mtype: MemType,
    pub mtrackers: Vec<MapTrack>,
    pub file: Option<Arc<dyn INodeInterface>>,
    pub offset: usize,
    pub start: usize,
    pub len: usize,
}

pub struct MapTrack {
    pub vaddr: VirtAddr,
    pub tracker: Arc<FrameTracker>,
    pub rwx: u8,
}
```

clone `MemArea` 同时增加物理页的引用计数

```rust
//kernel/src/tasks/task.rs:307:pub fn cow_fork(self: Arc<Self>) -> Arc<Self>

// cow fork
pcb.memset.iter().for_each(|x| {
    let map_area = x.clone();
    map_area.mtrackers.iter().for_each(|x| {
        new_task.map(x.tracker.0, x.vaddr, MappingFlags::URX);
        self.map(x.tracker.0, x.vaddr, MappingFlags::URX);
    });
    new_task.pcb.lock().memset.push(map_area);
});
```

## DragonOS

全局页面管理，与 Linux 相似。
可以减少对依赖 api 的修改（不需要记录 VMA 的情况）。

```rust
pub struct PageManager {
    phys2page: HashMap<PhysAddr, Arc<Page>>,
}

pub struct Page {
    inner: RwLock<InnerPage>,
    /// 页面所在物理地址
    phys_addr: PhysAddr,
}

pub struct InnerPage {
    /// 映射到当前page的VMA，同时作为引用计数
    vma_set: HashSet<Arc<LockedVMA>>,
    /// 标志
    flags: PageFlags,
    /// 页面所在物理地址
    phys_addr: PhysAddr,
    /// 页面类型
    page_type: PageType,
}
```

## 其他

[Linux mm](https://www.cs.columbia.edu/~junfeng/13fa-w4118/lectures/l20-adv-mm.pdf?utm_source=chatgpt.com)
