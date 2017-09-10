# arduino-dw1000 

_(Arduino goes DW1000)_

A library that offers functionality to use Decawave's DW1000 chips/modules with Arduino/AVR
(see http://www.decawave.com/products/dwm1000-module).

# What can it do for me?
This lib allows to use the DW1000 UWB chip with Arduino. The DW1000 is a UWB radio transceiver to measure range very accurately. You can for example use it for indoor navigation and positioning. It's like GPS, but much more accurate and also works indoor!

There are some videos online which show the performance and an application.
https://youtu.be/t1kuF8y7Lwg

https://youtu.be/2MKSFAHrWqY

The DW1000 chip can also be used to have muliple tags located simultaneously, as shown here 
https://youtu.be/vubk64ok1TA


![localino](https://cloud.githubusercontent.com/assets/4239543/20702015/3dc1bf28-b616-11e6-98b3-edd8fcde85b5.png)(https://youtu.be/t1kuF8y7Lwg)

# Location software
There is python code available online on the Localino website, which allows to locate and track multiple tags. The python code retrieves UDP datagrams send from the Anchors to the application. It processes and draws them on a map nearly in realtime. 
see here: http://www.localino.net/shop/detail/index/sArticle/14/sCategory/8
