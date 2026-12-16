file(GLOB HEADER_FILES CONFIGURE_DEPENDS "*.hpp")
file(GLOB SOURCE_FILES CONFIGURE_DEPENDS "*.cpp")
file(GLOB NODE_HEADER_FILES CONFIGURE_DEPENDS "Node/*.hpp")
file(GLOB NODE_SOURCE_FILES CONFIGURE_DEPENDS "Node/*.cpp")

add_library(Decompiler STATIC ${HEADER_FILES} ${SOURCE_FILES} ${NODE_HEADER_FILES} ${NODE_SOURCE_FILES})
target_include_directories(Decompiler PUBLIC ${PROJECT_SOURCE_DIR} ${CMAKE_CURRENT_SOURCE_DIR})
# Decompiler headers include Pex headers.
target_link_libraries(Decompiler PUBLIC Pex)

auto_source_group("Decompiler" ${CMAKE_CURRENT_SOURCE_DIR} ${HEADER_FILES} ${SOURCE_FILES} ${NODE_HEADER_FILES} ${NODE_SOURCE_FILES})
