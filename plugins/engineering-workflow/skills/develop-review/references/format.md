# 代码格式与注释

## C++ 和原生 Qt

- 以最近的 `.clang-format` 为准。默认以 Google 样式为基础。缩进和续行均为 4 个空格，禁用 Tab，列宽 100。换行参数按格式化工具对齐。
- 左花括号同行。控制关键字后空一格，函数调用名后直接接括号。括号内侧无空格。指针与引用靠类型写，如 `Widget* parent`、`const Sample& sample`。
- 控制分支加花括号。格式文件允许短块单行，复杂条件和多个动作分行。头文件用 `#pragma once`。只格式化本次涉及的文件或范围，生成文件、第三方代码按原规则维护。
- Qt 的元对象声明、信号、槽及私有成员分区排列。重写基类方法标明 `override`，保留框架规定的拼写。状态转换表使用仓库指定的对齐脚本。

## 注释放在读者需要的位置

- 用 `// ` 单行注释。多行说明每行写 `// `，放在对应声明或代码块上方。短行尾注释与代码间留两个空格。新注释沿用所在模块的语言。
- 公共接口在声明处说明不明显的输入单位、返回含义、失败条件、所有权或线程限制。实现处解释约束、顺序或看似反常的选择。含义已经清楚的语句省略注释。
- 更新逻辑时一并修订过期注释。命令行脚本在入口说明参数组合与副作用。已有文档注释体系的模块沿用本地格式。

```cpp
#include <optional>

struct Sample {
    double joint_angle;
    bool is_fresh;
};

// Keep a valid zero distinct from a missing reading.
std::optional<double> read_angle(const Sample& sample) {
    if (!sample.is_fresh) { return std::nullopt; }
    return sample.joint_angle;
}
```

## Python

- 遵循 PEP 8，4 空格缩进。已有自动格式化配置优先。标准库、第三方、本地模块分组导入。新模块中跨模块接口与复杂返回值标注类型。
- 简短实现理由用 `# `。公开接口需要说明语义时使用三引号文档字符串，先写一句用途，再按需补充单位、特殊返回值或异常。用项目约定的测试工具验证。

```python
def read_angle(joint_angle: float, is_fresh: bool) -> float | None:
    """Return the angle in radians, or None for a stale sample."""
    if not is_fresh:
        return None
    return joint_angle
```
