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

## CAN中断回调函数
```C
/**
  * @brief          hal库CAN回调函数,接收电机数据
  * @param[in]      hcan:CAN句柄指针
  * @retval         none
  */
void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan)
{
    CAN_RxHeaderTypeDef rx_header;
    RxCAN_info_s RxCAN_info;//用于存储小米电机反馈的数据
    uint8_t rx_data[8];

    HAL_CAN_GetRxMessage(hcan, CAN_RX_FIFO0, &rx_header, rx_data);//获取CAN数据
    if (rx_header.IDE == CAN_ID_EXT) {//小米电机解码
        memcpy(&RxCAN_info,&rx_header.ExtId,29);//将扩展标识符的内容解码成对应内容

        if (RxCAN_info.communication_type == 2){//若为通信类型2的反馈帧就对应解码
          MI_motor_RxDecode(&RxCAN_info,rx_data);
        }

        if (RxCAN_info.motor_id == 1){//根据ID修改对应电机的返回值
            MI_Motor_1.RxCAN_info = RxCAN_info;
        }else if (RxCAN_info.motor_id == 2){
            MI_Motor_2.RxCAN_info = RxCAN_info;
        }else if (RxCAN_info.motor_id == 3){
            MI_Motor_3.RxCAN_info = RxCAN_info;
        }else if (RxCAN_info.motor_id == 4){
            MI_Motor_4.RxCAN_info = RxCAN_info;
        }
    }
}
```