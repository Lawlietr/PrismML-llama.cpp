# AGENTS.md (fork 專用, 取代上游版本)

此 repo 是 PrismML-Eng/llama.cpp 的個人 fork，用途：按需與上游同步源碼，
並編譯 Windows x64 + CUDA 13.5 版本供自己使用。不會向上游提交 PR，
上游 AGENTS.md 的 contribution 規範在此不適用。

## 分支結構

- `prism`：上游（PrismML-Eng）`prism` 分支 + 頂端一層 fork commits。fork 自有的檔案：
  - 本檔案（取代上游 AGENTS.md）
  - `.github/workflows/build-cuda-windows.yml`（build 配置，manual dispatch 觸發）
  - 刪除所有上游 workflow
- 遠端：`origin` 指向個人 repo `git@github.com:Lawlietr/PrismML-llama.cpp.git`。
  上游 remote（`upstream` → `https://github.com/PrismML-Eng/llama.cpp.git`）目前未設定，
  需要同步時先加：`git remote add upstream https://github.com/PrismML-Eng/llama.cpp.git`。

## 硬規則

- 不要直接改源碼；build 設定改 workflow 檔（build 配置的唯一 source of truth）。
- `.github/workflows/` 下只留 `build-cuda-windows.yml`；上游新增 workflow 就刪除
  （避免 push 觸發無關 CI）。
- 本 fork 的 workflow 只接受 manual dispatch，push 不會觸發 build；實驗性 commit 可安全 push。
- 只執行被明確要求的事，不要自行延伸；要改動前先問。

## 同步上游（依明確要求）

- 先確認 `upstream` remote 存在（指向 `PrismML-Eng/llama.cpp`），並算出 fork 點
  = `git merge-base origin/prism upstream/prism`（不要手猜或用 fork commit）。
- rebase 前務必備份：`git branch backup/prism-<date> prism`。
- `git fetch upstream && GIT_EDITOR=true git rebase upstream/prism`
- 預期衝突：`build-cuda-windows.yml` content 衝突（上游 bump CUDA 版本或改 build）
  → 保留 fork 版（`git checkout --theirs`）＝留 fork 的單列 `13.5 x64` 結構、FA 旗標與
  target 清單；上游 workflow delete/modify → `git rm`。
- 同步後必須確認：worktree clean、branch 追蹤正確、workflow 仍是單列 13.5 x64、
  FA 旗標仍在，再
  `git push origin prism --force-with-lease`（rebase 改寫 history，必須）。

## Build 不變量

- Windows x64、CUDA **13.5**：matrix 單列。
- 不編 ROCm/HIP（HIP job 已移除）。
- 完整 build（非單一 target）。必需產物：`llama-cli.exe`、`llama-server.exe`、
  `llama-mtmd-cli.exe`、`llama-gguf-split.exe`、`ggml-cuda.dll`。
- `GGML_CPU=ON` 必要（server 需要 CPU 後端，關掉會報
  `no CPU backend found`）。
- `-DGGML_CUDA_FA_QUANTS=all` 必要（支援 q8_0/q5_1 等非對稱 K-V 的 FlashAttention kernels；
  舊旗標 `GGML_CUDA_FA_ALL_QUANTS` 已 deprecated）。
- 不編 ggml-rpc-server / `GGML_RPC`（本 fork 不需要 RPC）。
- 成功自動發布 Release `win-cuda-13.5-x64-{SHORT}`（tag 名含 commit hash，
  每次 build 覆蓋，永久保留）。
- 手動觸發：`gh workflow run fork-windows-cuda -R Lawlietr/PrismML-llama.cpp`。
- 配置細節以 workflow 檔為準，本檔不複製 flag 清單。

## Misc

- run 失敗且無明顯原因 → 先看 githubstatus.com 再排查自己的設定。
