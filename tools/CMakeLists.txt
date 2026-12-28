# options
message(STATUS "Building json <-> key-value converter ")

include_directories(${CMAKE_SOURCE_DIR})

find_package(Threads REQUIRED)

set(Tools
       kva2json
       thread_test
       thermofun_test)

if(USE_OPTIMA_SOLVER)
    list(APPEND Tools optima_test)
endif()

foreach (toolName ${Tools})

    add_executable(${toolName} ${toolName}.cpp)

    if(${CMAKE_CXX_COMPILER_ID} STREQUAL MSVC)
        target_link_libraries(${toolName} PUBLIC GEMS3K::GEMS3K-static Threads::Threads)
    else()
        target_link_libraries(${toolName} PUBLIC GEMS3K::GEMS3K Threads::Threads)
    endif()

    install(TARGETS ${toolName} DESTINATION bin)

endforeach()

