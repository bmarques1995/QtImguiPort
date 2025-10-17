# CMakeList.txt: projeto de CMake para QtSample, incluir origem e definir
# lógica específica a um projeto aqui.
#

# Adicione a origem ao executável deste projeto.
cmake_minimum_required(VERSION 3.22)

set(TARGET_NAME QtSample)

trace_dependency(NAME Qt6 COMPONENTS Core Widgets Gui Network INSTALL_SCRIPT "${PROJECT_SOURCE_DIR}/installers/qtbase.py" LIMIT_SEARCH_PATHS)
trace_dependency(NAME Qt6 COMPONENTS Svg INSTALL_SCRIPT "${PROJECT_SOURCE_DIR}/installers/qtsvg.py" LIMIT_SEARCH_PATHS)
trace_dependency(NAME Qt6 COMPONENTS HttpServer INSTALL_SCRIPT "${PROJECT_SOURCE_DIR}/installers/qthttpserver.py" LIMIT_SEARCH_PATHS)

if (CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR CMAKE_SYSTEM_NAME STREQUAL "Linux")
	trace_dependency(NAME Qt6 COMPONENTS WaylandClient INSTALL_SCRIPT "${PROJECT_SOURCE_DIR}/installers/qtwayland.py" LIMIT_SEARCH_PATHS)
endif()


set(IMGUI_BASE_SOURCES ${PROJECT_SOURCE_DIR}/imgui_qt/imgui.cpp
					   ${PROJECT_SOURCE_DIR}/imgui_qt/imgui_draw.cpp
					   ${PROJECT_SOURCE_DIR}/imgui_qt/imgui_demo.cpp
					   ${PROJECT_SOURCE_DIR}/imgui_qt/imgui_tables.cpp
					   ${PROJECT_SOURCE_DIR}/imgui_qt/imgui_widgets.cpp 
					   ${PROJECT_SOURCE_DIR}/imgui_qt/backends/imgui_impl_qt.cpp
					   ${PROJECT_SOURCE_DIR}/imgui_qt/backends/imgui_impl_dx11.cpp)

file(GLOB_RECURSE SAMPLE_HDRS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} "src/*.hpp")
file(GLOB_RECURSE SAMPLE_SRCS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} "src/*.cpp")

add_executable(${TARGET_NAME} ${SAMPLE_HDRS} ${SAMPLE_SRCS} ${IMGUI_BASE_SOURCES})
target_link_libraries(${TARGET_NAME} PUBLIC Qt6::Core Qt6::Widgets Qt6::Gui)
if(WIN32)
target_link_libraries(${TARGET_NAME} PUBLIC d3d11 dxgi dxguid)
endif()
target_include_directories(${TARGET_NAME} PUBLIC
	$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/Editor>
	$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/imgui_qt>
	$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/imgui_qt/backends>
	$<INSTALL_INTERFACE:./>
	PRIVATE
	$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/pch>
)

if(WIN32)
	target_compile_definitions(${TARGET_NAME} PUBLIC APP_USES_WINDOWS WIN32_LEAN_AND_MEAN)
elseif (CMAKE_SYSTEM_NAME STREQUAL "Linux")
	target_compile_definitions(${TARGET_NAME} PUBLIC APP_USES_LINUX)
endif()

if(BUILD_AS_WINDOWED_APP)
	set_target_properties(${TARGET_NAME} PROPERTIES WIN32_EXECUTABLE TRUE)
endif()

if(CMAKE_BUILD_TYPE STREQUAL "Release" OR BUILD_AS_WINDOWED_APP)
	target_compile_definitions(${TARGET_NAME} PUBLIC SAMPLE_WINDOWED)
endif()

set_cxx_project_standards(${TARGET_NAME} 20 FALSE)

# TODO: Adicione testes e instale destinos, se necessário.
