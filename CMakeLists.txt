cmake_minimum_required(VERSION 3.14)
project(pcd2pgm)

set(CMAKE_CXX_STANDARD 17)

if(
  CMAKE_COMPILER_IS_GNUCXX
  OR
    CMAKE_CXX_COMPILER_ID
    MATCHES
    "Clang"
)
  add_compile_options(
    -Wall
    -Wextra
    -Wpedantic
  )
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_components REQUIRED)
find_package(PCL REQUIRED)
find_package(TBB REQUIRED)
find_package(Eigen3 REQUIRED)

# Fetch small_gicp for fast parallel downsampling
include(FetchContent)
FetchContent_Declare(
  small_gicp
  GIT_REPOSITORY https://github.com/koide3/small_gicp.git
  GIT_TAG 1d8cce8add74d28f16a9efab677dbe93490b28e4 # pinned: last verified rev (was master)
)
FetchContent_MakeAvailable(small_gicp)

# Fetch patchwork++ for fast ground segmentation
FetchContent_Declare(
  patchworkpp
  GIT_REPOSITORY https://github.com/url-kaist/patchwork-plusplus.git
  GIT_TAG 0bd588c37b6b25cdc9631b954a3eb0c08fa67ab5 # pinned: last verified rev (was master)
)
FetchContent_GetProperties(patchworkpp)
if(NOT patchworkpp_POPULATED)
  FetchContent_Populate(patchworkpp)
endif()
# patchwork++ include path
set(PATCHWORKPP_INCLUDE_DIR ${patchworkpp_SOURCE_DIR}/cpp/patchworkpp/include)

# Build patchworkpp source
add_library(patchworkpp_lib STATIC ${patchworkpp_SOURCE_DIR}/cpp/patchworkpp/src/patchworkpp.cpp)
target_include_directories(patchworkpp_lib PUBLIC ${PATCHWORKPP_INCLUDE_DIR})
target_link_libraries(patchworkpp_lib Eigen3::Eigen)

add_library(pcd2pgm SHARED src/pcd2pgm.cpp)

target_include_directories(
  pcd2pgm PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include> $<INSTALL_INTERFACE:include>
)

ament_target_dependencies(
  pcd2pgm
  rclcpp
  rclcpp_components
)

target_include_directories(pcd2pgm PUBLIC ${PCL_INCLUDE_DIRS} ${PATCHWORKPP_INCLUDE_DIR})
target_link_libraries(
  pcd2pgm
  ${PCL_LIBRARIES}
  small_gicp
  TBB::tbb
  patchworkpp_lib
)

rclcpp_components_register_node(
  pcd2pgm
  PLUGIN
  "pcd2pgm::Pcd2Pgm"
  EXECUTABLE
  pcd2pgm_node
)

install(
  TARGETS pcd2pgm pcd2pgm_node
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib/${PROJECT_NAME}
)

install(
  DIRECTORY include/
  DESTINATION include
)

install(
  DIRECTORY launch config
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
