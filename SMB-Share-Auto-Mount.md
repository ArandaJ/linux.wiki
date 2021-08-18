 - Create directory to mount share to
````dash
mkdir /media
````
 - Give directory full R/W access
````dash
chmod +777 /media
````
 - Edit auto-mount file
````dash
//10.0.0.111/media /media cifs username=<login>,password=<password> 0 0
````
 - Run automount
````dash
sudo mount -o
````