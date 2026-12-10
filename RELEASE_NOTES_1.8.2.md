# PC711Probe 1.8.2

The standard build now matches the SK hynix PC611 512 GB (`HFS512GD9TNI-L2A0B`, PCI `1C5C:1639`) in both the early MSI-X probe and the NVMe interrupt path. Existing `1C5C:174A` matching is retained. Thanks to @Emilelu for the report and initial patch in #11.

标准版现已在早期 MSI-X 探测和 NVMe 中断两条路径匹配海力士 PC611 512 GB（`HFS512GD9TNI-L2A0B`，PCI `1C5C:1639`），并保留对 `1C5C:174A` 的匹配。感谢 @Emilelu 在 #11 中提供设备信息和初始补丁。

## Downloads / 下载

- `PC711Probe-1.8.2.zip` — standard build / 标准版，限 `1C5C:174A` 或 `1C5C:1639`，且 NVMe class 为 `01:08:02`。
- `PC711ProbeForce-1.8.2.zip` — opt-in Force build / 可选 Force 版，匹配任意 Vendor/Device，限 NVMe class `01:08:02`。
- `SHA256SUMS.txt` — archive checksums / 压缩包校验值。

Choose one variant for macOS 11–15. / macOS 11–15 二选一加载。
