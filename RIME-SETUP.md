# RIME 雾凇拼音 环境复现手册

> **用途**：重装系统后，把本手册交给 MiMo（或照着手动执行），即可完整还原当前输入法环境。
> **生成时间**：2026-12-29
> **目标机器**：Fedora Linux 45 Workstation（x86_64）+ GNOME Wayland
> **给 Agent 的说明**：本文是可执行 runbook。按 §2 → §3 → §4 → §5 顺序做，§6 是校验工具链，§7 是验收清单，§8 是踩过的坑。配置改动一律给**完整替换块**，不要只做「把 X 改成 Y」——上游雾凇可能已变。

---

## 0. 目标状态

| 项 | 目标值 |
|---|---|
| 输入法框架 | ibus（GNOME Wayland 自带） |
| RIME 引擎 | `ibus-rime`（librime 1.16.1） |
| 输入方案 | 雾凇拼音 `rime_ice`（全拼） |
| RIME 配置目录 | `~/.config/ibus/rime/` |
| ibus 输入源列表 | `[('ibus','rime'), ('xkb','us')]` |
| 默认 / 当前引擎 | `rime` |
| `libpinyin`（智能拼音） | **不在**输入源列表（可选卸载，见 §3.2） |
| 候选词个数 | **9** |
| 候选词拼音注释 | **不显示** |
| 自定义短语动态调频 | **开启**（`custom_phrase/db_class: tabledb`） |
| 用户词典 / 自动词频 | **开启**（`rime_ice.userdb`） |
| 已停用的 Lua 滤镜 | `corrector`、`pin_cand_filter`、`long_word_filter` |

---

## 1. 环境基线（本次复现所用版本）

```
Fedora Linux 45 (Workstation Edition)   x86_64   GNOME Wayland
ibus            1.5.35-2.fc45
ibus-rime       1.6.0-3.fc45
librime         1.16.1-4.fc45
雾凇拼音 rime-ice   上游 Release 2026.06.03（Changelog 最新条目 2026-05-30）
```

---

## 2. 安装

### 2.1 系统包

```bash
sudo dnf install -y ibus ibus-rime librime
# 顺带装上后面校验要用的工具链（§6）
sudo dnf install -y yamllint luarocks lua git
```

### 2.2 安装雾凇拼音（rime-ice）

RIME 用户目录（ibus-rime 专用）：`~/.config/ibus/rime/`

**推荐方式：plum 一键安装**（会自动写入该目录）

```bash
cd ~
git clone https://github.com/rime/plum.git plum
cd ~/plum
bash rime-install iDvel/rime-ice --deploy
```

> 备选：下载 [full.zip](https://github.com/iDvel/rime-ice/releases/latest/download/full.zip)，
> **清空** `~/.config/ibus/rime/` 后把压缩包内容复制进去。

**全拼用户到此为止**（双拼才需要下面这步，当前环境是全拼 `rime_ice`，跳过）：

```bash
# bash rime-install iDvel/rime-ice:others/recipes/config:schema=double_pinyin_flypy
```

**不装**万象语法模型（本次环境未启用）：

```bash
# bash rime-install iDvel/rime-ice:others/recipes/grammar:schema=rime_ice
```

### 2.3 确认安装落位

```bash
ls ~/.config/ibus/rime/          # 应看到 default.yaml rime_ice.schema.yaml custom_phrase.txt lua/ cn_dicts/ 等
cat ~/.config/ibus/rime/installation.yaml   # rime_version 应为 1.16.1
```

---

## 3. ibus 输入源配置

### 3.1 输入源列表：Rime 为默认，去掉 libpinyin

GNOME 的输入源配置在 `org.gnome.desktop.input-sources`（**不是** ibus 自己的 `preload-engines`，那两个键在本机是空的）。

```bash
gsettings set org.gnome.desktop.input-sources sources      "[('ibus', 'rime'), ('xkb', 'us')]"
gsettings set org.gnome.desktop.input-sources mru-sources  "[('ibus', 'rime'), ('xkb', 'us')]"
gsettings set org.gnome.desktop.input-sources current 0
ibus engine rime
```

> **为什么保留 `('xkb','us')`**：Rime 万一挂了还能切出来输密码。
> **为什么要去掉 `libpinyin`**：本机曾同时跑 `ibus-engine-rime` 和 `ibus-engine-libpinyin`，Super+Space 一按就切到智能拼音，导致打的词全进了 libpinyin 的词库、RIME 用户词典一条没学。

### 3.2 （可选）彻底卸载 libpinyin

上面只把它移出切换列表，进程还在跑。要彻底去掉：

```bash
sudo dnf remove -y ibus-libpinyin
```

### 3.3 验证

```bash
gsettings get org.gnome.desktop.input-sources sources   # [('ibus', 'rime'), ('xkb', 'us')]
ibus engine                                             # rime
```

---

## 4. 相对雾凇原版的配置改动（核心）

共两个文件：`~/.config/ibus/rime/default.yaml` 和 `~/.config/ibus/rime/rime_ice.schema.yaml`。
以下给出**改动后应有的完整片段**，安装完原版雾凇后按块核对/替换。

### 4.1 `default.yaml` — 候选词个数 9

```yaml
menu:
  page_size: 9  # 候选词个数（9 是数字键 1-9 可直接选的上限）
  # alternative_select_labels: [ ①, ②, ③, ④, ⑤, ⑥, ⑦, ⑧, ⑨, ⑩ ]  # 修改候选项标签
  # alternative_select_keys: ASDFGHJKL  # 如编码字符占用数字键，则需另设选字键（注意在雾凇中，大写字母也作为编码了）
```

原版是 `page_size: 5`。

### 4.2 `rime_ice.schema.yaml` — `engine/filters`：停用三个重排候选项的 Lua

```yaml
  filters:
    # 已关闭：错音错字提示（依赖 spelling_hints，关闭后 comment 不再显示拼音）
    # - lua_filter@*corrector                         # 错音错字提示
    - reverse_lookup_filter@radical_reverse_lookup  # 部件拆字滤镜
    - lua_filter@*autocap_filter                    # 英文自动大写
    - lua_filter@*v_filter                          # v 模式 symbols 优先
    # 已关闭：置顶候选项（会盖过词频排序；顺序要求：置顶候选项 > Emoji > 简繁切换）
    # - lua_filter@*pin_cand_filter                   # 置顶候选项
    # 已关闭：长词优先（会重排候选项；顺序要求：长词优先 > Emoji）
    # - lua_filter@*long_word_filter                  # 长词优先
    - lua_filter@*reduce_english_filter             # 降低部分英语单词在候选项的位置
    - simplifier@emoji                              # Emoji
    - simplifier@traditionalize                     # 简繁切换
    - lua_filter@*search@radical_pinyin             # 部件拆字辅码
    - uniquifier                                    # 去重
```

改动理由：

- `corrector`：它的错音错字提示靠 `spelling_hints` 生成的拼音注释判断。要去掉拼音显示就必须同时关它（`lua/corrector.lua` 文件头有明文说明）。代价是失去「给予→jǐ yǔ」这类读音纠正提示。
- `pin_cand_filter`：会把 `d→的`、`m→吗/嘛`、`hm→后面` 硬置顶，盖过词频排序。
- `long_word_filter`：会把长词插到第 4 位，重排候选项。

> **只注释、不删文件**：`~/.config/ibus/rime/AGENTS.md` 规定「禁止删除任何文件」。要恢复就把注释去掉，顺序约束已写在注释里。

### 4.3 `rime_ice.schema.yaml` — `translator`：不显示候选词拼音注释

```yaml
# 主翻译器，拼音
translator:
  dictionary: rime_ice         # 挂载词库 rime_ice.dict.yaml
  enable_word_completion: true # 大于 4 音节的词条自动补全，librime > 1.11.2
  # max_sentences: 1           # 造句数量，偏好长句输入可设置大于 1，librime ≥ 1.17.0
  # 已关闭：不显示候选词拼音注释（关闭时需同步关闭 corrector.lua，见 corrector.lua 文件头）
  # spelling_hints: 8            # corrector.lua ：为了让错音错字提示的 Lua 同时适配全拼双拼，将拼音显示在 comment 中
  # always_show_comments: true   # corrector.lua ：Rime 默认在 preedit 等于 comment 时取消显示 comment，这里强制一直显示，供 corrector.lua 做判断用。
  # keep_comments: true        # corrector.lua ：显示拼音注释
  initial_quality: 1.2         # 拼音的权重应该比英文大
  # comment_format:              # 标记拼音注释，供 corrector.lua 做判断用
  #   - xform/^/［/
  #   - xform/$/］/
  preedit_format:              # preedit_format 影响到输入框的显示和“Shift+回车”上屏的字符
    - xform/([jqxy])v/$1u/     # 显示为 ju qu xu yu
    # - xform/([nl])v/$1ü/     # 显示为 nü lü
    # - xform/([nl])ue/$1üe/   # 显示为 nüe lüe
    - xform/([nl])v/$1v/       # 显示为 nv lv
    - xform/([nl])ue/$1ve/     # 显示为 nve lve
    - xform/(?<=[A-Z])\s(?=[A-Z])//  # 消除大写字母之间的空格
```

原版是 `spelling_hints: 8`、`always_show_comments: true`、`comment_format` 用［］包裹拼音注释，三项都要关掉。

### 4.4 `rime_ice.schema.yaml` — `custom_phrase`：自定义短语可动态调频

```yaml
# 自定义短语：custom_phrase.txt
custom_phrase:
  dictionary: ""
  user_dict: custom_phrase  # 可以修改这里，改成自己的 txt 文件
  db_class: tabledb         # 可动态调频（原为 stabledb 只读、无法动态调频）
  enable_completion: false  # 补全提示
  enable_sentence: false    # 禁止造句
  initial_quality: 99       # custom_phrase 的权重应该比 pinyin 和 melt_eng 大
```

原版是 `db_class: stabledb`（只读，无法动态调频）。

> **注意**：改成 `tabledb` 后 RIME 会回写 `custom_phrase.txt` 调整权重。**改之前先备份**该文件，改完核对 md5。本次实测未被改写，但不能保证所有情况。

### 4.5 确认用户词典（自动词频）是开着的

主翻译器 `translator` **没有**显式写 `enable_user_dict`，走 librime 默认值 `true`，不需要改。

判据（可用于自检）：`~/.config/ibus/rime/rime_ice.userdb/` 目录存在 = 用户词典已启用。
反例：`melt_eng` 和 `radical_lookup` 明确写了 `enable_user_dict: false`，它们就**没有** `.userdb` 目录。

```bash
ls -d ~/.config/ibus/rime/*.userdb     # 应只有 rime_ice.userdb
```

---

## 5. 部署与生效

改完配置必须重新部署，然后重启引擎进程才会加载。

### 5.1 重新部署

```bash
rime_deployer --build ~/.config/ibus/rime /usr/share/rime-data ~/.config/ibus/rime/build
echo "exit=$?"   # 应为 0
cat ~/.config/ibus/rime/user.yaml   # last_build_time 应被更新为当前时间戳
```

`rime_deployer` 不带参数会打印用法；上面三个目录是它自己在用法里写明的 ibus-rime 路径。

### 5.2 重启 RIME 引擎进程

正在跑的 `ibus-engine-rime` 会一直持有旧配置，切换输入源**不会**让它重载。

```bash
pkill -f ibus-engine-rime
sleep 2
ibus engine rime          # 手动激活，ibus-daemon 会重新拉起引擎
sleep 2
pgrep -af ibus-engine-rime   # 应出现一个新 PID
ibus engine                  # 应为 rime
```

> 备选（不动进程）：在任意输入框按 <kbd>F4</kbd> 呼出方案选单 → 「重新部署」。

---

## 6. 校验工具链（`make lint`）

`~/.config/ibus/rime/AGENTS.md` 规定：改 `*.schema.yaml` 或 `*.lua` 后必须跑 `make -C others/script/ lint`。

### 6.1 装工具

```bash
sudo dnf install -y yamllint luarocks lua     # 提供 yamllint / luarocks / lua / luac
luarocks install --local luacheck             # 装进 ~/.luarocks，不需要 sudo
```

### 6.2 【必做】luacheck × Lua 5.5 兼容补丁

**luacheck 1.2.0 在 Lua 5.5 上跑不起来**：它在泛型 for 循环里重赋值循环变量，而 Lua 5.5 把这类变量改成了 `<const>`，于是 `require` 阶段就崩，根本读不到被检查的文件。

报错长这样：

```
/usr/lib64/lua/... /luacheck/standards.lua:134: attempt to assign to const variable 'field_name'
```

修法——编辑 `~/.luarocks/share/lua/5.5/luacheck/standards.lua`，找到约 131 行：

```lua
-- 改前
   for field_name, field_def in pairs(fields) do
      if type(field_name) == "string" or not ignore_array_part then
```

```lua
-- 改后（把循环变量拷贝成局部变量）
   for k, v in pairs(fields) do
      local field_name, field_def = k, v
      if type(field_name) == "string" or not ignore_array_part then
```

只动 `~/.luarocks` 下这一份，不碰 RIME 配置。`luarocks upgrade` 会覆盖此补丁，升级后要重打。

### 6.3 跑 lint

```bash
export PATH="$HOME/.luarocks/bin:$PATH"
eval "$(luarocks path)"                      # 否则 luacheck 的依赖 luafilesystem 找不到
cd ~/.config/ibus/rime
make -C others/script/ lint
echo "exit=$?"     # 应为 0
```

预期输出：

```
[lint] ✅ yaml-lint completed
[lint] ✅ lua-syntax completed
[lint] ⚠️ lua-lint completed with warnings     ← 8 warnings / 0 errors，脚本判定为通过
```

那 8 个 warning 全在上游 lua 文件（如 `lua/cold_word_drop/metatable.lua` 未使用循环变量），与我们的改动无关。

> **注意**：`pin_cand_filter:` 配置块用**字面 Tab** 分隔（`编码<Tab>字词`），PyYAML 直接 `safe_load` 会报
> `found character '\t' that cannot start any token`。这是雾凇原生格式，不是错误。
> 官方 lint 脚本的 `sanitize_schema_yaml` 会先把列表项替换成占位符再校验——自己写校验脚本时要照做。

---

## 7. 验收清单

逐条跑：

```bash
# 1) 输入源
gsettings get org.gnome.desktop.input-sources sources   # [('ibus', 'rime'), ('xkb', 'us')]
ibus engine                                             # rime

# 2) 编译产物包含改动
python3 - <<'PY'
import os, re, yaml
RIME_DIR = os.path.expanduser('~/.config/ibus/rime')
def sanitize(t):
    out, inp, pi = [], False, -1
    for line in t.splitlines(keepends=True):
        if not inp:
            if re.match(r'^ *pin_cand_filter:\s*$', line):
                inp = True; pi = len(line) - len(line.lstrip(' '))
            out.append(line); continue
        if re.match(r'^\s*$', line) or re.match(r'^\s*#', line):
            out.append(line); continue
        cur = len(line) - len(line.lstrip(' '))
        if cur <= pi: inp = False; out.append(line); continue
        if re.match(r'^\s*-\s', line): out.append(' '*cur + '- X\n'); continue
        out.append(line)
    return ''.join(out)
d = yaml.safe_load(sanitize(open(os.path.join(RIME_DIR, 'build/rime_ice.schema.yaml'), encoding='utf-8').read()))
m = yaml.safe_load(open(os.path.join(RIME_DIR, 'build/default.yaml'), encoding='utf-8').read())
print('filters :', d['engine']['filters'])
print('hints   :', d['translator'].get('spelling_hints', '已关闭'))
print('db_class:', d['custom_phrase']['db_class'])
print('page    :', m['menu']['page_size'])
assert not any('corrector' in f or 'pin_cand' in f or 'long_word' in f for f in d['engine']['filters'])
assert d['translator'].get('spelling_hints') is None
assert d['custom_phrase']['db_class'] == 'tabledb'
assert m['menu']['page_size'] == 9
print('ALL OK')
PY

# 3) 用户词典在学词
ls ~/.config/ibus/rime/rime_ice.userdb/          # 应有多个 .ldb 文件
# 4) custom_phrase.txt 没被改坏（改前先备份）
```

**界面层我（Agent）看不到**，必须人工确认：

- [ ] 打字时候选框显示 **9 个**候选
- [ ] 候选词后面**没有拼音注释**（不再有「［pin yin］」样式）
- [ ] 打过的词再打，会**排到前面**（词频生效）
- [ ] Super+Space 只在 **Rime ↔ 英语(美国)** 之间切换
- [ ] `custom_phrase.txt` 里的短语仍正常置顶

---

## 8. 已知坑 / 备忘

1. **输入源配置在 GNOME，不在 ibus**
   `org.freedesktop.ibus.general preload-engines` 和 `engines-order` 在本机是空的（`@as []`），改它们没用。真正生效的是 `org.gnome.desktop.input-sources`。

2. **`gsettings set ... current 0` 不会让当前会话立刻切过去**
   gnome-shell 把 `current` 当输出镜像、不响应外部改写。要立刻生效用 `ibus engine rime`。

3. **切输入源不会让 RIME 重载配置**
   必须重启 `ibus-engine-rime` 进程，或按 F4 → 重新部署。

4. **`libpinyin` 和 `rime` 可以同时在跑**
   这是「打过的词不出现」的真正原因——词都进了 libpinyin 的 `~/.cache/ibus/libpinyin/user_phrase_index.bin`，RIME 的 `rime_ice.userdb` 空空如也。
   排查时对比这两个目录的时间戳和内容即可定位。

5. **词频调整 ≠ 自动造词**
   词库里根本没有的词（人名、新造词），光靠调频不会凭空出现，要靠造句记录进 userdb。`custom_phrase.txt` 里的词原本用 `stabledb`（只读、永不调频），改 `tabledb` 后才能调。

6. **`pin_cand_filter` 的配置块含字面 Tab**
   见 §6.3 末尾。

7. **`AGENTS.md` 的硬规则**（`~/.config/ibus/rime/AGENTS.md`）
   - 禁止删除任何文件
   - 禁止修改 `README.md`、`radical_pinyin.*.yaml`、`lua/search.lua`
   - 改 `*.schema.yaml` / `*.lua` 后跑 `make -C others/script/ lint`
   - 改词库后跑 `make -C others/script/ build`（需 Go，≥90 s）
   - 中文词进 `cn_dicts/`，英文词进 `en_dicts/`，中英混合词只改 `others/cn_en.txt`

8. **备份位置**（本次改动留下的，仅供参考）
   `~/Projects/os/` 下：`rime_ice.schema.yaml`、`default.yaml`（改动后副本）、`custom_phrase.txt.bak`、`standards.lua.bak`。

---

## 附：一句话总结

装 `ibus-rime` + 雾凇拼音 → 输入源设成 `[Rime, 英语(美国)]` 并移除 libpinyin →
`default.yaml` 的 `page_size: 9` → 关掉 `spelling_hints`/`always_show_comments`/`comment_format` →
`custom_phrase/db_class` 改 `tabledb` → 注释停用 `corrector`/`pin_cand_filter`/`long_word_filter` →
`rime_deployer --build` + 重启引擎 → 打字验收。
