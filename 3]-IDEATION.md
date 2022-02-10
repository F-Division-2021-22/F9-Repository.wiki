# **CONCEPT GENERATION**

##  **ENGINEERING DESIGN**

  ###  INPUT 
 | S.NO | INPUT |
 |:----:|:-----:|
| 1 | Pattern  | 
| 2 | Power supply |

 ### OUTPUT 
| S.NO | OUTPUT |
|:----:|:------:|
| 1    | drawn pattern |
| 2   | indication of end process |

 ###  BLACK BOX
![BLACK BOX 2](https://user-images.githubusercontent.com/97151923/151838146-82df68ba-d710-4d30-97a4-7f91e34c7312.png)


 ###  **FUNCTION DECOMPOSITION**

  | S.NO |   FUNCTIONS | SUB FUNCTIONS |
  |:----:|:-----------:|:-------------:|
  | 1 | read the input | switch on the bot |
  |||request for the input|
 |||read input|
  |||confirm the input |
| 2 | hold the pen | hold the pen |
||| make adjustment according to the size of pen |
| 3 |hold the paper | sense the paper |
||| hold the paper |
||| make adjustment |
| 4 | drawing the pattern | analysis the input |
||| movement accordingly |
||| stop when instructed and resume |
| 5 | indication of end process | stop after the completion |
||| indication of completion |
||| switch off the bot |
  ### **FUNCTION TREE**
![FUNCTION TREE 2](https://user-images.githubusercontent.com/97151923/151842914-c86df6c8-4a8d-4ae2-ae33-6fb439999059.png)

  ### **MORPHOLOGY CHART**
| FUNCTIONS | MEANS 1 | MEANS 2 | MEANS 3 | MEANS 4 |
|:---------:|:-------:|:-------:|:-------:|:-------:|
| SENSING  |ultrasonic sensor ![image](https://user-images.githubusercontent.com/97151923/149931573-0c3e96ff-2f8e-4cdd-a789-5b4d7a88e222.png) |photoelectric sensor ![image](https://user-images.githubusercontent.com/97151923/149928475-f9336534-1d18-46e0-8b4f-b59eee30a309.png) | IR Sensor ![image](https://user-images.githubusercontent.com/97151923/149928563-d18ab1c0-78cb-48ed-b85e-416c233a860c.png) |   proximity sensor ![image](https://user-images.githubusercontent.com/97151923/149928313-5180161c-6b95-49fb-ad49-e1e3c00231f9.png)|
| SELECTING RANDOM PATTERNS | Arduino Nano ![image](https://user-images.githubusercontent.com/97151923/149933803-b115286a-37b4-4dbf-ba89-da0326acac85.png)| Pocket Beagle ![image](https://user-images.githubusercontent.com/97151923/149927715-47ac4102-6f3b-40de-8b05-307afad25a38.png) | Node MCU v2 ![image](https://user-images.githubusercontent.com/97151923/149927917-5c7869e6-e0ad-4d58-b7f0-6aa1cb6b2a57.png)|Seeeduino Nano ![image](https://user-images.githubusercontent.com/97151923/149928109-3c7f796b-66b6-42c7-98ea-7f076c28cbcb.png)|
| DRAWING PATTERN | 3D printed arms ![arms](https://user-images.githubusercontent.com/97151923/149937500-600f85fb-3363-4da5-b750-b90cad118f94.jpg)| robotic arms ![image](https://user-images.githubusercontent.com/97151923/149937703-a080f900-b34d-4e48-b6a0-2e27c11195ae.png) | ![gear](https://user-images.githubusercontent.com/97151820/152110585-45fd5922-5db9-480d-8c37-af09bf2e6912.jpeg)|
| MOTORS | AC motor ![image](https://user-images.githubusercontent.com/97151923/149938816-190de602-7efc-4ac2-92ea-2f532c1f68be.png)| DC motor ![image](https://user-images.githubusercontent.com/97151923/149939052-26b80476-54f0-494b-a0e4-551f0a719ca8.png) |![image](https://user-images.githubusercontent.com/97151923/152083105-55ba94ef-d26b-4925-8508-bb46edc600ff.png)|![image](https://user-images.githubusercontent.com/97151923/152083297-c5eaa067-e9b3-4183-b799-6d3a5fc931d7.png)|
| INDICATION OF END PROCESS | LED ![image](https://user-images.githubusercontent.com/97151923/149927221-8b58606e-aca8-40ad-b390-4334c4589f0d.png) | Buzzer ![image](https://user-images.githubusercontent.com/97151923/149938463-d1c87606-d055-466c-904d-62b89877dd28.png) | process indicator ![image](https://user-images.githubusercontent.com/97151923/149927363-2ef065d1-04cc-4ce8-a283-db5fbdf1ed75.png)|

## **DESIGNS**
|  SL.NO |        DESIGN        | 
|:------:|:----------------------------------------------------------------------------------------------------------------:|
| 1|![WhatsApp Image 2022-02-01 at 9 20 05 PM](https://user-images.githubusercontent.com/97151923/152003180-545c4c51-1cdf-4291-b8d7-d1cecc9abd15.jpeg)|
| 2 |![de](https://user-images.githubusercontent.com/97151923/152002582-0f39dc6a-143c-44a3-beff-d7ba32ff1979.png) ![WhatsApp Image 2022-02-02 at 11 52 16 AM (1)](https://user-images.githubusercontent.com/97151820/152104732-98b8f269-3aeb-4fbd-8a7e-690642197b60.jpeg)|
| 3 |![design 3](https://user-images.githubusercontent.com/97151923/151695323-b54651b2-450f-4495-9609-733cce84392a.jpeg)|
| 4 |![ni](https://user-images.githubusercontent.com/97151820/152110593-0a725727-3f00-4fde-b219-323eb7011b81.jpeg)|
| 5 |![WhatsApp Image 2022-02-01 at 9 34 59 PM](https://user-images.githubusercontent.com/97151923/152005078-c8d008a9-4034-4e67-8c33-f9affe316109.jpeg)|

