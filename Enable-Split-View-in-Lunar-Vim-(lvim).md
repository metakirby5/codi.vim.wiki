If you want to enable a split view in lunar vim 

<img width="762" alt="image" src="https://user-images.githubusercontent.com/62911544/156933112-15dba186-d39d-4799-ba67-9249f896073b.png">


you need to add in config.lua

```
-- Codi | enable split view
vim.g["codi#virtual_text"] = "0"
```


Thanks to wisdom **[henriquehbr](https://github.com/henriquehbr)** for discover the solution