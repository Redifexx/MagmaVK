cmake_minimum_required(VERSION 3.22)
project(MagmaVK LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Locate Vulkan (via LunarG SDK) and Homebrew packages
find_package(Vulkan REQUIRED)
find_package(glfw3 REQUIRED)
find_package(glm REQUIRED)

add_executable(${PROJECT_NAME} src/main.cpp)

# Link Vulkan, GLFW, and GLM
target_link_libraries(${PROJECT_NAME} PRIVATE
    Vulkan::Vulkan
    glfw
    glm::glm
)

# Required on macOS if you include MoltenVK headers directly
if(APPLE)
    # Extract the directory containing vulkan.framework (e.g., ~/VulkanSDK/<ver>/macOS/lib)
    get_filename_component(VULKAN_LIB_DIR "${Vulkan_LIBRARIES}" DIRECTORY)
    
    set_target_properties(${PROJECT_NAME} PROPERTIES
        BUILD_RPATH "${VULKAN_LIB_DIR}"
        INSTALL_RPATH "${VULKAN_LIB_DIR}"
    )
    target_include_directories(${PROJECT_NAME} PRIVATE ${Vulkan_INCLUDE_DIRS})
endif()
