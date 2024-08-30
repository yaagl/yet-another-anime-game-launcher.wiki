### 警告：您不再需要這麼做了。由於 Crossover 所提供的 MoltenVK 已經是最新版本，因此此步驟已經過時。
### Warning: you do not need to do this anymore. This step is deprecated, as the MoltenVK shipped by Crossover are up to date.

简体中文：
1. 从[此处](https://github.com/3Shain/winecx/releases/download/gi-wine-1.0/libMoltenVK.dylib)下载最新版MoltenVK
2. 用Finder打开 `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib64`, 将上面的文件替换本文件夹的同名文件(建议重命名旧文件作为备份)

但如果你还要正常使用crossover，修改以上文件会导致签名错误。解决方案是继续删掉 `/Application/CrossOver.app/Contents/CodeResources` 和 `/Application/CrossOver.app/Contents/_CodeSignature`。

---
English
1. Download [this file](https://github.com/3Shain/winecx/releases/download/gi-wine-1.0/libMoltenVK.dylib) (libMoltenVK.dylib)
2. Open with finder: `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib64`, replace the file with the same name in this folder (renaming for backup)

However, if you still want to normally use crossover，the modification above might break the codesign. The solution is to delete `/Application/CrossOver.app/Contents/CodeResources` and `/Application/CrossOver.app/Contents/_CodeSignature`。