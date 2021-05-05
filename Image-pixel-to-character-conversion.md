Lets take an example<br/>
640*480 pixel image.<br/>
Total pixels = 640*480 = 307200<br/>
For each R G B 307200 pixels<br/>
So total indices of image matrix = 307200*3 = 921600<br/>

1 char = 1 byte = 8 bits<br/>
Need to store every bit of input in last bit of image byte<br/>

Therefore 921600/8 = 115200 characters can be stored in an image of 640*480 pixels. 