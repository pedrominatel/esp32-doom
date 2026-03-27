idf_component_register(
    SRCS
        "gamepad.c"
        "i_main.c"
        "i_network.c"
        "i_sound.c"
        "i_system.c"
        "i_video.c"
        "psxcontroller.c"
        "spi_lcd.c"
    INCLUDE_DIRS "include"
    REQUIRES driver esp_driver_gpio esp_driver_spi esp_partition freertos prboom spi_flash
)

target_compile_options(${COMPONENT_LIB} PRIVATE -std=gnu17)
