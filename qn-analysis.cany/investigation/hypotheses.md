# Hypotheses

## hyp_1 (Supported)

样本被 VMProtect 保护，静态分析只能可靠看到保护壳及显式导入，原始业务代码大部分被隐藏。

Prediction: PE 中应存在高熵 .vmp0/.vmp1 节，入口点位于保护节，函数和可读业务字符串覆盖受限。

Supporting: ev_3bbc24a3fe694036135f22aaf9853e75581c6c8adc5222804ce0b1bc7aa2aee8, ev_c3d6bd560df32c5958e04c572d766e6bcaf51a57b79ea4c9baabb08f3cf21278, ev_e4f7923f69a585a6f100e45f36b52bdbc21f967959c74e92007afe5a7575d7eb, ev_1591284b6a4158059fa1aa82b7f677d69a5b8a9319b60691c9f09848a4a8a399, ev_72743aba12876f8db2efff3960ea74fdca437d6d327780f0448d8a0373a3ad88

- 观察确认 .vmp0/.vmp1，.vmp1 熵 7.9807；入口 0xc31bfe 位于 .vmp0；仅恢复 2 个函数和 16 个资源区字符串，符合预测。
