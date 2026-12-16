file(GLOB HEADER_FILES CONFIGURE_DEPENDS "*.hpp")
file(GLOB SOURCE_FILES CONFIGURE_DEPENDS "*.cpp")

add_library(Pex STATIC ${HEADER_FILES} ${SOURCE_FILES})
# Sources include headers as "Pex/Foo.hpp" and "Champollion/CaselessCompare.h",
# so the repository root must be on the include path.
target_include_directories(Pex PUBLIC ${PROJECT_SOURCE_DIR} ${CMAKE_CURRENT_SOURCE_DIR})

auto_source_group("Pex" ${CMAKE_CURRENT_SOURCE_DIR} ${HEADER_FILES} ${SOURCE_FILES})
