cmake_minimum_required(VERSION 3.5.0)
cmake_policy(SET CMP0074 NEW) #表示启用CMake策略CMP0075的新行为

project(rnx2rtkp)

# 设置C标准为C99
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

include(CheckCXXCompilerFlag)#检查指定的C++编译器标志是否可用，并将结果存储在变量中供后续使用
CHECK_CXX_COMPILER_FLAG("-std=c++11" COMPILER_SUPPORTS_CXX11)
CHECK_CXX_COMPILER_FLAG("-std=c++0x" COMPILER_SUPPORTS_CXX0X)
#检查编译器是否支持C++11和C++0x标准，并将结果存储在变量COMPILER_SUPPORTS_CXX11和COMPILER_SUPPORTS_CXX0X中
if(COMPILER_SUPPORTS_CXX11)
    set(CMAKE_CXX_STANDARD 11)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -pthread")
elseif(COMPILER_SUPPORTS_CXX0X)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x -pthread")
else()
    message(STATUS "The compiler ${CMAKE_CXX_COMPILER} has no C++11 support. Please use a different C++ compiler.")
endif()

set (RTKLIB_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src)

include_directories(RTKLIB_SRC)

set (SRC
    ${RTKLIB_SRC}/rnx2rtkp.c
    ${RTKLIB_SRC}/rtkcmn.c
    ${RTKLIB_SRC}/rinex.c
    ${RTKLIB_SRC}/rtkpos.c
    ${RTKLIB_SRC}/postpos.c
    ${RTKLIB_SRC}/solution.c
    ${RTKLIB_SRC}/lambda.c
    ${RTKLIB_SRC}/geoid.c
    ${RTKLIB_SRC}/sbas.c
    ${RTKLIB_SRC}/preceph.c
    ${RTKLIB_SRC}/pntpos.c
    ${RTKLIB_SRC}/ephemeris.c
    ${RTKLIB_SRC}/options.c
    ${RTKLIB_SRC}/ppp.c
    ${RTKLIB_SRC}/ppp_ar.c
    ${RTKLIB_SRC}/rtcm.c
    ${RTKLIB_SRC}/rtcm2.c
    ${RTKLIB_SRC}/rtcm3.c
    ${RTKLIB_SRC}/rtcm3e.c
    ${RTKLIB_SRC}/ionex.c
    ${RTKLIB_SRC}/tides.c
)

set (TARGET_NAME rnx2rtkp)

add_executable(${TARGET_NAME} ${SRC})

if(WIN32)
  target_link_libraries(${TARGET_NAME} wsock32 ws2_32 winmm)
endif()

target_compile_definitions(${TARGET_NAME} PRIVATE TRACE WIN32 ENAGLO ENAQZS ENAGAL ENACMP ENAIRN NFREQ=5)

if(WIN32)
   target_compile_options(${TARGET_NAME} PRIVATE -Wall -O0 -ansi -pedantic -g)
else()
   target_compile_options(${TARGET_NAME} PRIVATE -Wall -O0 -ansi -pedantic -Wno-unused-but-set-variable -g)
endif()

#Choose different compilation configurations according to VS compilation
if(CMAKE_BUILD_TYPE MATCHES "Release")
    set(CMAKE_BUILD_POSTFIX "${CMAKE_RELEASE_POSTFIX}")
elseif(CMAKE_BUILD_TYPE MATCHES "Debug")
    set(CMAKE_BUILD_POSTFIX "${CMAKE_DEBUG_POSTFIX}")
elseif(CMAKE_BUILD_TYPE MATCHES "RelWithDebInfo")
    set(CMAKE_BUILD_POSTFIX "${CMAKE_RELWITHDEBINFO_POSTFIX}")
elseif(CMAKE_BUILD_TYPE MATCHES "MinSizeRel")
    set(CMAKE_BUILD_POSTFIX "${CMAKE_MINSIZEREL_POSTFIX}")
else()
    set(CMAKE_BUILD_POSTFIX "")
endif()

#Output Messages for debug the Cmake
message(STATUS "operation system is : ${CMAKE_SYSTEM}") #向控制台打印信息
message(STATUS "current platform is : ${CMAKE_SYSTEM_NAME}")
message(STATUS "CMake version is    : ${CMAKE_SYSTEM_VERSION}")
message(STATUS "C compiler is : ${CMAKE_C_COMPILER}")