Welcome to the NSLmaze_UART_with_Raspy_FPGA_12Mbps wiki!
<img width="942" height="420" alt="image" src="https://github.com/user-attachments/assets/3f52891f-63d8-4e45-9bf5-4b48a7009cfc" />

<img width="1122" height="553" alt="image" src="https://github.com/user-attachments/assets/b24bb640-7a98-4827-b5f8-4c0fae29f2e1" />
Used 60Mhz(m_clock)
Uart 12Mhz(60Mhz/5)<br>
DE0CV rxd is PIN B12<br> 
 txd is PIN A12 with GPIO.
<img width="1003" height="643" alt="image" src="https://github.com/user-attachments/assets/f98e0276-db02-48c3-8415-0266d034869f" />
<img width="989" height="635" alt="image" src="https://github.com/user-attachments/assets/63d85438-f273-41ed-a6d6-532d2e0df94d" />
Rx_Data_o is reading 8-bit data.
<img width="652" height="157" alt="image" src="https://github.com/user-attachments/assets/84bf6495-db12-4f19-8a1f-c2c08afc6095" />
output is 0x30~0x33.(up down left right 4directions)
<br>
The input data is 18 words.
6*6/2=18<br>
0is goal<br> 1 (0b01)is road<br> 2(0b10)is start<br> 3(0b11) is wall<br>
speed this system times is 24us<br>
CPU time is 4us with dijkstra method. (AMD Ryzen 9 9950X3D 16-Core Processor)