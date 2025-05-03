# Getting Started

To get started with XPU, you just need to add the following mod extension to your XenotypeDef node:

```xml
<li MayRequire="NachoToast.XenotypePatchUtils" Class="XenotypePatchUtils.PatchMePlease">
	<!-- :) -->
</li>
```

Now you can start adding rules, XPU will automatically find and process your XenotypeDef when the game starts.

The examples and documentation in this wiki should hopefully be pretty much all you need, but feel free to reach out if you have any questions.

> [!IMPORTANT]
> If requiring XPU as a dependency, ensure it's loaded **after** your mod (and any mods that may patch it's genes) to ensure XPU is working with the "latest" list of genes.

When writing rules, you should enable dev mode in the mod settings menu, this will log useful information about what XPU is doing in the log.

![image](images/Log.png)
