### 1:删除yapi 分类后，在上传该分类接口，找不到接口？
答：为了提高性能，插件做了一层本地缓存，将分类名称和id 保存下来了，如果删除了yapi 分类后，在上传该分类接口，需要重启idea,或者请检查方法名称是否有同样的

### 2:为什么出现sorry ,upload api error cause:请求参数 data 应当有必需属性 catid 
答：可能原因：1:yapi 版本太低，默认从1.5开始支持
            2:代码bug,请提issues,或加入yapi qq 群644642474，@ernest
