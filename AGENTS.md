# AGENTS.md —— Aria 的默认写法

> 给 AI / 新加入的人。**新代码照这 5 条写**；老代码里的旧写法见文末"遗留（不要扩散）"。
> 完整论证见 `Leno/docs/idioms.md`，可运行样例见 `leno --init` 生成的 `src/main.leno`。

| 场景 | 用这个 | 不要 |
|---|---|---|
| 数据 | `struct` + `Array[struct]` | `Array[Array[string]]`（本站有 **149 处**，全是历史包袱）|
| 状态 | `enum { todo = 0 ... }` | 魔法整数（`curNav` 的 `-12/-11/-6/...` 共 **90 处**比较）|
| 分支 | ≥3 个同值比较用 `switch` | 长 `if - else if` 链 |
| 集合变换 | `.map` / `.filter` / `.reduce` | `Array[x] out = []` + `for` + `add` |
| 错误 | `Result` struct（`ok` + `error`），已有 `AuthResult` 就此沿用 | 到处 `throw` 字符串、`catch e` 只打日志 |

已经存在、不要手写的（标准库）：

```leno
strings.pad_start(_str(v), 2, "0")              // 补零
strings.split(s, ",") / strings.lines(s)        // 切分 / 按行切
strings.fmt_size(1536)                          // "1 KB"
arr.sort(func(int a, int b) { return b - a })   // 自定义比较器（稳定归并）
maths.pow_mod(base, exp, m)                     // 模幂
```

**关键事实（实测，别再自己验证一遍）**：`Array[struct]` **支持原地更新** ——
`jobs[0].status = 1`、`for jobs to j { j.status = 2 }`、传进函数改都生效，
**不需要**"取出→改→写回"，也**不需要**为了可写而用字符串行。

## 遗留（不要扩散）

`lib/downloads.leno`、`lib/player_tick.leno` 等处的行协议是历史写法，改动时**只按需小改**，
不要照抄到新代码；新表一律 `Array[struct]`。

## 自检

```powershell
..\Leno\build\leno.exe --check aria.leno          # 全入口编译（70 个文件）
..\Leno\build\leno.exe --check lib\xxx.leno       # 单文件
..\Leno\build\leno.exe tools\test_account.leno    # 探针（需要连服务端）
```

⚠ **本仓库没有 `test/` 目录、全文 `assert` 0 次** —— 这是已知最大短板。
新增纯逻辑时**优先放可离线测的部分**并加 `assert_eq`（参考 `LenoMusic/test/` 的形状）。
