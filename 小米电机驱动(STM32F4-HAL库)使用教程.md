# 介绍
在使用小米电机的时候我们通常会选择一种模式进行控制，可以参考示例代码中的各种模式控制代码。

除了发送控制指令对电机进行控制外，我们通常还需要获取电机的状态，这时候就需要用到CAN中断回调函数来接收电机返回的信息，同样可以参考示例代码中的中断回调函数代码。

# 示例代码
## 运动控制模式

```C
void control_task(void const *pvParameters)
{

    while (1)
    {

        vTaskDelay(CHASSIS_CONTROL_TIME_MS);//系统延时(os delay)
    }
}
```