idf_component_register(
    SRCS "app_main.c"
    REQUIRES esp_partition nvs_flash prboom prboom-esp32-compat
)

target_compile_options(${COMPONENT_LIB} PRIVATE -std=gnu17)
