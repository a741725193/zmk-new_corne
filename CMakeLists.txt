# SPDX-License-Identifier: MIT

if(CONFIG_ZMK_SPLIT_ROLE_CENTRAL AND CONFIG_ZMK_STUDIO_TRANSPORT_BLE)
  target_sources(app PRIVATE
    src/behaviors/behavior_studio_adv.c
    src/studio/ble_profile_guard.c
    src/studio/host_params.c
  )
  if(CONFIG_SHIELD_NICE_VIEW)
    target_include_directories(app PRIVATE ${APPLICATION_SOURCE_DIR}/boards/shields/nice_view)
  endif()
  zephyr_link_libraries("-Wl,--wrap=zmk_ble_prof_select" "-Wl,--wrap=bt_conn_le_param_update")
endif()
