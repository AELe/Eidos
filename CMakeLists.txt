cmake_minimum_required(VERSION 3.10)
project(MapVisualizer)

set(CMAKE_CXX_STANDARD 11)

# 查找依赖包
find_package(PkgConfig REQUIRED)

# 查找 Protobuf
find_package(Protobuf REQUIRED)
if(Protobuf_FOUND)
    message(STATUS "Protobuf found: ${Protobuf_VERSION}")
    message(STATUS "Protobuf include dir: ${Protobuf_INCLUDE_DIRS}")
    message(STATUS "Protobuf libraries: ${Protobuf_LIBRARIES}")
endif()

# 查找 SFML
pkg_check_modules(SFML REQUIRED sfml-graphics sfml-window sfml-system)

# 生成 protobuf 代码
set(PROTO_SRC "${CMAKE_CURRENT_SOURCE_DIR}/map.proto")
get_filename_component(PROTO_DIR ${PROTO_SRC} DIRECTORY)

# 使用 protobuf 的生成函数
protobuf_generate_cpp(PROTO_SRCS PROTO_HDRS ${PROTO_SRC})

# 创建可执行文件
add_executable(map_visualizer 
    main.cpp 
    ${PROTO_SRCS}
)

# 包含目录
target_include_directories(map_visualizer PRIVATE 
    ${CMAKE_CURRENT_BINARY_DIR}
    ${Protobuf_INCLUDE_DIRS}
    ${SFML_INCLUDE_DIRS}
)

# 链接库
target_link_libraries(map_visualizer 
    ${Protobuf_LIBRARIES}
    ${SFML_LIBRARIES}
)

# 添加编译定义（如果需要）
target_compile_definitions(map_visualizer PRIVATE 
    ${SFML_DEFINITIONS}
)