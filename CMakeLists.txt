cmake_minimum_required(VERSION 3.16)
project(StudentuRezultatai VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release)
endif()

add_executable(StudentuRezultatai
    main.cpp
    studentas.cpp
    failai.cpp
    utils.cpp
    results.cpp
    ivestis.cpp
)

if(MSVC)
    target_compile_options(StudentuRezultatai PRIVATE /W4 /utf-8)
else()
    target_compile_options(StudentuRezultatai PRIVATE -Wall -Wextra)
endif()

# Instaliavimas: cmake --install <build_dir> --prefix <kelias>
install(TARGETS StudentuRezultatai RUNTIME DESTINATION bin)
install(FILES README.md DESTINATION .)

# Instaliatoriaus paketas: cpack (ZIP visose sistemose)
set(CPACK_PACKAGE_NAME "StudentuRezultatai")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_GENERATOR "ZIP")
include(CPack)
