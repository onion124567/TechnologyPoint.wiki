1.function的正反调用
Component父子间function的调用：
父调用子，this.refs.son.methodname();//注意，son一定要render后,生成了Dom节点才能调用。否则会undefined;
子调用父，通过子constructor中，props传入。保存后直接调用即可。//注意：此为回调方法调用，会导致this为子，需提前将方法bind父。
例如this.jumpPre = this.jumpPre.bind(this)

2.setState
setState用来更新视图。如state有变化，则会更新视图。但setState有延迟，更改后不要立刻访问其值。setState第二个参数为回调函数。逻辑数据不建议存入state中。
setState前state需要构造方法被定义一次，不应多次定义state。

3.Dom节点
无特殊优化时，Dom节点在每次render时都会重新创建。
系统自动回收不用的Dom对象。

4.屏幕适配
android状态栏高度 StatusBar.currentHeight
iOS状态栏高度 20
iphoneX 屏幕 w:375 h:812 ;状态栏高度 44，底部按钮高度 34
iphone5S 屏幕 w:320 h:568

5.border
border为0.5时，在iphoneX等部分机型出现问题。renderView来代替border

6.KeyBoard
android:无问题，调用Keyboard.dismiss()即可
ios：隐藏Keyboard,  
UIManager.blur(this.textFieldID)
<TextInput onFocus={this.onFocus}/>
 onFocus = (e) => {
        //获取当前是激活的是哪个文本框
        if (Global.isIOS()) {
            this.textFieldID = e.nativeEvent.target
            this.input = ReactNativeComponentTree.getInstanceFromNode(this.textFieldID).stateNode;
        }
 }
键盘阻挡输入框，需给可滚动父容器添加滚动动画

7.State渲染优化
setState会刷新整个视图，如果所有View在一个component上，setState后都会重新渲染，建议进行优化，封装成单个component，调用组件方法局部刷新。如将titlebar,bottommenu封装，遇到flatlist需要刷新时，可刷新显示部分，在onViewableItemsChanged中再控制刷新。
此外，state中未影响部分建议直接写在return中，减少不必要的渲染.

8.componentWillReceiveProps
状态改变时，可以在此方法中再次接到props，可进行setState，重新渲染。

9.overflow
view的该style可以设置成 overflow:"hidden" 控制子布局不超过父布局，但在android上失效，可以给view设置背景颜色，非透明色，使其有效。

10.Component继承
继承时，子类state会覆盖父类state，父类中定义无效，如果需要用state，可以在子类中定义，父类中直接使用。子类render必须实现。

11.设置图文混排
<Text>标签作为容器，内包其他标签，包含的<Text>标签不可用fontFaimly属性，否则将失效

12.alignSelf
会改变控件大小

13.pointerEvents 
可用来解决view覆盖的事件拦截问题 pointerEvents={'none'}
auto：视图可以作为触控事件的目标。
none：视图不能作为触控事件的目标。
box-none：视图自身不能作为触控事件的目标，但其子视图可以。
此属性要加在容器类型的view上，加在Image上无效。

14interceptHorizontalPop={true}//当前ScrollView可右滑时，不触发手势返回
                    interceptPop={true}//当前ScrollView不触发手势返回


15 如果Text中包含Image，在样式中设置的width和height在安卓和苹果是完全不一样的。

可以使用下面的方法进行适配
import { PixelRatio } from 'react-native';

this.imageScale = Platform.OS === 'ios' ? 1 : PixelRatio.get();

<Text>

<Image style={{width: width * this.imageScale, height: height * this.imageScale}} />

</ Text>

16  onContentSizeChange={(event) => {
                              this.setState({
                                  textHeight: event.nativeEvent.contentSize.height>Global.TextInputHight?event.nativeEvent.contentSize.height:Global.TextInputHight
                              })
                          }}
用于TextInput自适应撑起高度

17 TouchableWithoutFeedback 的部分style属性，如position: 'absolute',位置会异常