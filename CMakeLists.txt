cmake_minimum_required(VERSION 3.10)
project(traffic_simulation VERSION 1.0 LANGUAGES CXX)

# Configuraciones de C++
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(NOT MSVC)
    add_compile_options(-Wall -Wextra)
endif()

# Buscar OpenMP
find_package(OpenMP REQUIRED)

# Buscar Threads (cross-platform, replaces hardcoded pthread)
find_package(Threads REQUIRED)

option(BUILD_GUI "Build SFML graphical interface when SFML is available" ON)

# Try to find SFML via CMake first (works on Windows with vcpkg/manual installs)
# If not found, fall back to pkg-config (for Unix systems without CMake config files)
set(HAS_SFML FALSE)
if(BUILD_GUI)
    find_package(SFML 2.5 COMPONENTS graphics window system QUIET)
    if(SFML_FOUND)
        set(HAS_SFML TRUE)
    else()
        find_package(PkgConfig QUIET)
        if(PkgConfig_FOUND)
            pkg_check_modules(SFML_PKGCONF IMPORTED_TARGET sfml-graphics sfml-window sfml-system)
            if(SFML_PKGCONF_FOUND)
                set(HAS_SFML TRUE)
            endif()
        endif()
    endif()
endif()

# Add source files from all src/* directories
file(GLOB_RECURSE SOURCES
    "src/*.cpp" "src/*/*.cpp"
)
list(FILTER SOURCES EXCLUDE REGEX "/benchmark_main\\.cpp$")
if(NOT HAS_SFML)
    list(FILTER SOURCES EXCLUDE REGEX "src/gui/.*\\.cpp$")
    message(STATUS "SFML not found or BUILD_GUI=OFF: building headless/engine-service executable without SFML GUI.")
endif()

# Include directories
set(INCLUDE_DIRS
    include
    include/city
    include/network
    include/traffic
    include/vehicle
    include/vehicles
    include/spatial
    include/parallel
    include/optimization
    include/benchmark
    include/monitoring
    include/gui
    include/common
)

# Crear el ejecutable
add_executable(traffic_simulation ${SOURCES})
target_include_directories(traffic_simulation PRIVATE ${INCLUDE_DIRS})

# Enlace DIRECTO de las librerías (sin intermediarios que inyecten -mwindows)
if(SFML_FOUND AND HAS_SFML)
    # Use imported targets from CMake find_package (SFML 2.x uses sfml-graphics style names)
    target_compile_definitions(traffic_simulation PRIVATE HAS_SFML=1)
    target_link_libraries(traffic_simulation PRIVATE
        sfml-graphics
        sfml-window
        sfml-system
        Threads::Threads
        OpenMP::OpenMP_CXX
    )
elseif(SFML_PKGCONF_FOUND AND HAS_SFML)
    # Fall back to pkg-config modules (Unix systems without CMake config files)
    target_compile_definitions(traffic_simulation PRIVATE HAS_SFML=1)
    target_link_libraries(traffic_simulation PRIVATE
        PkgConfig::SFML_PKGCONF
        Threads::Threads
        OpenMP::OpenMP_CXX
    )
else()
    target_compile_definitions(traffic_simulation PRIVATE NO_SFML=1)
    target_link_libraries(traffic_simulation PRIVATE
        Threads::Threads
        OpenMP::OpenMP_CXX
    )
endif()

# Windows-specific settings
if(MSVC)
    # Use MD runtime (DLL) and enable multi-processor compilation
    target_compile_options(traffic_simulation PRIVATE /MD /MP)
elseif(MINGW)
    # For MinGW, force console subsystem (prevents -mwindows default)
    if(HAS_SFML)
        target_link_options(traffic_simulation PRIVATE "-mconsole" "-static-libgcc" "-static-libstdc++")
    else()
        target_link_options(traffic_simulation PRIVATE "-mconsole" "-static")
    endif()
    get_filename_component(MINGW_BIN_DIR "${CMAKE_CXX_COMPILER}" DIRECTORY)
    foreach(_runtime_dll libgomp-1.dll libwinpthread-1.dll libgcc_s_seh-1.dll libdl.dll)
        if(EXISTS "${MINGW_BIN_DIR}/${_runtime_dll}")
            add_custom_command(TARGET traffic_simulation POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy_if_different
                    "${MINGW_BIN_DIR}/${_runtime_dll}"
                    "$<TARGET_FILE_DIR:traffic_simulation>/${_runtime_dll}"
            )
        endif()
    endforeach()
endif()
