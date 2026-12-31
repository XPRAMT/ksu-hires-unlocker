<!--
Release notes for the next release (tools/release.py reads this file).
Write both sections, then run .\release.ps1. Lines inside HTML comments are dropped.
The per-device zip list is added automatically. A release refuses to run while "TODO" is left in this file.
-->
## 繁體中文

- 平板 liuqin：開機完成後無條件重啟一次音訊服務，不再依賴檢查覆蓋是否掛載、行程是否用了舊檔案，讓多取樣率埠保證進系統。手機 NX809J 行為不變。

## English

- Xiaomi Pad 6 Pro (liuqin): restart audioserver unconditionally once boot completes, instead of relying on the overlay-mounted / stale-inode checks, so the per-rate ports always load. NX809J behavior is unchanged.
