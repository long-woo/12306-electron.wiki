Welcome to the 12306-electron wiki!

开发也有段时间了，基本是在业余时间一点点完成各个功能的。开发过程中也遇到一些小坑，比如：
> - **提交订单时（onfirmPassenger/confirmSingleForQueueAsys），提示出票失败**<br />
 _获取联系人的地址不要发送（passengers/query）请求，一定要和官网的请求保持一致。_<br />
 _在发送（onfirmPassenger/confirmSingleForQueueAsys）请求时，记得要等待一定时间，等待的时间在（confirmPassenger/autoSubmitOrderRequest）请求返回的结果里（ifShowPassCodeTime）_
> - **自动更新**<br />
 _自动更新使用的是`electron-updater`，刚开始用的版本是2.17.2。有个bug，当执行完`update-available`事件时却没有执行`download-progress`事件，查看[issues（electron-build）](https://github.com/electron-userland/electron-builder/issues/2377)_