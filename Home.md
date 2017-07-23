
# How to use
An dieser Stelle soll eine kleine Einweisung in die Benutzung des Scripts erfolgen.

## Serielle Schnittstelle initialisieren
`void USART_init(void)`

## Serielle Daten empfangen
`unsigned char USART_receive(void)`

## Serielle Daten senden
`void USART_send(unsigned char data)`

## String über serielle Schnittstelle senden
`void USART_sendString(char* stringInp)`