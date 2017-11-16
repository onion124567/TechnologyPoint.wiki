Welcome to the TechnologyPoint wiki!

1 View.post  与Hanlder.post区别，View会在自己布局完成后调用post,在自己的post中对自己改变，是得不到希望的结果的。

2 View.setX 与setTranslate，做动画时最好用setTranslate，不会改变View本身的坐标位置，方便复原。

3 ViewGroup .clipchild 可用于 子View超出本View布局。 子View可超出容器

4 9path图片的最小拉伸像素是2个，可能是像素点不能整除原因。如果拉伸像素点只有1px，在显示上会有偏差。

5 此方法用于跳转到应用设置页，但在vivo手机上，应用设置页里没有权限设置，只能查看存储详情
  Uri packageURI = Uri.parse("package:" + context.getPackageName());//集成包使用
        Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, packageURI);
        try {
            context.startActivity(intent);
        } catch (Exception e) {//防止找不到页面
            e.printStackTrace();
        }