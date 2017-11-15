Welcome to the TechnologyPoint wiki!

View.post  与Hanlder.post区别，View会在自己布局完成后调用post,在自己的post中对自己改变，是得不到希望的结果的。

View.setX 与setTranslate，做动画时最好用setTranslate，不会改变View本身的坐标位置，方便复原。

ViewGroup .clipchild 可用于 子View超出本View布局。 子View可超出容器

9path图片的最小拉伸像素是2个，可能是像素点不能整除原因。如果拉伸像素点只有1px，在显示上会有偏差。