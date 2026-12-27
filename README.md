# Personal xmake repo

## Dear ImGui on macOS

Enable the official Metal 4 renderer with a macOS 26+ SDK and an ImGui revision containing `imgui_impl_metal4.mm`. The option defaults to off and works alongside GLFW and Vulkan.

~~~lua
add_requires("imgui master", {configs = {
    glfw = true,
    vulkan = true,
    vulkan_no_proto = true,
    metal4 = true,
}})
~~~

Include `<imgui_impl_metal4.h>` for the C++ API. The package exports `IMGUI_IMPL_METAL_CPP` and leaves metal-cpp implementation macros to the application.
