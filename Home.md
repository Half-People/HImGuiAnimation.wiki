Welcome to the HImGuiAnimation wiki!
##BaceFunction
Only two main functions need to be used in this library
`HAnimationSystem::Play` `HAnimationSystem::updata`

### 1.`HAnimationSystem::Play`
This function has communicated with the bottom layer and will automatically dispatch the queue for you (repeated triggering will ignore your trigger when playback is not completed. Of course, if you want, you can stop playback manually)
```cpp
//callback (Animation overprocessed.See AnimationPlayerCallBack comments for details) 
//MaxFrame (The largest Frame among animations)
//value (The value transferred to the callback)
//out (Animation sequence returns)
//speed (Play speed)
//FPS (Max FPS : Lift (-1) )
//IsLoop (keep looping)
HAnimationSystem::Play(PlayerCallBack::AnimationPlayerCallBack callback, size_t MaxFrame, HValue value = nullptr, HAnimationSystem::AnimationSequence** out = 0, float speed = 5, int FPS = 60, bool IsLoop = false)
```

###