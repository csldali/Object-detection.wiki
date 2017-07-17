# object_detection tutorial


>#####Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Video">Video</a>
3. <a href="#Quickstart">Quickstart</a>
4. <a href="#Structure">Structure</a>
5. <a href="#FAQ">FAQ</a>

<br /><br /><br />

<a name="Summary"></a>
### Summary
　　　Ｉ use linemod alogrithm to detect object , it is very easy! 

<a name="Video"></a>
### Video
<br /><br /><br />  

<a name="Quickstart"></a>
### Quickstart
<br /><br /><br />

#### ---------first-----
   github Object-detection repository.
<br /><br /><br />


#### ---------second-----
   if you install ros by sudo apt-get install ros-indigo-desktop-full, it will be easily .  
       
	catkin_make object_recognition_render
        catkin_make linemod_pose_estimation (you need install "opencv candidate" dependence)



#### ----------third------
    install openni2 package (we use ASUS xtion)
    if you meet ERROR:Failed to open the USB device! you need to go to /lib/udev/rules.d/40-libopenni2-0.rules file,and add the following to a file:
SUBSYSTEM=="usb", ATTR{idProduct}=="0609", ATTR{idVendor}=="1d27", MODE:="0666", OWNER:="root", GROUP:="video"



#### ----------finally------
    operation!!!
    
         roslaunch openni2_launch openni2.launch depth_registration:=true
         roslaunch linemod_pose_estimation linemod_carmine_detect_node "/home/usename/youworkspace/src/linemod_pose_est/config/data/boxNew_longDistance_linemod_xtion_templates.yml" "/home/usename/youworkspace/src/linemod_pose_est/config/data/boxNew_longDistance_linemod_xtion_renderer_params.yml" "/home/usename/youworkspace/src/linemod_pose_est/config/stl/boxNew.stl" 92 35 1e-5 0.02 0.05 20 10 4
         rostopic echo /object_pose  (you can get object pose w.r.t camera frame)	


Note:: "boxNew_longDistance_linemod_xtion_templates.yml" and "/home/usename/youworkspace/src/linemod_pose_est/config/data/boxNew_longDistance_linemod_xtion_renderer_params.yml" means trained template ,
       this is box template , if you want to get other template , you can use renderer.cpp to train new template , but you need to change some argument in renderer.cpp .
<br /><br /><br />

<a name="Structure"></a>
### Structure
     First you need to open xtion , sencond you need operate linemod_pose_estimation ,finally
you will receive object pose topic w.r.t robot base .
<br /><br /><br />

<a name="FAQ"></a>
### FAQ
     If you have any question, please send email to 2324636303@qq.com .





