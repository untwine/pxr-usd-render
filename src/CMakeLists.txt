configure_file(
    pxr/usdRender/pxr.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdRender/pxr.h
    @ONLY
)

add_library(usdRender
    pxr/usdRender/pass.cpp
    pxr/usdRender/product.cpp
    pxr/usdRender/settings.cpp
    pxr/usdRender/settingsBase.cpp
    pxr/usdRender/spec.cpp
    pxr/usdRender/tokens.cpp
    pxr/usdRender/var.cpp
)

target_include_directories(usdRender
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Compile features can only raise the effective standard, so this can't be
# undercut by a toolchain file that pre-sets CMAKE_CXX_STANDARD lower.
target_compile_features(usdRender PUBLIC cxx_std_17)

target_link_libraries(usdRender
    PUBLIC
        pxr::gf
        pxr::tf
        pxr::usd
        pxr::usdGeom
        pxr::usdShade
)

if(SKBUILD AND APPLE)
    set_target_properties(usdRender PROPERTIES INSTALL_RPATH "@loader_path")
elseif(SKBUILD AND NOT WIN32)
    set_target_properties(usdRender PROPERTIES INSTALL_RPATH "$ORIGIN")
elseif(NOT WIN32)
    set_target_properties(usdRender PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

if(BUILD_PYTHON_BINDINGS)
    target_sources(usdRender
        PRIVATE
            pxr/usdRender/moduleDeps.cpp
    )

    target_link_libraries(usdRender
        PUBLIC
            pxr::boost-python
    )

    add_subdirectory(python)
endif()

if (ENABLE_PRECOMPILED_HEADERS)
    target_precompile_headers(usdRender
        PRIVATE
            pxr/usdRender/pch.h
    )
endif()

if(MSVC)
    target_compile_options(usdRender PRIVATE /bigobj)
endif()

set_target_properties(usdRender
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
        OUTPUT_NAME "PxrUsdRender"
)

target_compile_definitions(usdRender
    PRIVATE
        USDRENDER_EXPORTS=1
        MFB_PACKAGE_MODULE=UsdRender
        MFB_PACKAGE_NAME=usdRender
        MFB_ALT_PACKAGE_NAME=usdRender
)

if(SKBUILD)
    set(_lib_prefix "../../.libs/")
    set(_build_dir "../pluginfo/usdRender/resources")
else()
    set(_lib_prefix "../../")
    set(_build_dir "usd/usdRender/resources")
endif()

set(PLUG_INFO_LIBRARY_PATH "${_lib_prefix}$<TARGET_FILE_NAME:usdRender>")
configure_file(pxr/usdRender/plugInfo.json plugInfo.json @ONLY)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:usdRender>/usd/usdRender/resources/plugInfo_$<CONFIG>.json"
    INPUT "${CMAKE_CURRENT_BINARY_DIR}/plugInfo.json"
)

# The schema registry reads generatedSchema.usda next to plugInfo.json.
add_custom_command(TARGET usdRender POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/pxr/usdRender/generatedSchema.usda"
        "$<TARGET_FILE_DIR:usdRender>/usd/usdRender/resources/generatedSchema.usda"
)

install(
    FILES "$<TARGET_FILE_DIR:usdRender>/usd/usdRender/resources/plugInfo_$<CONFIG>.json"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
    RENAME plugInfo.json
)

install(
    FILES pxr/usdRender/generatedSchema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
)

install(
    FILES pxr/usdRender/schema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}/usdRender"
)

target_sources(usdRender
    PUBLIC
        FILE_SET public_headers
        TYPE HEADERS
        BASE_DIRS
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdRender/pxr.h
            pxr/usdRender/api.h
            pxr/usdRender/pass.h
            pxr/usdRender/product.h
            pxr/usdRender/settings.h
            pxr/usdRender/settingsBase.h
            pxr/usdRender/spec.h
            pxr/usdRender/tokens.h
            pxr/usdRender/var.h
)

install(
    TARGETS usdRender EXPORT ${PROJECT_NAME}
    FILE_SET public_headers
    RUNTIME DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(EXPORT ${PROJECT_NAME}
    FILE pxr-usd-render-targets.cmake
    NAMESPACE pxr::
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-usd-render
)
