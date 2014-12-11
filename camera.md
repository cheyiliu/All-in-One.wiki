# Camera
* 来自官方的资料 https://github.com/cheyiliu/All-in-One/tree/master/res/android_camera
   1. Considerations
   1. The Basics
   1. Manifest Declarations
   1. Using Existing Camera Apps
       * Image capture intent
       * Video capture intent
       * Receiving camera intent result
   1. Building a Camera App
       * Detecting camera hardware
       * Accessing cameras
       * Checking camera features
       * Creating a preview class
       * Placing preview in a layout
       * Capturing pictures
       * Capturing videos
       * Releasing the camera
   1. Saving Media Files
   1. Camera Features
       * Checking feature availability
       * Using camera features
       * Metering and focus areas
       * Face detection
       * Time lapse video



# Controlling the Camera
   1. Open the Camera Object
   1. Create the Camera Preview
   1. Modify Camera Settings
   1. Set the Preview Orientation
   1. Take a Picture
   1. Restart the Preview
   1. Stop the Preview and Release the Camera



# demo
### 调用系统自带相机拍照或录像
* https://github.com/cheyiliu/camera/tree/master/camera_photobyintent (拍照 录像)

### 调用API自己实现
* https://github.com/cheyiliu/camera/tree/master/camera_photobycamera (拍照)
* https://github.com/cheyiliu/camera/tree/master/camera_MediaRecorderDemo (录像+录音)



# ref
* http://developer.android.com/training/camera/cameradirect.html
* http://developer.android.com/guide/topics/media/camera.html 
* camera This class was deprecated in API level 21. http://developer.android.com/reference/android/hardware/Camera.html
* camera2 Added in API level 21 http://developer.android.com/reference/android/hardware/camera2/package-summary.html
* demo use exist app to take photo or video http://developer.android.com/training/camera/videobasics.html
* demo mediaRecorder 
   * http://www.cnblogs.com/plokmju/p/android_mediarecorder.html
   * http://androidcookbook.com/Recipe.seam;jsessionid=40151FCD26222877E151C3EEFB406EED?recipeId=1375&recipeFrom=ViewTOC
* demo use camera to take picture http://blog.csdn.net/yanzi1225627/article/details/33313707