cmake_minimum_required(VERSION 3.8.2 FATAL_ERROR)

if (POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW)
endif()

project(build-extern
    LANGUAGES NONE
)

include(ExternalProject)

function(DownloadProject _name)
    cmake_parse_arguments(_arg "" "URL;URL_MD5" "" ${ARGN})

    if (NOT DEFINED _arg_URL)
        message(FATAL_ERROR "Error: No 'URL' argument given.")
    endif()
    if (NOT DEFINED _arg_URL_MD5)
        message(FATAL_ERROR "Error: No 'URL_MD5' argument given.")
    endif()

    ExternalProject_Add(${_name}
        URL          "${_arg_URL}"
        URL_MD5      "${_arg_URL_MD5}"
        LOG_DOWNLOAD TRUE

        STEP_TARGETS patch

        CONFIGURE_COMMAND ""
        BUILD_COMMAND ""
        INSTALL_COMMAND ""

        ${_arg_UNPARSED_ARGUMENTS}
    )

    string(TOUPPER "${_name}" _upper_name)
    ExternalProject_Get_Property(${_name} SOURCE_DIR)
    set(${_upper_name}_SOURCE_DIR "${SOURCE_DIR}" PARENT_SCOPE)
endfunction()

function(BuildProject _name)
    cmake_parse_arguments(_arg "" "BUILD_TYPE" "" ${ARGN})
    if (NOT DEFINED _arg_BUILD_TYPE)
        message(FATAL_ERROR "Error: No 'BUILD_TYPE' argument given.")
    endif()

    string(TOLOWER "${_arg_BUILD_TYPE}" _lower_build_type)
    string(TOUPPER "${_name}" _upper_name)

    ExternalProject_Add(${_name}-${_lower_build_type}
        DOWNLOAD_COMMAND ""
        SOURCE_DIR ${${_upper_name}_SOURCE_DIR}

        INSTALL_DIR "${CMAKE_INSTALL_PREFIX}"
        CMAKE_CACHE_ARGS "-DCMAKE_INSTALL_PREFIX:PATH=<INSTALL_DIR>"
            "-DCMAKE_BUILD_TYPE:STRING=${_arg_BUILD_TYPE}"
            "-DCMAKE_FIND_ROOT_PATH:PATH=<INSTALL_DIR>"

        STEP_TARGETS install

        LOG_CONFIGURE TRUE
        LOG_BUILD TRUE
        LOG_INSTALL TRUE

        ${_arg_UNPARSED_ARGUMENTS}
    )

    ExternalProject_Add_StepDependencies(${_name}-${_lower_build_type}
         configure ${_name}-patch
    )
endfunction()

# Download.
DownloadProject(libsdl
    URL     "https://github.com/libsdl-org/SDL/releases/download/release-2.30.2/SDL2-2.30.2.zip"
    URL_MD5 "871df8aa224f1ba462837e99b26da133"
)

DownloadProject(glew
    URL     "https://github.com/nigels-com/glew/releases/download/glew-2.3.1/glew-2.3.1.zip"
    URL_MD5 "b3cfe0ea0747e523daf15d39462e53c0"
    PATCH_COMMAND ${CMAKE_COMMAND} -P
        "${CMAKE_CURRENT_SOURCE_DIR}/glew/patch.cmake"
)

DownloadProject(imgui
    URL     "https://github.com/ocornut/imgui/archive/refs/tags/v1.90.5.zip"
    URL_MD5 "2c422ba219f18f25e23ce66ce7eaba2d"

    PATCH_COMMAND ${CMAKE_COMMAND} -E copy
        "${CMAKE_CURRENT_SOURCE_DIR}/imgui/imgui.cmake" <SOURCE_DIR>/CMakeLists.txt
    COMMAND ${CMAKE_COMMAND} -E copy
        "${CMAKE_CURRENT_SOURCE_DIR}/imgui/Config.cmake.in" <SOURCE_DIR>
)

DownloadProject(eigen
    URL     "https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.zip"
    URL_MD5 "a83cb9a2cbba2dd52c137ac62d33d847"
)

DownloadProject(glviz
    URL     "https://github.com/sebastianlipponer/glviz/archive/refs/tags/1.1.zip"
    URL_MD5 "3120b700c267d5e2622931c900f1be37"
)

# Build.
BuildProject(eigen BUILD_TYPE Release)  # Eigen is a header only library.

foreach(_build_type IN ITEMS Debug Release)
    string(TOLOWER "${_build_type}" _lower_build_type)

    BuildProject(libsdl
        BUILD_TYPE ${_build_type}
        CMAKE_CACHE_ARGS "-DSDL_STATIC:BOOL=ON" "-DSDL_SHARED:BOOL=OFF"
                         "-DSDL_AUDIO:BOOL=OFF" "-DDIRECTX:BOOL=OFF"
                         "-DRENDER_D3D:BOOL=OFF")

    BuildProject(glew
        BUILD_TYPE ${_build_type}
        SOURCE_SUBDIR "build/cmake"
        CMAKE_CACHE_ARGS "-DBUILD_SHARED_LIBS:BOOL=OFF")

    BuildProject(imgui
        BUILD_TYPE ${_build_type}
    )
    ExternalProject_Add_StepDependencies(imgui-${_lower_build_type}
        configure libsdl-${_lower_build_type}-install
                  glew-${_lower_build_type}-install
    )

    BuildProject(glviz
        BUILD_TYPE ${_build_type}
        CMAKE_CACHE_ARGS "-DBUILD_EXAMPLE:BOOL=OFF"
    )
    ExternalProject_Add_StepDependencies(glviz-${_lower_build_type}
        configure libsdl-${_lower_build_type}-install
                  glew-${_lower_build_type}-install
                  imgui-${_lower_build_type}-install
                  eigen-release-install
    )

    unset(_lower_build_type)
endforeach()

# The install step of 'debug' and 'release' projects cannot be executed
# in parallel since they write common files.
foreach(_name IN ITEMS libsdl glew imgui glviz)
    ExternalProject_Add_StepDependencies(${_name}-release
         install ${_name}-debug-install
    )
endforeach()
