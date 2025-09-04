
# MACRO 

## Macro for identification 

These are [MACRO](https://www.geeksforgeeks.org/c/macros-and-its-types-in-c-cpp/) , basically this is a text that will be replaced by a value before compilation.

These help us to define the identifiant for each module of the MMC. 
```
#define MMC_LEAD 0
#define MMC_SM1 1
#define MMC_SM2 2
#define MMC_SM3 3
#define MMC_SM4 4
#define MMC_SM5 5
```
This is a structure where we have a **lead** module tranferring data to follower modules. 

## Macro functions

These are equivalent to the macro, but represents a set of instruction so that it can be used as a function. 

We have the fonction SET_SIGNAL :

```
#define SET_SIGNAL(cmd, id, val) \
    do { \
        if (val) (cmd) |= (1 << (id)); \
        else (cmd) &= ~(1 << (id)); \
    } while(0)
```

The lead module is going to send a byte (8 bits) which is cmd, telling which one of the module is going to be inserted. A byte containing 8 bits means that we can define up to 8 modules to be inserted or not. 

The value id is either MMC_SM1, MMC_SM2...etc. 

And val, is 1 or 0 to either insert the module defined by ID. 

From the lead module side, we have to retrieve which module is inserted with the function : 

```
#define GET_SIGNAL(cmd, id) (((cmd) >> (id)) & 0x01)
```
This function retrieve if the module (défined by ID) is inserted or not (0 or 1) by analysing the cmd byte. 

# Variables

First of All before flashing the code in the board, you'll need  to change this variable : 

```C
uint8_t module_ID = MMC_SM2;
```

you need to change this variable with the module you working with (MMC_LEAD, MMC_SM1...etc.)

In term of communication here is the structure of the variable that is going to be exchange by each module.

```c
struct MMC_frame {
	uint8_t command;
	float32_t Capacitor_Voltage;
    uint8_t status;
	uint8_t ID;
}__packed;
```

Each time the module are communicating, they are going thiis exact frame. 

It's going to be : 

- Command (1 byte) :  A value send by lead to follower. There is 8 bits here, each one represent if a module is going to be inserted or not. Since there is 8 bits, we can only represent 8 modules. More than that we will need a variable of greater size.
- Capacitor (4 byte) : A value send by follower to lead. This contains the value of the  capacitor voltage that need to be send for capacitor voltage balancing.
- Status (1 byte) : A value send by lead to follower. This tells the module if they should be in power mode or in iddle mode. This is used so that the lead can turn off the power of each module.
- ID (1 byte) : A value send by follower to lead. This tells from which module the information is coming from. 

This make a total of 7 byte.

After we have : 

```c
typedef MMC_frame MMC_frame_t;
static MMC_frame_t dataTX_mmc;
static MMC_frame_t dataRX_mmc;
```

The first line define a type from the structure we created defining the frame from the message.
And then the two lines after that, you have dataTX_mmc, and dataRX_mmc. These are two structures for transmiting the information (Tx) and receiving it (Rx).

Basically, we want to modify dataTX_mmc when sending an information, and check dataRX_mmc when receiving the information. 

# Functions for communication

## Initialization

The communication used between the modules is RS485, thr first step is to initialize the peripheral : 

```C
    communication.rs485.configure(buffer_tx, buffer_rx, sizeof(buffer_rx),
				      reception_function,
				      SPEED_20M); // custom configuration for RS485
```
These function initialize the RS485 and use the following input : 

- buffer_tx and buffer_rx : 

```
uint8_t buffer_tx[7];
uint8_t buffer_rx[7];
```

This is an array containing 7 bytes, this is the variable where we store data that the MCU will use to send and receive. But we, user, will use dataTX_mmc and dataRX_mmc to send and receive. We will see how to store the data of dataTX_mmc in buffer_tx for example.

- size of buffer

This is the size of the data to be send/receive. It is important to notice that this size is the same whether your make transmission or reception. Thus the value of sizeof(buffer_rx) for all the module.

- reception function

We will see this later, but in a nutshell when you finish receiving data you'll enter in this and you can make data processing there.

- Speed

The speed of the data communication, here SPEED_20M means that the speed is 20Mbits/s.  
For reference 7 byte with such speed take 2.8 µs i.e. for N modules communicating this will take : 
$$N \cdot 2.8 \ \micro s$$
So the more they are module communicating , the more it will take time so be carefull ! 

## Workflow when communicating 

## As lead

The lead is the one who initiate the tranmission. When transmiting data, you need to change the structure dataTX_mmc.

As the lead first of all, you'll need to define the insertion order.
This is where the macro function SET_SIGNAL is going to play an important role : 

```C
SET_SIGNAL(dataTX_mmc.command, MMC_SM1, 1); // SM1 inserted 
SET_SIGNAL(dataTX_mmc.command, MMC_SM2, 0); // SM2 not inserted
SET_SIGNAL(dataTX_mmc.command, MMC_SM3, 1); // SM3 inserted
SET_SIGNAL(dataTX_mmc.command, MMC_SM4, 1); // SM4 inserted
SET_SIGNAL(dataTX_mmc.command, MMC_SM5, 0); // SM5 not inserted
SET_SIGNAL(dataTX_mmc.command, MMC_SM6, 1); // SM6 inserted
```

The `command` variable from the structure dataTX_MMC is modified.
Following this example, you can see how to use correctly the function to insert the wished module.

Each time we're about to transmit data from the RS485, it's important to select the ID of the module sending : 

```C
dataTX_mmc.ID = module_ID;
```

Finally the lead controls whether the module power are ON or OFF with the `status` variable of the structure : 

```c
dataTX_mmc.status = 1; // The modules are ON
dataTX_mmc.status = 0; // The modules are OFF
```

After the modification of the structure, what you need to do is store the current data in the structure in the buffer_TX. For that you'll do : 

```c
memcpy(buffer_tx, &dataTX_mmc, sizeof(dataTX_mmc));
```

This basically copy the information in the structure in the buffer, the buffer is what the micro-controller can read to send the digital data throught RS485. 

When we have stored the data we wish to send in the buffer, this is where we can use this function : 

```c
communication.rs485.startTransmission();
```

This initiate the exchange from the lead to the modules. 

## As followers 

When the lead has send the insertion order to the followers, the followers will one by one send back their capacitor value to the lead. 

For that, we use the reception function, this is function in which we enter after receving exactly 7 bytes of data (as defined in the initialization function of the rs485).  Basically, when we finish receiving a data, we'lle enter this function.

```c
void reception_function(void)
{
	dataRX_mmc = *(MMC_frame_t *) buffer_rx;

	if(module_ID == MMC_LEAD)
	{
		MMC_capacitor_voltage[dataRX_mmc.ID-1] = dataRX_mmc.Capacitor_Voltage;
	}

	else
		{
            if(dataRX_mmc.ID == MMC_LEAD)
            {
                /* retrievig command from lead message*/
                module_comand = GET_SIGNAL(dataRX_mmc.command, module_ID);	
                /* retrieving status */
                if(dataRX_mmc.status == 1)
                {
                    mode = POWERMODE;
                }else{
                    mode = IDLEMODE;
                }
            }
			
            /* The board following the ID of the one who sent will start sending 
                the next message */
			if((dataRX_mmc.ID == module_ID-1))
			{
                dataTX_mmc = dataRX_mmc; // Copy the received data to the transmission data
                dataTX_mmc.ID = module_ID;
                dataTX_mmc.Capacitor_Voltage = MMC_voltage; /* TODO :uncomment when we get the voltage */
                if(mode == POWERMODE)
                {
                    memcpy(buffer_tx, &dataTX_mmc, sizeof(dataTX_mmc));
                    communication.rs485.startTransmission();
                }
			}
	
		}
        counter_receive++;
}
```

The reception works like this : 

- We check the ID to see if the current module is the lead or follower.
- If it's the lead, he store the data of the capacitor of the other modules
- If it's the followers : They check from whom the message is coming from. If it's the lead they retrieve their information about insertion, and status (turning on the power).

the transmission is hapenning in order : 

```
MMC_LEAD->MMC_SM1->MMC_SM2->MMC_SM3->...->MMC_SM5
```

# Shematic summary

![schematic_twist](https://github.com/user-attachments/assets/4c85b64f-1287-4d0e-b68a-115f07793a8e)

The twist are connected physically in daisy chain, but topologically they're in bus. When one is sending an information the the others are listening.
