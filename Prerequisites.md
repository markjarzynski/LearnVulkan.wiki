Prerequisites
=============

Linux
-----

### Arch Linux

1. Install the Vulkan Installable Client Driver (ICD) Loader and the Vulkan Headers
    ```
    pacman -S vulkan-icd-loader vulkan-headers
    ```
2. Install the correct Vulkan driver for your GPU:
    ```
    pacman -S vulkan-intel # Intel
    pacman -S nvidia-utils # Nvidia
    pacman -S amdvlk       # AMD
    ```
3. You can stop here and use the included GLFW and GLM:
    ```
    git submodule init
    git submodule update
    ```
    or install the GLM and GLFW packages into your system:
    ```
    pacman -S glfw-wayland # Wayland
    pacman -S glfw-x11     # X11
    
    pacman -S glm
    ```

Windows
-------

1. Download and install the Vulkan SDK from https://www.lunarg.com/vulkan-sdk/
2. After cloning this repo, to use the included GLFW and GLM:
    ```
    git submodule init
    git submodule update
    ```

macOS
-----

1. Download and install the Vulkan SDK from https://www.lunarg.com/vulkan-sdk/
2. You can stop here and use the included GLFW and GLM:
    ```
    git submodule init
    git submodule update
    ```
    or install the GLM and GLFW packages into your system with [homebrew](https://brew.sh/):
    ```
    brew install glfw glm
    ```