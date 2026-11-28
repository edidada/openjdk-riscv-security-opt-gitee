# RISC-V AES ECB/CBC 加密优化

此补丁为 OpenJDK HotSpot 增加基于 Zba/Zbb 的实验性 AES ECB/CBC
加密路径，覆盖 128、192、256 位密钥。ECB 批量处理独立数据块，
CBC 保持加密链的顺序依赖。补丁不新增解密实现。

OpenJDK 基线提交：`ef54ca1c775881843f0710a8148f379a6e209816`。
在该版本的干净 OpenJDK 源码根目录运行：

    git apply --check /path/to/aes-ecb-cbc-sg2044-tested.patch
    git apply /path/to/aes-ecb-cbc-sg2044-tested.patch

实验路径默认关闭。复现非 Zvkn 路径时，补丁版使用：

    -XX:+UnlockExperimentalVMOptions -XX:+UseRiscvExperimentalAES
    -XX:+UnlockDiagnosticVMOptions -XX:-UseZvkn

该实现使用依赖秘密数据的查表，不保证恒定时间，仅供实验评估。

## 验证结果

SG2044 上通过 ECB/CBC 加密正确性检查和解密回退检查。
两个平台均使用 OpenJDK 28-internal fastdebug，关闭 Zvkn，绑定 CPU 0。
基线使用原版 JDK 并关闭 AES intrinsic；补丁版开启实验路径。
使用 SunJCE NoPadding，每次输入 1 MiB，预热 192 次，计时 1024 次。
以下为单轮固定工作量结果，单位为 MiB/s；两平台六组基线和补丁版的密文摘要均一致。

| 模式 | SG2044 原版 → 补丁版 | lanxin2 原版 → 补丁版 |
| --- | ---: | ---: |
| ECB-128 | 42.81 → 119.82（2.80×） | 78.12 → 208.36（2.67×） |
| ECB-192 | 37.67 → 101.58（2.70×） | 68.54 → 175.61（2.56×） |
| ECB-256 | 31.90 → 87.85（2.75×） | 57.85 → 151.87（2.63×） |
| CBC-128 | 37.38 → 110.53（2.96×） | 69.46 → 163.34（2.35×） |
| CBC-192 | 32.46 → 93.69（2.89×） | 61.60 → 137.36（2.23×） |
| CBC-256 | 27.87 → 80.74（2.90×） | 52.54 → 118.55（2.26×） |
