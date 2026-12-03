# UPSTREAM.md — 与本上游仓库的同步说明

本文件登记「这个 fork 与上游是什么关系、上游更新时怎么跟、踩过的坑」。
每次同步完回来更新一版，别把结论只留在聊天记录里。

## 1. 关系

| 项 | 值 |
| --- | --- |
| 上游 | `6shenhonghong9/dsh-startup-screen`（作者 沈宏宏，MIT） |
| 本 fork | `zxz-root/dsh-startup-screen`（提交者 zxz-1 <1301894674@qq.com>） |
| fork 基点 | `872ae01`（上游 1.3.1） |
| 版权 | 归原作者；本仓库只做增量，不重写 LICENSE 的版权行 |

## 2. 本 fork 独有的提交

| 提交 | 内容 |
| --- | --- |
| `5f5e242` | feat: 启动画面支持自定义底图（`config.bgImage` + `/bg` 路由） |
| `8656a89` | docs: 补充 fork 归属与贡献者署名，新增 .gitignore |
| `dc41423` | fix: 兜底版本常量同步到 1.3.1（同一修复以 `fix-fallback-version` 分支向上游提过 PR） |

## 3. remote

```
origin    https://github.com/zxz-root/dsh-startup-screen.git        # 自己的 fork，直接 push
upstream  https://github.com/6shenhonghong9/dsh-startup-screen.git  # 只 fetch，不 push
```

新环境补一次即可：

```bash
git remote add upstream https://github.com/6shenhonghong9/dsh-startup-screen.git
```

## 4. 跟上游更新

```bash
git fetch upstream
git log --oneline HEAD..upstream/main      # 先看上游新增了什么，再决定要不要跟
git rebase upstream/main                   # 用 rebase 不用 merge
git push origin main
```

**为什么不用 merge**：merge 会把上游历史混进 fork，之后再向上游提 PR 时 diff 里会夹带无关的合并提交，review 很难看。

## 5. 冲突处理

高频冲突文件（上游每次发版基本都会动）：

- `package.json` —— 版本号 + 依赖
- `lib/splash.js` —— 首屏渲染
- `test/smoke-splash.mjs` —— 断言

**package.json 的做法**：取上游整段（`<<<<<<<` 到 `=======` 之间的 HEAD 段）解析成对象，补回 `contributors` 字段，再按 2 空格缩进写回。目标 diff 只有 `contributors` 那 7 行：

```
"author": "沈宏宏",
+ "contributors": [
+   { "name": "zxz-1", "email": "1301894674@qq.com" }
+ ]
```

`lib/splash.js` 一般能自动合并，但**合并成功不等于行为正确**，必须跑完第 6 节的测试。

## 6. 改完必跑的验收

```bash
node test/smoke-host.mjs          # 期望 通过 74 / 失败 0
node test/smoke-splash.mjs        # 期望 通过 159 / 失败 0
node test/smoke-client.mjs        # 期望 通过 65 / 失败 0
node test/smoke-desktop-boot.mjs  # 期望 通过 47 / 失败 0
```

数字会随上游功能增长，判据是「失败 0」；某条永久红要当场查清是上游自带还是自己引入——做法是在纯净的上游提交上用 `git worktree add --detach` 复跑同一测试，两边结果一致即上游自带。

## 7. 上游合并了你的 PR 之后

本地那笔同内容、不同 hash 的提交在 rebase 时会变成空提交，按提示跳过：

```bash
git rebase upstream/main
# CONFLICT / 提示 "No changes - did you forget to use git add?"
git rebase --skip
```

## 8. 踩过的坑

1. **必须开着 Steam++**：hosts 里 github.com 被它的加速器改成 `127.0.0.1`，由 `Steam++.Accelerator` 在本地 443 反代。关掉它浏览器和 git 都连不上 GitHub，报错看起来像网络故障。
2. **PowerShell 会把 git 的 stderr 当异常**：git 输出里的 `libpng warning: iCCP: known incorrect sRGB profile` 会触发 `NativeCommandError`，导致 stdout 丢失、`$LASTEXITCODE` 读错。可靠写法：命令 `*> D:\path\x.txt`，再用 `Get-Content -Tail` 读。
3. **别用 `git checkout -- <file>` 丢弃改动**：会被安全网拦（rule `git.checkout-double-dash`）。解冲突用「写脚本改文件 → `git add` → `rebase --continue`」。
4. **`git worktree remove --force` 也被拦**：先 `git -C <wt> status` 确认干净，再不带 `--force` 移除。
5. **认证**：凭据由 Git Credential Manager 管，首次 push 会弹 OAuth 设备码窗口（github.com/login/device）。授权一次后长期有效，再弹窗说明凭据失效，重新走一次即可。
