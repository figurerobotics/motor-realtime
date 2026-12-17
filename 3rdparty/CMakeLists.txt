if(BUILD_MOTOR_UTIL)
    add_library(cli11 INTERFACE)
    install(FILES ${PROJECT_SOURCE_DIR}/3rdparty/cli11/LICENSE/LICENSE-CLI11 DESTINATION 
        ${CMAKE_INSTALL_DATADIR}/${CMAKE_PROJECT_NAME}/LICENSE)
    target_include_directories(cli11 SYSTEM INTERFACE ${PROJECT_SOURCE_DIR}/3rdparty/cli11)

    add_library(json INTERFACE)
    install(FILES ${PROJECT_SOURCE_DIR}/3rdparty/json/LICENSE/LICENSE-json DESTINATION 
        ${CMAKE_INSTALL_DATADIR}/${CMAKE_PROJECT_NAME}/LICENSE)
    target_include_directories(json SYSTEM INTERFACE ${PROJECT_SOURCE_DIR}/3rdparty/json)
endif()

if(BUILD_PYTHON_API)
    # Two pybind11: the current one, and for systems it has left behind the last that
    # supports them. pybind11 3 needs CMake 3.15 and Python 3.9, which Ubuntu 18.04 and 20.04
    # and Debian buster do not have, while 2.11 does not know Python 3.13 and later
    # officially. The Python is the one the module is built for: the interpreter given to
    # the build (Python_EXECUTABLE and its older spellings), else python3.
    # (Not in PYBIND11_PYTHON_VERSION, which is pybind11's own: set, it asks for that
    # version of Python.)
    set(PYBIND11_DIR pybind11)
    if(CMAKE_VERSION VERSION_LESS 3.15)
        set(PYBIND11_DIR pybind11-legacy)
        set(PYBIND11_WHY "CMake ${CMAKE_VERSION}")
    else()
        set(MOTOR_PYTHON "python3")
        foreach(given Python_EXECUTABLE Python3_EXECUTABLE PYTHON_EXECUTABLE)
            if(${given})
                set(MOTOR_PYTHON "${${given}}")
                break()
            endif()
        endforeach()
        execute_process(
            COMMAND ${MOTOR_PYTHON} -c "import sys; print('%d.%d' % sys.version_info[:2])"
            OUTPUT_VARIABLE MOTOR_PYTHON_VERSION OUTPUT_STRIP_TRAILING_WHITESPACE ERROR_QUIET)
        if(MOTOR_PYTHON_VERSION AND MOTOR_PYTHON_VERSION VERSION_LESS 3.9)
            set(PYBIND11_DIR pybind11-legacy)
            set(PYBIND11_WHY "Python ${MOTOR_PYTHON_VERSION}")
        endif()
        # pybind11 finds the Python with CMake's FindPython: pybind11 3 warns unless it
        # is told how, and a build by pip (pyproject.toml) gives its Python that way.
        # FindPython takes Python_EXECUTABLE only, and without one the newest Python of
        # the system, which need not be the one that chose the pybind11 above: so it is
        # given that one.
        if(NOT DEFINED PYBIND11_FINDPYTHON)
            set(PYBIND11_FINDPYTHON ON)
        endif()
        if(PYBIND11_FINDPYTHON AND NOT Python_EXECUTABLE)
            find_program(MOTOR_PYTHON_PROGRAM NAMES "${MOTOR_PYTHON}")
            if(MOTOR_PYTHON_PROGRAM)
                set(Python_EXECUTABLE "${MOTOR_PYTHON_PROGRAM}")
            endif()
        endif()
    endif()
    if(PYBIND11_WHY)
        message(STATUS "Python module: built with ${PYBIND11_DIR}, for ${PYBIND11_WHY}")
    endif()
    add_subdirectory(${PYBIND11_DIR})
    install(FILES ${PYBIND11_DIR}/LICENSE DESTINATION 
        ${CMAKE_INSTALL_DATADIR}/${CMAKE_PROJECT_NAME}/LICENSE
        RENAME LICENSE-pybind11)
endif()

add_library(obot-protocol obot-protocol/protocol_parser.cpp)
target_include_directories(obot-protocol PUBLIC ${PROJECT_SOURCE_DIR}/3rdparty/obot-protocol)
if(BUILD_SHARED_LIBS)
    install(TARGETS obot-protocol
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
endif()

