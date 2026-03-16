# Octree

## Linear Octree
Core Idea: 不显式保存完整的指针树，把空间中的格子用一个**紧凑的Key(e.g. Morton Code/Z-order)**标识，只存**有内容的节点**，到一个**线性容器**(Hash Table/排序数组etc.)

核心组成
* Depth: 你要的分辨率Solution(每层细分一次)
* Grid Coordinate(ix,iy,iz): 在某层depth下，点的格子坐标，范围[0,2^depth)
* Morton Index: 把(ix,iy,iz)的binary bit交错排序得到的整数(Z-order) e.g.(x0,y0,z0,x1,y1,z1...)
* Key: 通常用(depth,morton)对标识一个node

### Morton Code
3-Dimension EXAMPLE:
```cpp
static inline uint64_t Part1By2(uint32_t x) {
    uint64_t v = x & 0x1fffff;               // 21 bits safe
    v = (v | (v << 32)) & 0x1f00000000ffffULL;
    v = (v | (v << 16)) & 0x1f0000ff0000ffULL;
    v = (v | (v << 8))  & 0x100f00f00f00f00fULL;
    v = (v | (v << 4))  & 0x10c30c30c30c30c3ULL;
    v = (v | (v << 2))  & 0x1249249249249249ULL;
    return v;
}
// ULL后缀为Unsigned Long Long明确指定为64bits
int main()
{
    Part1By2(0xFFFFFFFF);
}
```
RESULT:
```text
Initial V:
0000000000000000000000000000000011111111111111111111111111111111
v in 21 bit safe
<<32
0000000000011111000000000000000000000000000000001111111111111111
<<16
0000000000011111000000000000000011111111000000000000000011111111
<<8
0001000000001111000000001111000000001111000000001111000000001111
<<4
0001000011000011000011000011000011000011000011000011000011000011
<<2
0001001001001001001001001001001001001001001001001001001001001001
```
不停进行拆分
但注意应当先进行恰当的初始化，即v | (v << 32)这一步，先把需要处理的Bit通过位移or初始化，然后再进行处理

### Key Representation
```cpp
struct MortonKey {
    uint64_t morton; // morton index for coordinates at given depth (lowest bits correspond to finest level)
    uint8_t depth;   // 0..maxDepth
    bool operator==(MortonKey const& o) const {
        return morton == o.morton && depth == o.depth;
    }
};
struct MortonKeyHash {
    size_t operator()(MortonKey const& k) const noexcept {
        return std::hash<uint64_t>()((k.morton << 8) | k.depth);
    }
};
```
### Containers
```cpp
// option 1
unordered_map<MortonKey,NodeData,MortonKeyHash>

// option 2
// 按MortonKey排序，适合批量构建后静态查询，缓存友好
vector<pair<MortonKey,NodeData>>
```

### Nearest Neighbor Search
* 按坐标操作：如果你存有 (ix,iy,iz)，计算 neighbor coords (ix±1,iy,iz) 等，再对每个 neighbor compute morton 查 map。这是最稳方式。
* 位运算优化：有专门的 morton neighbor hacks，但复杂且容易出错，通常只在性能极关键的场合使用。


