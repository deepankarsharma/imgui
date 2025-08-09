project('imgui', 'cpp',
  version : '1.91.6-docking',
  license : 'MIT',
  default_options : ['cpp_std=c++11'])

inc = include_directories('.')
inc_backend = include_directories('backends')

imgui_sources = files(
  'imgui.cpp',
  'imgui_demo.cpp',
  'imgui_draw.cpp',
  'imgui_tables.cpp',
  'imgui_widgets.cpp',
)

# Basic ImGui library
imgui_lib = static_library('imgui',
  imgui_sources,
  include_directories : inc,
  install : false
)

# Create dependency object for other projects to use
imgui_dep = declare_dependency(
  link_with : imgui_lib,
  include_directories : [inc, inc_backend]
)

# SDL3+Vulkan backend variant (for VulkStudio client)
# Check for SDL3 dependency
sdl3_dep = dependency('sdl3', required: false)
vulkan_dep = dependency('vulkan', required: false)

if sdl3_dep.found() and vulkan_dep.found()
  imgui_sdl3_vulkan_sources = imgui_sources + files(
    'backends/imgui_impl_sdl3.cpp',
    'backends/imgui_impl_vulkan.cpp'
  )
  
  imgui_sdl3_vulkan_lib = static_library('imgui_sdl3_vulkan',
    imgui_sdl3_vulkan_sources,
    include_directories : [inc, inc_backend],
    dependencies : [sdl3_dep, vulkan_dep],
    install : false
  )
  
  imgui_sdl3_vulkan_dep = declare_dependency(
    link_with : imgui_sdl3_vulkan_lib,
    include_directories : [inc, inc_backend],
    dependencies : [sdl3_dep, vulkan_dep]
  )
else
  # Fallback if SDL3/Vulkan not found
  imgui_sdl3_vulkan_dep = declare_dependency(
    link_with : imgui_lib,
    include_directories : [inc, inc_backend]
  )
endif