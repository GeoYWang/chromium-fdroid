[🇬🇧English](./README.md)  |  [🇹🇼中文](./README.zh.md)

---

# Chromium for F-Droid

<p>
  <a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">
    <img src="https://fdroid.gitlab.io/artwork/badge/get-it-on-zh-tw.png" alt="Get it on F-Droid" height="70" align="middle" />
  </a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://f-droid.org/packages/org.chromium.chrome.fdroid/">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/refs/heads/main/assets/graphics/badge_obtainium_i18n/badge_obtainium_zh-Hans.png" alt="Get it on Obtainium" height="47" align="middle" />
  </a>
</p>

原版 Chromium for Android（arm64），由 F-Droid 從原始碼編譯，只做了 [F-Droid 收錄政策](https://f-droid.org/docs/Inclusion_Policy/)要求的修改。這個 repo 放的是建置腳本、每個新版本打 tag 前先完整試編的 GitHub Actions，以及做各項決定時的報告（[fdroiddata#3911](https://gitlab.com/fdroid/fdroiddata/-/work_items/3911)、[fdroiddata!58624](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/58624)）。

這是**非官方**版本，不是 Google 或 Chromium 專案製作、認可或支援的。有問題請回報到本 repo 的 [issues](https://github.com/AcideFluorhydrique/chromium-fdroid/issues)，不要回報到 Chromium 的 bug tracker。

F-Droid 上的 APK 由 F-Droid 編譯和簽名。這裡的 [Releases](https://github.com/AcideFluorhydrique/chromium-fdroid/releases) 放的是同樣由 F-Droid 簽名的 APK 副本。

## 改了什麼

只改從自由軟體編譯 Chromium 所必需的部分：

- **用 microG 取代 Google Play 服務**：來自 Maven Central，版本鎖定在 [`fdroid/microg.lock`](fdroid/microg.lock)。就算手機裝了 Play 服務，app 也不會使用。
- **移除 Google Play Core、ML Kit 和 Impress**：程式碼還會用到的 Google 類別，換成只有簽名的空殼（stub），以原始碼形式放在 [`fdroid/stubs`](fdroid/stubs) 和 [`fdroid/stubs-gen`](fdroid/stubs-gen)。
- **androidx 和其他 Java 函式庫**：用 Google Maven / Maven Central 上的正式版，取代 Google CIPD 的快照版。
- **工具鏈從原始碼編譯**：用 Debian 的編譯器編 clang、Rust、GN、Ninja、Node，以及建置用到的小工具。
- **幾個小補丁**（[`gms_variant.py`](.github/scripts/gms_variant.py)）：

  | 補丁 | 原因 |
  |---|---|
  | `cast`、`castoff`、`shape`、`status`、`fido` | 程式碼用到 microG 沒有的 Play 服務 API |
  | `nogms` | 就算裝了 Play 服務也不使用 |
  | `nofre` | 沒有首次執行畫面：沒有服務條款頁，使用統計和當機報告保持關閉 |
  | `credman` | passkey 走 Android 14 以上的 Credential Manager，不經過 Play 服務的版本檢查 |
  | `langs` | app 內的語言設定可以用（APK 本來就包含所有語言） |

- **建置設定跟 Google 的正式版一樣**：`dcheck_always_on = false`、`enable_java_asserts = false`，`chrome://version` 顯示真正的 revision。

其他都是上游原本的 Chromium。

## 使用前須知

- **這不是注重隱私的分支。** 跟上游 Chromium 一樣，預設會連到 Google 的服務：元件更新、翻譯語言清單、autofill 伺服器、新分頁的建議網站，預設搜尋引擎也是 Google。F-Droid 把這些列在 [NonFreeNet](https://f-droid.org/docs/Anti-Features/#NonFreeNet) 反功能裡。
- **需要 Google Play 服務的功能不能用**，例如內建的密碼管理員和部分自動填入選項。第三方密碼管理 app 可以透過 Android 的自動填入服務使用。
- **Passkey：** Chromium 已經會把請求交給 Android 的 Credential Manager，但密碼管理 app 只接受信任清單上的瀏覽器，這個版本目前還不在清單上。
- **只有 arm64**，大小約 350 MB。
- 有些設定的行為跟所有 Chromium 一樣，例如還沒做完的「Match Android font size」開關。網頁文字大小要在 設定 → 無障礙 調整。

## 新版本怎麼發佈

[`release.yml`](.github/workflows/release.yml) 每天執行：

1. 檢查 Chrome 在 Android 上的穩定版。新的大版本要等多數使用者都更新了才跟進；目前大版本的每個修補版都會跟。
2. 有新版本時，產生 `reports/<版本>/`（prebuild 要刪除的檔案，以及需要的 CIPD 版本），跑 F-Droid 的 scanner，再用 GitHub Actions 在 `debian:trixie` 裡完整編一次 recipe，大約 21 小時，拆成數個 6 小時的 job。
3. 只有編譯成功才會打 `v<版本>` tag，[`fdroid/release.txt`](fdroid/release.txt) 裡寫著 versionName 和 versionCode。F-Droid 的 checkupdates 看到 tag 後，由 F-Droid 的 buildserver 編譯。
4. 任何一步失敗都會自動開 issue。

通常 Google 發佈後幾天就會出現在 F-Droid 上。

## Repo 結構

| 路徑 | 內容 |
|---|---|
| [`fdroid/build.sh`](fdroid/build.sh) | 整個建置流程，由 F-Droid recipe 的 `prebuild:` 和 `build:` 呼叫 |
| [`fdroid/metadata/`](fdroid/metadata) | fdroiddata 裡 recipe 的副本 |
| [`fdroid/skip-deps.txt`](fdroid/skip-deps.txt)、[`replaced-deps.txt`](fdroid/replaced-deps.txt)、[`replaced-files.txt`](fdroid/replaced-files.txt) | APK 不需要的 DEPS，以及由建置自己提供的部分 |
| [`fdroid/scanignore.txt`](fdroid/scanignore.txt) | scanner 會標記、但建置會讀取的檔案，每個都附上理由 |
| [`reports/`](reports) | 各版本的 scan 和 sync 報告 |
| [`.github/workflows/`](.github/workflows) | `release.yml`（每日）、`fdroid-build.yml`（在 Debian 裡跑 recipe）、`toolchain-debian.yml`、`scan.yml`、`sync-trim.yml`，以及早期的實驗 |

## 自己編譯

**Actions → Try fdroid/build.sh in Debian → Run workflow**（`fdroid-build.yml`）會用跟 F-Droid buildserver 一樣的方式編譯指定版本。`toolchain_from`（格式是 `owner/repo/run_id`）可以重用之前 run 編好的工具鏈，省下大約 3 小時；`dry_run` 只檢查 prebuild、scanner 和 `gn gen`，不產生 APK。

在本機的 Debian trixie 上，先裝好 recipe `sudo:` 裡的套件：

```bash
DEPOT_TOOLS=/path/to/depot_tools ANDROID_NDK=/path/to/ndk fdroid/build.sh prebuild <版本> arm64
```
```bash
DEPOT_TOOLS=/path/to/depot_tools ANDROID_NDK=/path/to/ndk fdroid/build.sh build <版本> arm64
```

## 可重現建置

在 GitHub Actions 上用不同 commit 編了兩次，APK 逐位元組相同。不同機器之間，目前只剩三個 `.so` 檔的 Build ID 不同（[#16](https://github.com/AcideFluorhydrique/chromium-fdroid/issues/16)）。F-Droid 自己的檢查結果：[verification.f-droid.org](https://verification.f-droid.org/packages/org.chromium.chrome.fdroid/)。

## 致謝

感謝 linsui 和 Licaon_Kter 的審查與測試，以及 [fdroiddata#3911](https://gitlab.com/fdroid/fdroiddata/-/work_items/3911) 裡的 F-Droid 社群。

## 授權

本 repo 的腳本：[BSD 3-Clause](LICENSE)。Chromium 本身採用 [BSD 3-Clause 授權](https://chromium.googlesource.com/chromium/src/+/main/LICENSE)。
