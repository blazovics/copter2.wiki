# Requirements

 - A terminal emulator (on Windows the go-to one is [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))
 - A way to connect the board to your computer (in most cases this is an UART-USB adapter)

# Setup

1. Connect the board to your computer, and check the assigned COM port in Device Manager. At the time of writing this article, these are the assigned pins on the board:
    - RX on PB15 (connect this to TX on the adapter)
    - TX on PA9 (connect this to RX on the adapter)
2. Connect to the given COM port with the terminal emulator, make sure to set the correct transmitting options. At the time of writing this article, these are the following:
    - Speed (baud rate): 115200
    - Data bits: 7
    - Stop bits: 1
    - Parity: None
    - Flow control: None

# Programming

Currently there are two ways of transmitting data from the board, textual, and numeric. All the related functions and data types are defined in the header `DebugTask.h`.

Before anything can be transmitted, it is important to set the UART handler of the debug task. This can be done using the method `void setDebugUartHandler(UART_HandleTypeDef * huart)`.

## Transmitting text

You can send C-type strings from the board using the function `bool pushMessage(const char text[lineLength])`. The constant `lineLength` is the maximum length of the string that can be transmitted (this includes the closing `\0`). This macro is defined in the same header, and can be modified with enough consideration.

The function returns `true` if the message was successfully copied to the message queue. If it returns `false`, the queue was either full, or a different error occurred that is not related to the actual sending of the string.

## Transmitting numbers

The numeric data are formatted in the format described below.

```
typedef struct {
  char messageId;
  uint32_t timestamp;
  char dataCount;
  float data[4];
} DebugMessage;
```

This is transmitted as a bytestream with the following format (the numbers are in network byte order):

```
0xFF 0xFF 0xFF 0xFF 0xFF timestamp messageId dataCount data[0] data[1] data[2] data[3] timestamp messageId dataCount data[0] data[1] data[2] data[3]
^                      ^ ^       ^ ^       ^ ^       ^ ^                             ^ ^^^                                                       ^^^
 4 bytes, message type    4 bytes   1 byte    1 byte            4 bytes each                    ...and repeating for every piece of data sent 
```

The data can be added to the sending queue using the function `bool pushDebugMessage(DebugMessage message)`. The return values hold the same meaning as described earlier with textual data.