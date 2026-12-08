# This is the CMakeFile for the tests directory of the NCEPLIBS-bacio
# project.
#
# Kyle Gerheiser, Ed Hartnett

# Define a function to add a C test.
function(c_test name)
  add_executable(${name} ${name}.c)
  add_dependencies(${name} bacio)
  target_include_directories(${name} PRIVATE ${CMAKE_SOURCE_DIR}/src)
  target_link_libraries(${name} PRIVATE bacio)
  if(CMAKE_Fortran_COMPILER_ID STREQUAL "Flang" AND UNIX AND NOT APPLE)
    # These C-only tests do not need CMake's implicit Flang runtime libraries.
    target_link_options(${name} PRIVATE "LINKER:--as-needed")
  endif()
  add_test(NAME ${name} COMMAND ${name})
endfunction()

# Add some fortran tests.
add_executable(test_bacio test_bacio.F90)
target_link_libraries(test_bacio bacio)
add_test(test_bacio test_bacio)
add_executable(test_bacio2 test_bacio2.F90)
target_link_libraries(test_bacio2 bacio)
add_test(test_bacio2 test_bacio2)
add_executable(test_bafrio test_bafrio.F90)
target_link_libraries(test_bafrio bacio)
add_test(test_bafrio test_bafrio)

add_executable(test_bacio3 test_bacio3.F90)
target_link_libraries(test_bacio3 bacio)
add_test(test_bacio3 test_bacio3)

add_executable(test_bafrio_errors test_bafrio_errors.F90)
target_link_libraries(test_bafrio_errors bacio)
add_test(test_bafrio_errors test_bafrio_errors)

# Add some C tests.
c_test(test_char0_handling)
c_test(test_bacio_c)
c_test(test_byteswap)



