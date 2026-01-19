How to make a wallpaper to fit the screen, by capturing the screen

<img width="320" height="240" alt="Capture" src="https://github.com/user-attachments/assets/521f8a5e-e09e-4b7c-b11c-85e37981dece" />

Crop Garuda area

<img width="320" height="124" alt="Crop" src="https://github.com/user-attachments/assets/cf26ab92-b305-4cff-9cc5-9a429ad2c69b" />

You get the right resolution, you can enlarge it proportionally or leave it as it is, then replace the image with the one you want.

<img width="320" height="124" alt="hasil" src="https://github.com/user-attachments/assets/9511c464-0495-47d1-a802-93c7b587350c" />

Then save it to root sdcard `/sdcard/bg.jpg`, this will be global wallpaper.    
or you can use Theme name `/sdcard/Analog.jpg`, so it will only for that theme

## Capture screen Command
Adb
```bash
adb exec-out screencap -p > screenshot.png
```
scrcpy
```bash
scrcpy --capture screenshot.png
```
