# Director概述
* 单例模式
* 继承自Ref
* 子类DisplayLinkDirector

# Director主要功能及对应函数(public API)
### main Window相关
* setOpenGLView getOpenGLView getWinSize getWinSizeInPixels getVisibleSize

### Scene Management
* runWithScene pushScene popScene popToRootScene popToSceneStackLevel replaceScene getRunningScene

### 游戏生命周期
* mainLoop end pause resume drawScene isPaused stopAnimation startAnimation 

### opengl相关
* setProjection getProjection setViewport setGLDefaultValues setDefaultValues setAlphaBlending setDepthTest pushMatrix popMatrix loadIdentityMatrix loadMatrix multiplyMatrix getMatrix resetMatrixStack

### fps
* getAnimationInterval setAnimationInterval isDisplayStats setDisplayStats

### 坐标转换
* convertToGL convertToUI 

### set/get
* getTextureCache getScheduler setScheduler getActionManager setActionManager getEventDispatcher setEventDispatcher getRenderer getConsole getDeltaTime getFrameRate

### Memory Helper 
* purgeCachedData 

### 缩放因子，屏幕适配
* setContentScaleFactor getContentScaleFactor 
