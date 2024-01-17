## Last edited 17/1/2024

To be able to use the FCU you will need to join MERG. so you can get the program install files.
- https://merg.org.uk/
- You need a login and password to access the site.
- Link to the page [here](https://merg.org.uk/merg_wiki/doku.php?id=cbus_flim:cbus_flim)



### Stage 1

- Start the FCU program and have the module connected via a usb lead.
- To add the module to the FCU you will first need to use the Arduino Ide to send a message via the serial monitor. Type "r" in the message window and press enter on the computer keyboard. This is called "renegotiate"

![Screenshot 2024-01-17 215556](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/44fa9d35-25c6-4c8c-85cb-de01be62c48f)

- You will then see a new window appear from the FCU programme.
- Here you can see I have the Node Name as Node 1.
- The Node Number is set as 256.
- Node Type has picked up the Node Type from the 7 digit name given in the main sketch.

![Screenshot 2024-01-17 215831](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/618a9196-6eb5-4dd5-9f63-e1192c9e3c76)


