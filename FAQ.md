Q: This code is unoptimized and I can help improve it, can I submit a pull request? \
A: Yes, please do! \
Q: The windows app doesn't detect the random number even after I pressed load and finished the number generation on the arduino, why? \
A: The program uses COM3 as the default port, it is possible that windows bound your arduino board to another COM port. \
To check which port your arduino is on go to device manager and then "Ports (COM & LPT)" and you should see your arduino board there. \
Do keep in mind that I haven't implemented a COM port select yet so you'll have to modify and build the source code yourself to fix it. I promise, I'll eventually get to fixing it!
