# icloud_cn

## 安装方法一

首先将本集成拷贝至homeassistant `/config/custom_components`目录下，推荐方法如下：

```bash
cd /config/custom_components
git clone https://github.com/longnk/ha-icloud-cn

```

clone完成后，重启HA即可在配置->设备与服务->添加集成中找到ha_icloud_cn集成，添加与使用方法同原icloud集成一样，这里就不多介绍了。

__需要注意的是，与原icloud集成相比，除了domain以外，其他完全一致，甚至包括unique_id等等，建议不要与原icloud集成配置同一个icloud账号。__

## 安装方法二
1、直接在Hacs中自定义添加repo存储库

2、存储库路径填入：``` longnk/ha-icloud-cn ```

3、存储库类别填入：集成，然后提交

4、浏览并下载存储库，搜索``` icloud_cn ```

5、安装完毕后需要重启HA

6、最后配置方法同：重启HA即可在配置->设备与服务->添加集成中找到Apple iCloud ChinaMainLand集成，添加与使用方法同原icloud集成一样，这里就不多介绍了。
