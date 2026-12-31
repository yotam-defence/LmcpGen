cmake_minimum_required(VERSION 3.12)
project(LMCP)

# default to C++20 for standalone builds; a parent project may predefine a different standard
if (NOT DEFINED CMAKE_CXX_STANDARD)
    set(CMAKE_CXX_STANDARD 20)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_EXTENSIONS OFF)
endif()

set(LIB lmcp)
add_library( ${LIB} STATIC
    avtas/lmcp/ByteBuffer.cpp
    avtas/lmcp/Factory.cpp
    avtas/lmcp/NodeUtil.cpp
    avtas/lmcp/Node.cpp
    avtas/lmcp/XMLParser.cpp
    -<cmake_source_list>-)

if (WIN32)
    target_compile_definitions( ${LIB}
        PUBLIC  "WIN32"
    )
else()
    target_compile_definitions( ${LIB}
        PUBLIC  "LINUX"
    )
endif()

# minimum standard only; CMAKE_CXX_STANDARD selects the actual one
target_compile_features( ${LIB} PUBLIC cxx_std_11 )

target_include_directories( ${LIB}
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}"
)

install(TARGETS ${LIB} DESTINATION lib)
