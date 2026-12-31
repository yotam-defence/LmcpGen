cmake_minimum_required(VERSION 3.0)
project(LMCP)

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

# minimum standard only, so a parent project can select a newer one
target_compile_features( ${LIB} PUBLIC cxx_std_11 )

target_include_directories( ${LIB}
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}"
)

install(TARGETS ${LIB} DESTINATION lib)
