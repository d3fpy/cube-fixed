# Animated Cube



## Installation


```bash
pip install customtkinter
```

## What fixed?
Removed an unreliable face visibility check using a 2D vector product 💫🌠
 
(the depth-sorted painter algorithm now correctly handles occlusions without it). 💫🌠

Fixed a duplicate pause check in CubeWithCustomTKinter.animate. 💫🌠
 
Added missing R (reset) and ESC (escape) key bindings for both versions.💫🌠 

Optimized projection and rendering loops using list comprehensions.💫🌠

Removed a stipple artifact that could overlap face colors.💫🌠

## License

[MIT](https://choosealicense.com/licenses/mit/)
