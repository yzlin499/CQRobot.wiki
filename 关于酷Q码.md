酷Q码你可以自己拼接，也可以使用sdk带的拼接方法\
拼接方法是CQRobot的静态方法,目前有的方法有

```
//图片酷Q码
static String getImgCQCode(String imgFile) {
    return "[CQ:image,file=" + imgFile + "]";
}
//音频酷Q码
static String getAudioCQCode(String audioFile, boolean magic) {
    return "[CQ:record,file=" + audioFile + (magic ? ",magic=true" : "") + "]";
}
//艾特酷Q码
static String getAtCQCode(String qqID) {
    return "[CQ:at,qq=" + qqID + "]";
}
```
酷Q码的具体使用请参考
