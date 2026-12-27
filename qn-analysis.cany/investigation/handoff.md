# Handoff

已完成 QN精灵.exe 的纯静态 Craft Anything 分析，未执行样本。样本 SHA-256=bdf377de523ba68f34e6b707db09bf8a51c0b0ed8e93ed601287f7e7081835a2，是 32 位 x86 Windows GUI PE，具有 VMProtect .vmp0/.vmp1 和 7.9807 高熵节；仅见 2 个混淆函数、16 个资源字符串。清单要求管理员权限，文件无内嵌签名。已保存 fnd_1..fnd_6 与未决行为/来源问题。不要把 VMProtect 或导入表直接等同于恶意行为，不要声称已观察到网络、Cookie、文件或注册表操作。若继续动态分析，必须另获用户明确同意，并只在隔离可回滚、无真实凭据的 Windows VM 中运行，随后脱壳重做静态分析。
