Android自定义容器问题
问题一：运营弹窗只加载，不渲染
原因：不明，猜测为RN升级优化，RnRootView不绑定至页面时，不渲染。
解决方案：主动调onMeasure，或加载1像素至页面。（注意要用栈顶可用的Activity）
示例：
Activity activity= UserHelper.getCurrentActivity();
ViewGroup viewGroup = (ViewGroup) activity.getWindow().getDecorView().findViewById(android.R.id.content);
viewGroup.addView(this.vContianer,this.createLayoutParams(activity,1,1));
问题二：运营弹窗页面不刷新
原因：弹窗未走正常Activity生命周期，页面刷新监听未注册。
解决方案：主动调用 com.facebook.react.ReactInstanceManager#onHostResume(android.app.Activity) 注册监听
示例：
mReactInstanceManager.onHostResume(mActivity);
问题三：加载白屏
原因：RelativeLayout加载com.autohome.mainlib.business.reactnative.base.AHCommRNFragment时，大小异常，显示白屏
解决方案：替换RelativeLayout为FrameLayout
问题四：底部加载不完
原因：RelativeLayout中的ViewPager加载com.autohome.mainlib.business.reactnative.base.AHCommRNFragment时，高度值抖动
解决方案：替换RelativeLayout为FrameLayout

ReactNative升级问题
问题一：TypeError: undefined is not an object (evaluating '_reactNative.Text.defaultProps.allowFontScaling = false')
原因：全局设置字体，属性异常
解决方案：Text.defaultProps={...(Text.defaultProps||{}),allowFontScaling:false};
问题二：xxxx' could not be found within the project or in these directories:node_modules
原因：语法问题不支持全局导入，不支持require语法
解决方案：用绝对路径
问题三：TypeError: undefined is not an object (evaluating '_reactNative.BackAndroid.addEventListener')
原因：BackAndroid废弃
解决方案：替换BackHandler
问题四：TypeError: undefined is not an object (evaluating '_reactNative.RCTDeviceEventEmitter.addListener')
原因：RCTDeviceEventEmitter引入位置错误
解决方案：import RCTDeviceEventEmitter from '../../node_modules/react-native/Libraries/EventEmitter/RCTDeviceEventEmitter';
问题五：react-navigation升级
原因：react-navigation引入语法错误
解决方案：升级
示例：
import {
    createStackNavigator
} from '@react-navigation/stack'
import { NavigationContainer } from '@react-navigation/native';
const Stack = createStackNavigator();
export default class App extends Component{

    constructor(props) {
        super(props)
    }
    render() {
        return <NavigationContainer>
            <Stack.Navigator headerMode="none"
                             gestureEnabled={false}
               
            >
                <Stack.Screen name='Home' component={OilOnlineRefuelingPage}
                              initialParams={{ itemId: 42 }}
                />
            </Stack.Navigator>
        </NavigationContainer>;
    }
}
问题六：TypeError: undefined is not an object (evaluating 'this.props.navigation.state.params.data')
原因：navigation语法更新
解决方案：换this.props.route.params.data

问题七：TypeError: undefined is not an object (evaluating 'WebView')
原因：WebView从reactnative里移除
解决方案：单独引入WebView
示例：
import { WebView } from 'react-native-webview';
<WebView
    showsVerticalScrollIndicator={false}
    ref="web"
    onLoadStart={()=>{
       
    }}
    onError={(e)=>{
       
    }}
    onLoadEnd={(e)=>{

    }}
    scrollEnabled = {false}
    // injectedJavaScript = {renderChart(this.props)}
    style={{
        height: 400,
        width: screenW-32,marginLeft:16,marginRight:16,
        backgroundColor: "white"
    }}
    scalesPageToFit={Platform.OS !== 'ios'}
    source={{uri:uri}}
    onMessage={event => {
    }}
/>

问题八：nodemodules下语法错误，如createStackNavigator.tsx: Unexpected token
原因：生成多余文件
解决方案：删除.buckconfig .flowconfig等文件
