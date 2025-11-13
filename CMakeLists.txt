cmake_minimum_required(VERSION 4.2.0)
project(planning)
set(CMAKE_CXX_STANDARD 17)

# 变量和目录设置
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/bin) # Windows下设置动态库和可执行文件输出路径都设置为bin目录
# CMAKE_LIBRARY_OUTPUT_DIRECTORY  #Linux下设置动态库和可执行文件输出路径
# CMAKE_ARCHIVE_OUTPUT_DIRECTORY  #静态库输出路径,不包含可知文件输出路径

# 动态库
aux_source_directory(${PROJECT_SOURCE_DIR}/src SRC_LISTS)
add_library(common
SHARED
${SRC_LISTS}
)

target_include_directories(common 
PUBLIC
${PROJECT_SOURCE_DIR}/include
)


# set(EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/bin)
# 可执行文件
add_executable(planning_main planning_main.cpp)

target_include_directories(planning_main 
PUBLIC
${PROJECT_SOURCE_DIR}/include)

# 链接
target_link_libraries(planning_main
PUBLIC
common
)