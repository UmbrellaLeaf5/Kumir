cmake_minimum_required(VERSION 3.20)

project(Kumir LANGUAGES NONE)

set(UMBRELLA_LEAF_SOURCE "${CMAKE_CURRENT_SOURCE_DIR}/umbrella_leaf/umbrella_leaf.kum")

if(WIN32)
  add_custom_target(umbrella_leaf_open
    COMMAND cmd.exe /c start "" "${UMBRELLA_LEAF_SOURCE}"
    VERBATIM
    COMMENT "Opening the Umbrella Leaf Kumir program"
  )
elseif(APPLE)
  add_custom_target(umbrella_leaf_open
    COMMAND open "${UMBRELLA_LEAF_SOURCE}"
    VERBATIM
    COMMENT "Opening the Umbrella Leaf Kumir program"
  )
else()
  find_program(KUMIR_FILE_OPENER NAMES xdg-open)
  if(KUMIR_FILE_OPENER)
    add_custom_target(umbrella_leaf_open
      COMMAND "${KUMIR_FILE_OPENER}" "${UMBRELLA_LEAF_SOURCE}"
      VERBATIM
      COMMENT "Opening the Umbrella Leaf Kumir program"
    )
  else()
    add_custom_target(umbrella_leaf_open
      COMMAND "${CMAKE_COMMAND}" -E echo "Install xdg-utils to open the .kum file"
      COMMAND "${CMAKE_COMMAND}" -E false
      VERBATIM
      COMMENT "Opening the Umbrella Leaf Kumir program"
    )
  endif()
endif()
