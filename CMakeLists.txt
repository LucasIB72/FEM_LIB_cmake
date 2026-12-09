cmake_minimum_required(VERSION 3.20)
project(fem_lib C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# --- Fontes ---------------------------------------------------------------
file(GLOB FEM_SOURCES ${CMAKE_SOURCE_DIR}/src/*.c)

add_executable(fem_lib ${FEM_SOURCES})
target_include_directories(fem_lib PRIVATE ${CMAKE_SOURCE_DIR}/include)

# Raiz do projeto disponivel no codigo (usada para localizar a malha de teste)
target_compile_definitions(fem_lib PRIVATE FEM_SOURCE_DIR="${CMAKE_SOURCE_DIR}")

# --- Intel MKL (mkl_rt, camada de threading sequential) --------------------
# A MKL no Windows so distribui .lib no formato MS COFF (compativel com
# MSVC). O GCC/MinGW nao le esse formato, entao geramos uma import library
# propria (.a) a partir da mkl_rt.2.dll usando gendef + dlltool, que fazem
# parte da toolchain MinGW-w64.
set(MKL_ROOT "C:/Program Files (x86)/Intel/oneAPI/mkl/latest" CACHE PATH "Intel oneAPI MKL root")
set(MKL_INCLUDE_DIR "${MKL_ROOT}/include")
set(MKL_BIN_DIR "${MKL_ROOT}/bin")
set(MKL_RUNTIME_DLL "${MKL_BIN_DIR}/mkl_rt.2.dll")
set(MKL_IMPORT_LIB "${CMAKE_BINARY_DIR}/mkl_import/libmkl_rt.a")

find_program(GENDEF_EXECUTABLE gendef HINTS "C:/msys64/ucrt64/bin")
find_program(DLLTOOL_EXECUTABLE dlltool HINTS "C:/msys64/ucrt64/bin")

if(NOT GENDEF_EXECUTABLE OR NOT DLLTOOL_EXECUTABLE)
    message(FATAL_ERROR "gendef/dlltool nao encontrados. Instale via MSYS2 (pacote mingw-w64-ucrt-x86_64-toolchain).")
endif()

if(NOT EXISTS ${MKL_RUNTIME_DLL})
    message(FATAL_ERROR "mkl_rt.2.dll nao encontrada em ${MKL_BIN_DIR}. Ajuste MKL_ROOT.")
endif()

if(NOT EXISTS ${MKL_IMPORT_LIB})
    message(STATUS "Gerando import library MinGW para a MKL a partir de ${MKL_RUNTIME_DLL}")
    file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/mkl_import)
    execute_process(
        COMMAND ${GENDEF_EXECUTABLE} - ${MKL_RUNTIME_DLL}
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR}/mkl_import
        OUTPUT_FILE ${CMAKE_BINARY_DIR}/mkl_import/mkl_rt.def
        RESULT_VARIABLE GENDEF_RESULT
    )
    if(NOT GENDEF_RESULT EQUAL 0)
        message(FATAL_ERROR "Falha ao rodar gendef sobre mkl_rt.2.dll")
    endif()
    execute_process(
        COMMAND ${DLLTOOL_EXECUTABLE} -d ${CMAKE_BINARY_DIR}/mkl_import/mkl_rt.def
                -l ${MKL_IMPORT_LIB} -D ${MKL_RUNTIME_DLL}
        RESULT_VARIABLE DLLTOOL_RESULT
    )
    if(NOT DLLTOOL_RESULT EQUAL 0)
        message(FATAL_ERROR "Falha ao rodar dlltool para gerar ${MKL_IMPORT_LIB}")
    endif()
endif()

target_include_directories(fem_lib PRIVATE ${MKL_INCLUDE_DIR})
target_link_libraries(fem_lib PRIVATE ${MKL_IMPORT_LIB})

# --- Copia das DLLs de runtime da MKL (camada sequential, sem libiomp5) ----
set(MKL_RUNTIME_DLLS
    mkl_rt.2.dll
    mkl_core.2.dll
    mkl_sequential.2.dll
    mkl_def.2.dll
    mkl_avx2.2.dll
    mkl_avx512.2.dll
    mkl_mc3.2.dll
)

foreach(dll ${MKL_RUNTIME_DLLS})
    add_custom_command(TARGET fem_lib POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
                "${MKL_BIN_DIR}/${dll}" "$<TARGET_FILE_DIR:fem_lib>"
    )
endforeach()
