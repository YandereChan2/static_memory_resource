# Yc::mmr::new_delete_resource、Yc::mmr::null_memory_resource 与 Yc::mmr::unreachable_memory_resource

在文件 `"mmr.h"` 定义

```C++
struct new_delete_resource;
struct null_memory_resource;
struct unreachable_memory_resource;
```

这三个资源都是无状态的空类，可以直接默认构造，所有同类型实例相等，并且 `memory_resource_traits<T>::is_always_equal::value` 为 `true`。它们可以作为 [`allocator`](allocator.md) 的资源，也可以作为 [`monotonic_buffer_resource`](monotonic_buffer_resource.md) 的上游资源。

## new_delete_resource

```C++
struct new_delete_resource
{
    using void_pointer = void*;

    static constexpr std::size_t default_alignment =
        __STDCPP_DEFAULT_NEW_ALIGNMENT__;

    [[nodiscard]] void* allocate(
        std::size_t bytes,
        std::size_t alignment = default_alignment);

    void deallocate(
        void* p,
        std::size_t bytes,
        std::size_t alignment = default_alignment) noexcept;

    bool operator==(const new_delete_resource&) const noexcept = default;
};
```

`Yc::mmr::new_delete_resource` 把资源接口转发到全局 `operator new` / `operator delete`。

### 分配行为

- 当 `alignment <= default_alignment` 时，调用 `::operator new(bytes)`。
- 当 `alignment > default_alignment` 时，调用 `::operator new(bytes, std::align_val_t{alignment})`。
- `default_alignment` 等于 `__STDCPP_DEFAULT_NEW_ALIGNMENT__`。
- 分配失败时由全局 `operator new` 抛出 `std::bad_alloc`。

### 释放行为

- 当 `alignment <= default_alignment` 时，调用 `::operator delete(p)`。
- 当 `alignment > default_alignment` 时，调用 `::operator delete(p, std::align_val_t{alignment})`。
- `bytes` 参数不参与释放；调用者必须传入与分配时相同的对齐。
- 释放函数为 `noexcept`。

### 示例

```C++
#include <type_traits>
#include "mmr.h"

using allocator_type =
    Yc::mmr::allocator<int, Yc::mmr::new_delete_resource>;

static_assert(std::is_empty_v<allocator_type>);

allocator_type alloc;
int* p = alloc.allocate(8);
alloc.deallocate(p, 8);
```

## null_memory_resource

```C++
struct null_memory_resource
{
    using void_pointer = void*;

    [[noreturn]] void* allocate(
        std::size_t bytes,
        std::size_t alignment = alignof(std::max_align_t));

    void deallocate(
        void* p,
        std::size_t bytes,
        std::size_t alignment = alignof(std::max_align_t)) noexcept;

    bool operator==(const null_memory_resource&) const noexcept = default;
};
```

`Yc::mmr::null_memory_resource` 是一个“永远无法分配”的资源：

- `allocate` 不论参数为何，都抛出 `std::bad_alloc`，并标记为 `[[noreturn]]`；
- `deallocate` 什么也不做，并且是 `noexcept`。

它适合用于：

- 测试上游资源耗尽或分配失败路径；
- 在只需要初始缓冲区、不允许回退到上游的场景中作为上游资源；
- 占位一个“没有上游”的配置。

### 示例

```C++
#include <cassert>
#include <new>
#include "mmr.h"

Yc::mmr::null_memory_resource resource;

bool threw = false;
try
{
    (void)resource.allocate(1);
}
catch (const std::bad_alloc&)
{
    threw = true;
}
assert(threw);

resource.deallocate(nullptr, 0);
```

## unreachable_memory_resource

```C++
struct unreachable_memory_resource
{
    using void_pointer = void*;

    [[noreturn]] void* allocate(
        std::size_t bytes,
        std::size_t alignment = alignof(std::max_align_t));

    void deallocate(
        void* p,
        std::size_t bytes,
        std::size_t alignment = alignof(std::max_align_t)) noexcept;

    bool operator==(const unreachable_memory_resource&) const noexcept = default;
};
```

`Yc::mmr::unreachable_memory_resource` 表达“分配路径永远不会被走到”的约束：

- `allocate` 被标记为 `[[noreturn]]`，内部调用 `std::unreachable()`；
- 如果运行时真的调用 `allocate`，行为是未定义，不会抛出 `std::bad_alloc`；
- `deallocate` 什么也不做，并且是 `noexcept`；
- 它是空类，所有实例相等。

它适合用于：

- 在可以严格证明初始缓冲区足够、绝不会触发上游回退的 `monotonic_buffer_resource` 中作为上游；
- 需要让编译器知道“这里不可能分配失败或进入回退路径”的场景；
- 作为配置中的明确标记，表示分配路径应不可达。

不要把 `unreachable_memory_resource` 当作 `null_memory_resource` 的替代品：`null_memory_resource` 提供可捕获的 `std::bad_alloc`；`unreachable_memory_resource` 一旦被调用就是未定义行为，调试时也不会留下异常路径。

### 示例

```C++
#include <cassert>
#include <cstddef>
#include "mmr.h"

alignas(64) inline std::byte buffer[256]{};
inline constexpr void* buffer_address = buffer;

using resource_type = Yc::mmr::monotonic_buffer_resource<
    buffer_address,
    sizeof(buffer),
    Yc::mmr::unreachable_memory_resource>;

resource_type resource;
void* p = resource.allocate(64); // 必须能由初始缓冲区满足
assert(p != nullptr);
resource.deallocate(p, 64);
```

## 共同性质

| 性质 | `new_delete_resource` | `null_memory_resource` | `unreachable_memory_resource` |
|:-|:-|:-|:-|
| 是否有状态 | 否 | 否 | 否 |
| 是否为空类 | 是 | 是 | 是 |
| 是否可直接默认构造 | 是 | 是 | 是 |
| `void_pointer` | `void*` | `void*` | `void*` |
| 相等比较 | 所有实例相等 | 所有实例相等 | 所有实例相等 |
| `is_always_equal::value` | `true` | `true` | `true` |
| `allocate` 行为 | 转发到全局 `operator new` | 总是抛出 `std::bad_alloc`，标记为 `[[noreturn]]` | 不返回；调用即未定义行为，标记为 `[[noreturn]]` |
| `deallocate` 行为 | 转发到匹配的全局 `operator delete` | 不做任何事 | 不做任何事 |

## 注解

- 这几个资源自身不保存任何状态，因此使用它们的 `allocator` 是空类。
- `new_delete_resource` 的 `deallocate` 只使用调用者传入的对齐参数；大小参数被忽略。
- `null_memory_resource` 的 `deallocate` 可以接受任意指针和大小，但不会解引用这些参数。
- `null_memory_resource` 的 `allocate` 一定会抛出异常，因此同样标记为 `[[noreturn]]`；
- `unreachable_memory_resource` 的 `allocate` 不可被调用；它用于表达编译器可以假定的不可达路径。
- 这三者都可以作为 `monotonic_buffer_resource` 的上游；使用 `null_memory_resource` 时，初始缓冲区耗尽后分配抛出 `std::bad_alloc`；使用 `unreachable_memory_resource` 时，初始缓冲区耗尽后的分配是未定义行为。
