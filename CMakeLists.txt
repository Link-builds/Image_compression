cmake_minimum_required(VERSION 3.16)
project(MASTER LANGUAGES C CXX)

add_executable(${PROJECT_NAME})

target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_17)

include_directories(
                     ${PROJECT_NAME} PRIVATE
                     "${PROJECT_SOURCE_DIR}/include"
                     "${PROJECT_SOURCE_DIR}/vendor"
                   )

add_subdirectory(src)

# For external libs
add_library(
             stb_image STATIC
             vendor/stb_image/stb_image.c
             vendor/stb_image/stb_image_write.c
           )

target_include_directories(stb_image PUBLIC vendor/stb_image)
target_link_libraries(${PROJECT_NAME} PRIVATE stb_image)

# Copy resources and make output dir
add_custom_command(
                    TARGET ${PROJECT_NAME} POST_BUILD
                    COMMAND ${CMAKE_COMMAND} -E copy_directory
                            "${PROJECT_SOURCE_DIR}/resource"
                            "$<TARGET_FILE_DIR:${PROJECT_NAME}>/resource"
                    COMMAND ${CMAKE_COMMAND} -E make_directory
                            "$<TARGET_FILE_DIR:${PROJECT_NAME}>/output"
                    COMMENT "Copying resources and preparing output directory"
                  )