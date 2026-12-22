# SPDX-License-Identifier: MIT

if(CONFIG_ZMK_SPLIT_ROLE_CENTRAL AND CONFIG_ZMK_STUDIO_TRANSPORT_BLE)
  target_sources(app PRIVATE
    src/behaviors/behavior_studio_adv.c
    src/studio/ble_profile_guard.c
  )
  target_link_options(app PRIVATE "-Wl,--wrap=zmk_ble_prof_select")
endif()
