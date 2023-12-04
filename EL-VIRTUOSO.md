Welcome to "EL VIRTUOSO" wiki!

# INTRODUCTION 

From the [brainstorming](https://github.com/Fasero11/Mecatronica-Proyecto/wiki/Brainstorming) section, we finally decided to implement our lovely autonomous recorder, also known as El Virtuoso. This name comes from the Italian word "virtuoso", which refers to an individual who possesses an outstanding talent and technical ability in a particular art, in this case, playing a musical instrument. In addition, since this word comes from Italian, it is pronounced the same both in Spanish and English, so it is a way to stay true to what we want to convey.

# MATERIALS
An important step to remember is how we will handle the construction of Virtuoso. How will we manage and assemble the materials for this project?

As this project is made by students, we have limited resources and means of production. The following list includes the materials used and its approximate prices: 


| Material | Description | Price |
| --- | --- | --- |
| [ESP 32](https://www.amazon.es/AZDelivery-NodeMCU-ESP-WROOM-32-Tablero-Desarrollo/dp/B071P98VTG/ref=asc_df_B071P98VTG/?tag=&linkCode=df0&hvadid=420332609952&hvpos=&hvnetw=g&hvrand=5620815797333341250&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-367709801435&mcid=3d70e6bcfd893892ad3765abff89e9f9&ref=&adgrpid=98816269809&th=1) | Enables dynamic prototyping with straightforward programming | 10,99€ |
| [Breadboard](https://www.amazon.es/AZDelivery-NodeMCU-ESP-WROOM-32-Tablero-Desarrollo/dp/B071P98VTG/ref=asc_df_B071P98VTG/?tag=&linkCode=df0&hvadid=420332609952&hvpos=&hvnetw=g&hvrand=5620815797333341250&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-367709801435&mcid=3d70e6bcfd893892ad3765abff89e9f9&ref=&adgrpid=98816269809&th=1) | Prototype board for the quick establishment of electronic circuits with 400 contacts | 5,49€ |
| [Jump Wires](https://www.amazon.es/Ociodual-protoboard-arduino-solderless-breadboard/dp/B075NFPLN9/ref=asc_df_B075NFPLN9/?tag=googshopes-21&linkCode=df0&hvadid=529772282285&hvpos=&hvnetw=g&hvrand=4409983058996485794&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-1463286893645&psc=1&mcid=bc1ee9257021399991eeccb3752678c8) |  Wires that have connector pins at each end | 3,79€ |
| [Flute](https://www.amazon.es/Hohner-18829-Flauta-de-pl%C3%A1stico/dp/B005ZPEZ9W/ref=asc_df_B005ZPEZ9W/?tag=googshopes-21&linkCode=df0&hvadid=195290224540&hvpos=&hvnetw=g&hvrand=10066154410005650953&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-83156655420&psc=1&mcid=715c1d65af0436b891138e6ef65efd83) | Hohner flute | 11,79€ |
| [PLA](https://www.amazon.es/SUNLU-Filamento-Impresoras-Impresiones-Tolerancia/dp/B0CB8FYSTK/ref=asc_df_B0CB8FYSTK/?tag=googshopes-21&linkCode=df0&hvadid=678641603682&hvpos=&hvnetw=g&hvrand=17017229429629203987&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-2217389660128&psc=1&mcid=72fec89866873ee8820b85193700c760) | Filament for 3D printer | 17,99€ |
| [Foam rubber](https://www.amazon.es/INNSPIRO-l%C3%A1minas-b%C3%A1sicos-20x30cm-x1mm-Surtido/dp/B0BXPL9BM9/ref=asc_df_B0BXPL9BM9/?tag=googshopes-21&linkCode=df0&hvadid=669612471833&hvpos=&hvnetw=g&hvrand=1935013056453783586&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=20296&hvtargid=pla-2194586748867&psc=1&mcid=fdadb1f61ee33da49bc4f6a54bf87844) | Foam rubber used in crafts | 1,66€ |
| [Elastic Bands](https://es.aliexpress.com/i/1005002634545662.html?gatewayAdapt=glo2esp) | Small elastic rubber bands | 0,62€ |
| [Velcro](https://es.aliexpress.com/item/1005003012023047.html?src=google&src=google&albch=shopping&acnt=439-079-4345&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=18928172568&albag=&trgt=&crea=es1005003012023047&netw=x&device=c&albpg=&albpd=es1005003012023047&gad_source=4&gclid=CjwKCAiAvJarBhA1EiwAGgZl0CSlKaXxf6qapdwsZjJs6d4yW7-AgZJgfeVpGoyS1rXr-yUr6nwOhRoCDf8QAvD_BwE&gclsrc=aw.ds&aff_fcid=36032a8b2b6b45b6aaab4586d467e3e2-1701201122404-06324-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=36032a8b2b6b45b6aaab4586d467e3e2-1701201122404-06324-UneMJZVf&terminal_id=bf4fbc400cfc4598831d1c47a1374d85&afSmartRedirect=y) | to stick some parts of the flute and 3D printer | 0,65€ |
| [sg90](https://www.amazon.es/Miuzei-Caminar-Helic%C3%B3ptero-Veh%C3%ADculo-Control/dp/B0BBR4D8SZ/ref=sr_1_1_sspa?keywords=Sg90%2BServo&qid=1701599573&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1) | Servos that move the sticks | 3,30€ x 8 |
| TOTAL |  | 79,38€ |

# 3D DESIGN
From high school, it is quite common to have one recorder at home, but to start modeling our prototypes, we needed a 3D flute imported to have a truthful guide:
<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/flute_3d.jpeg" width="50%" height="50%">
</p>

We doubted whether to make the structure modular or not, but we finally decided to use a **modular** structure fixed together with M3 screws. It did not take a long time to print and if we made any mistakes it was far easier to fix them.

These were our initial structures and ideas for modeling: 

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/initial_3d_structure.jpeg" width="150" height="300">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/initial_3d_structure_2.jpeg" width="200" height="300">
      <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/initial_3d_structure_3.jpeg" width="30%" height="30%">
</p>

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/printed_initial_bottom_part.jpeg" width="30%" height="30%">   
</p>

<p align="center">  
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/stand.jpeg" width="30%" height="30%"> 
 <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/stand_2.jpeg" width="30%" height="30%"> 
</p>
Final results: 

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/ball_short_long.gif" width="30%" height="30%">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/base_velcro.gif" width="30%" height="30%">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/in_out.gif" width="30%" height="30%">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/long_short.gif" width="30%" height="30%">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/tower_diagonal.gif" width="30%" height="30%">
</p>

This is how it looks when everything is assembled: 

<p align="center">  
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/mounted_front.jpeg" width="30%" height="30%"> 
 <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/mounted_back.jpeg" width="30%" height="30%"> 
 <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/mounted_lay_down.jpeg" width="30%" height="30%">  
</p>

# COVERING THE HOLES.
As you can see, the balls that were placed in every hole were made of hard plastic and did not fit well in the holes. So, we needed to find a solution for it and "humanize" the balls. In other words, we needed to make the end-effectors more similar to a human finger. 

We looked for many solutions such as styrofoam balls, modeling clay, rubber balls... but none of them were successful. In the end, using **modeled foam rubber** was the best option, since its texture was the closest one to the human skin.

To make the holes' cover it is necessary to follow the next steps: 

### **Step 1**
Gather all materials: 
* A towel to protect the working surface
* Foam sheets
* Scissors
* Iron
* A4 paper folded in half
* The 3D-printed pieces we want to cover

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/cover_ball_images/step1.jpeg" width="30%" height="30%">
</p>

### **Step 2**
Cut the foam sheets into pieces that fit the piece to be covered. It is advisable to leave a few extra centimeters just in case.

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/cover_ball_images/step2.jpeg" width="30%" height="30%">
</p>

### **Step 3**
Take one of the previously cut foam pieces and insert it between the previously folded paper.
<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/cover_ball_images/step3.jpeg" width="30%" height="30%">
</p>


### **Step 4**
With the iron heated, make several passes over the paper until you see the foam sheets shrink.
<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/cover_ball_images/step4.jpeg" width="30%" height="30%">
</p>

### **Step 5**
Quickly, before the material cools, stretch it over the surface you want to cover and apply force until it becomes taut. Secure it with a rubber band to prevent movement.

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/cover_ball_images/step5.jpeg" width="30%" height="30%">
</p>

This is the final look: 

<p align="center">  
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/images/mounted_foam.jpeg" width="70%" height="70%"> 
</p>

# MECHANICS

To connect the end-effectors to the servos, we designed and printed two different servo crowns. These crowns are based on [this](https://www.thingiverse.com/thing:5164149) 3D design by Tokyo_Bird. By adapting their model to our needs, we were able to make a perfect fit. In addition, a small hole was left in the crown so we could connect the piece to the servo using a small M2 screw. The final result were some truly robust servo crowns that allowed us to connect the servos with the end-effectors easily.

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/initial_mechanics.gif" width="40%" height="40%">
</p>

<p align="center">
   <img src="https://github.com/Fasero11/Mecatronica-Proyecto/blob/main/gifs/mechanic.gif" width="40%" height="40%">
</p>


# SOFTWARE 
There are two different Arduino Sketches: flauta_esp.ino and flauta_mega.ino.

flauta_esp.ino uses the library "ESP32Servo.h" an is intended for the ESP32. In addition, it implements Bluetooth capabilities so you can command the robot with your phone using any Bluetooth Terminal app. For example [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=es_EC&pli=1). When using this board make sure you use servos that work at 3.3v. You can also use 5v servos, but you will need to use a step-down module or a voltage divider to reduce the voltage.

flauta_mega.ino uses "Servo.h" and works in any Arduino board. However, the board will need at least 8 PWM pins to control all the servos. By adding a Bluetooth module to the board you could control the robot with your phone using the flauta_esp.ino code.

## MIDI format

A file that has the .MID or .MIDI file extension is a Musical Instrument Digital Interface (MID) file. It is different from ordinary audio files like WAV or MP3 in that it does not carry the actual audio content; therefore, it is quite smaller in size. The content includes the notes played, their time, duration, and the desired volume for each note.

The MID file essentially consists of information that explains how the sound should be heard when paired with the playback device or loaded into specific software that interprets audio data. This makes it an ideal tool for sharing music data between compatible applications and over a low-bandwidth connection. The smaller size allows for easy storage for which even floppy disks can be used.

# FUTURE PERSPECTIVES
One of the best things about this project is its expandability. The robot could be easily improved by using better materials, servos, and of course, a better recorder. Based on the Bluetooth code we have implemented we could create a custom Android / iOS app that would allow the user to upload their favorite songs to the robot and play them right away. Moreover, some LEDs and a screen could be added to serve as a reference for the user. The LEDs would be synchronized with the tempo of the song, so the user had a visual metronome as a support. The screen would show the list of notes to play, so the user can anticipate the following notes. In addition, the robot could be easily made portable by adding an external battery.

# CONCLUSION 
This project turned out to be more ambitious than we had anticipated. Although the results are far from perfect, we have learned a lot about design and engineering. Also, we had a ton of fun making our ideas come to life. We were able to overcome the problems we encountered during development and improve from our mistakes. 

We think this is a truly fun and original project. The idea of making a robot do something so human and creative as playing an instrument has captivated us since the first moment we thought of it. We invite everyone to continue this project and improve it as you consider. Feel free to use all the available resources, do some engineering for yourself, and have fun! 


# VIDEO

https://github.com/Fasero11/Mecatronica-Proyecto/assets/86266311/0cd520cb-365a-4fa7-b393-0a77626eb955

https://github.com/Fasero11/Mecatronica-Proyecto/assets/86266311/16bf21fb-6f18-45e9-be2a-c1d1e34919c6

https://github.com/Fasero11/Mecatronica-Proyecto/assets/86266311/5a712b0f-74df-49e9-96fd-25402492cf61