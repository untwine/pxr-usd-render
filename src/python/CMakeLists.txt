add_library(pyUsdRender SHARED
    module.cpp
    wrapPass.cpp
    wrapProduct.cpp
    wrapSettings.cpp
    wrapSettingsBase.cpp
    wrapTokens.cpp
    wrapVar.cpp
)

set_target_properties(pyUsdRender
    PROPERTIES
        PREFIX ""
        OUTPUT_NAME _usdRender
        RUNTIME_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdRender"
        LIBRARY_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdRender"
        ARCHIVE_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdRender"
        POSITION_INDEPENDENT_CODE ON
)

target_include_directories(pyUsdRender
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(pyUsdRender
    PUBLIC
        usdRender
        pxr::boost-python
)

if(NOT WIN32)
    set(_rpath_prefix "$ORIGIN")
    if(APPLE)
        set(_rpath_prefix "@loader_path")
    endif()

    if(SKBUILD)
        set(_pyUsdRender_rpath "${_rpath_prefix}/../.libs")
    else()
        file(RELATIVE_PATH _pyUsdRender_libdir_rel
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdRender"
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}"
        )
        set(_pyUsdRender_rpath "${_rpath_prefix}/${_pyUsdRender_libdir_rel}")
    endif()

    set_target_properties(pyUsdRender PROPERTIES INSTALL_RPATH "${_pyUsdRender_rpath}")
    if(NOT SKBUILD)
        set_target_properties(pyUsdRender PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
    endif()
endif()

if(WIN32)
    set_target_properties(pyUsdRender PROPERTIES SUFFIX ".pyd")
elseif(APPLE)
    set_target_properties(pyUsdRender PROPERTIES SUFFIX ".so")
endif()

if(MSVC)
    target_compile_options(pyUsdRender PRIVATE /bigobj)
endif()

target_compile_definitions(
    pyUsdRender
    PRIVATE
        BOOST_BIND_GLOBAL_PLACEHOLDERS
        BOOST_PYTHON_NO_PY_SIGNATURES
        MFB_PACKAGE_MODULE=UsdRender
        MFB_PACKAGE_NAME=usdRender
        MFB_ALT_PACKAGE_NAME=usdRender
)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:pyUsdRender>/__init__.py"
    INPUT "__init__.py"
)

install(
    TARGETS pyUsdRender EXPORT ${PROJECT_NAME}
    LIBRARY DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdRender
    RUNTIME DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdRender
)
install(
    FILES __init__.py
    DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdRender
)
