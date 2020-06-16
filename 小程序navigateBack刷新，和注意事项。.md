* 为什么要刷新
* * 如果进入子页面进行操作，这些操作影响当前页面的显示结果，那就要进行刷新保证数据显示的正确性。
* 如何进行刷新
* * 在onshow函数中进行数据的更新即可
* 需要注意什么
* * 由于onshow函数不只在navigateBack后会待用，马上小程序进入后台后再次唤醒也会待用。对于前者我们是希望用在onshow函数中更新数据的。
但是对于第二种情况，我们是不希望数据再次更新的。**不然就会造成接口的频繁调用，消耗资源。** 
* 资源很贵吗？
* * 拿小程序来说，CDN 5GB是免费的， 25GB就需要30块钱. 对于商品详情页面，每个页面有图片少则200K， 多则2M，如果日活5000，有人多调用一次。及时200K，也会消耗1GB流量。 
* * 图片不是会缓存吗？ 是的图片可以缓存， 如果按20K算，一天就200M，一个月也会消耗6GB。
* Final
* * 在OnShow函数中更新数据
* * 引入flag，用来标记数据是否需要更新。 在navigateBack之前，调用下面代码，设置flag的值。
>            let page = getCurrentPages();
>            let prevPage = page[page.length - 2];
>            prevPage.setData({
>              needUpdate：true
>            });
>            wx.navigateBack({
>              delta:1
>            })
