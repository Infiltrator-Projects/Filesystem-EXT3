cmake_minimum_required(VERSION 3.20)
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" EXT3_PACKAGE_VERSION LIMIT_COUNT 1)
project(FilesystemEXT VERSION ${EXT3_PACKAGE_VERSION} LANGUAGES C)
include(CTest)
include(FetchContent)
find_package(OpenSSL REQUIRED)
find_package(SQLite3 REQUIRED)
find_package(Threads REQUIRED)
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(INFILTRATR_COMMON_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(INFILTRATR_COMMON_BUILD_SHARED OFF CACHE BOOL "" FORCE)
FetchContent_Declare(infiltratr_common
 GIT_REPOSITORY https://github.com/Infiltrator-Projects/Libraries.git
 GIT_TAG 2ae380271b60df3b68f12fec36ec495ef4c0abb9)
FetchContent_MakeAvailable(infiltratr_common)
# The embedded Common SDK is linked, not installed with filesystem runtime modules.
set_property(DIRECTORY "${infiltratr_common_SOURCE_DIR}" PROPERTY EXCLUDE_FROM_ALL TRUE)
# Source-owned journal-checked EXT3 namespace engine with an embedded
# freestanding, no-libc Common V2 firmware profile.
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/version.h" "#define LD_VERSION \"1.0.0\"\n")
set(EXT_SRC "${CMAKE_CURRENT_SOURCE_DIR}/migration/defragmenter/native")
set_source_files_properties("${EXT_SRC}/ext_worker.c" PROPERTIES
 COMPILE_DEFINITIONS "main=ifs_ext_worker_main")
set_source_files_properties("${EXT_SRC}/ext_metadata_worker.c" PROPERTIES
 COMPILE_DEFINITIONS "main=ifs_ext_metadata_main")
add_library(ext-core OBJECT EXCLUDE_FROM_ALL
 "${EXT_SRC}/ext_disk.c"
 "${EXT_SRC}/ext_common.c"
 "${EXT_SRC}/ext_catalog.c"
 "${EXT_SRC}/ext_plan.c"
 "${EXT_SRC}/ext_workspace.c"
 "${EXT_SRC}/ext_worker.c"
 "${EXT_SRC}/ext_metadata_worker.c"
 "${CMAKE_CURRENT_SOURCE_DIR}/native/filesystems/ext3/core/ext3_core.c"
 fixtures/ext_codec.c module/ext_fixture_bridge.c)
target_include_directories(ext-core PRIVATE "${EXT_SRC}" "${CMAKE_CURRENT_SOURCE_DIR}/fixtures/include" "${CMAKE_CURRENT_SOURCE_DIR}/compat"
 "${CMAKE_CURRENT_SOURCE_DIR}/include" "${CMAKE_CURRENT_BINARY_DIR}")
target_compile_definitions(ext-core PRIVATE _GNU_SOURCE _FILE_OFFSET_BITS=64)
target_compile_options(ext-core PRIVATE -Wall -Wextra -Wpedantic -Werror)
target_link_libraries(ext-core PUBLIC InfiltratrCommon::Common OpenSSL::Crypto SQLite::SQLite3 Threads::Threads)
# This repository builds ONLY EXT3.so. No other filesystem module is a
# product, dependency, or installable artifact from this source tree.
foreach(kind IN ITEMS ext3)
 string(TOUPPER "${kind}" module_name)
 # Production EXT3.so links ONLY the authoritative native format core and
 # the Common V2 provider; old Defragmenter workers are test-only.
 add_library(ext-${kind}-driver SHARED
  native/filesystems/ext3/core/ext3_core.c
  module/ext3_common.c
  native/filesystems/ext3/reader/core/ext2_core.c
  native/filesystems/ext3/reader/core/ext2_engine.c
  native/filesystems/ext3/reader/module/ext2_module.c)
 set_target_properties(ext-${kind}-driver PROPERTIES PREFIX "" OUTPUT_NAME "${module_name}" SUFFIX ".so"
  C_VISIBILITY_PRESET hidden)

 target_compile_definitions(ext-${kind}-driver PRIVATE
  _GNU_SOURCE _FILE_OFFSET_BITS=64 IFS_EXT_FORMAT_ID="${kind}"
 IFS_EXT3_FAMILY_BUILD=1)
 target_compile_options(ext-${kind}-driver PRIVATE -Wall -Wextra -Wpedantic -Werror)
 target_link_options(ext-${kind}-driver PRIVATE -Wl,-z,defs
  "-Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/module/v2-only.map")
 set_property(TARGET ext-${kind}-driver APPEND PROPERTY LINK_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/module/v2-only.map")
 target_include_directories(ext-${kind}-driver PRIVATE
  "${EXT_SRC}" "${CMAKE_CURRENT_SOURCE_DIR}/fixtures/include" "${CMAKE_CURRENT_SOURCE_DIR}/compat"
  "${CMAKE_CURRENT_SOURCE_DIR}/include" "${CMAKE_CURRENT_BINARY_DIR}"
  "${infiltratr_common_SOURCE_DIR}/include")
 # One standalone Common V2 ELF. Boot supplies a read-only host at run time.
 target_sources(ext-${kind}-driver PRIVATE module/standalone.c)
 set_source_files_properties(module/standalone.c PROPERTIES COMPILE_OPTIONS "-fno-lto")
 set_target_properties(ext-${kind}-driver PROPERTIES NO_SONAME TRUE)
 target_include_directories(ext-${kind}-driver PRIVATE "${infiltratr_common_SOURCE_DIR}/include")
 target_compile_options(ext-${kind}-driver PRIVATE -ffunction-sections -fdata-sections -fvisibility=hidden
   -ffreestanding -fno-builtin -fno-stack-protector -fno-tree-loop-distribute-patterns -mno-red-zone -mgeneral-regs-only -fcf-protection=none -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0)
 # GCC training and sanitizer runs use compiler instrumentation. Never install
# those temporary objects. The final profile-use build must pass the ELF audit.
if("${CMAKE_C_FLAGS} ${CMAKE_C_FLAGS_RELEASE} ${CMAKE_SHARED_LINKER_FLAGS}" MATCHES "-f(profile-generate|sanitize)")
  set(IFS_TEST_INSTRUMENTED TRUE)
  target_link_options(ext-${kind}-driver PRIVATE -Wl,-Bsymbolic)
  install(CODE [[message(FATAL_ERROR "Instrumented test output cannot be installed")]])
else()
  target_link_options(ext-${kind}-driver PRIVATE
     -ffreestanding -fno-builtin -fno-stack-protector -fno-tree-loop-distribute-patterns -mno-red-zone -mgeneral-regs-only -fcf-protection=none -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0
     -nostdlib -Wl,-Bsymbolic,-z,defs,-z,noexecstack,-z,relro,-z,now,-z,nopack-relative-relocs,-z,max-page-size=4096 -Wl,--gc-sections)
   add_custom_command(TARGET ext-${kind}-driver POST_BUILD
     COMMAND bash "${CMAKE_CURRENT_SOURCE_DIR}/tests/check-single-driver.sh" "$<TARGET_FILE:ext-${kind}-driver>"
     VERBATIM)
endif()
 if(BUILD_TESTING)
  add_executable(ext-${kind}-module-test tests/test_module.c)
  target_compile_definitions(ext-${kind}-module-test PRIVATE IFS_EXT_FORMAT_ID="${kind}")
  target_include_directories(ext-${kind}-module-test PRIVATE "${infiltratr_common_SOURCE_DIR}/include")
  target_link_libraries(ext-${kind}-module-test PRIVATE ext-${kind}-driver InfiltratrCommon::Common)
  add_test(NAME ext-${kind}-module-contract COMMAND ext-${kind}-module-test)
  add_executable(ext3-native-format-test tests/test_ext3_format.c)
  target_link_libraries(ext3-native-format-test PRIVATE ext-${kind}-driver InfiltratrCommon::Common)
  target_compile_options(ext3-native-format-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
  add_test(NAME ext3-native-format COMMAND ext3-native-format-test)
  find_program(EXT3_E2FSCK NAMES e2fsck)
  if(EXT3_E2FSCK)
    add_test(NAME ext3-native-format-independent-oracle
      COMMAND sh "${CMAKE_CURRENT_SOURCE_DIR}/tests/ext3_format_oracle.sh"
              "$<TARGET_FILE:ext3-native-format-test>" "${EXT3_E2FSCK}")
  endif()
  # Real ext3 journalled media through production Common V2 namespace,
  # including two simultaneously mounted host-sector geometries and
  # non-reusable handles after unmount.
  add_executable(ext3-v2-real-image-test tests/test_ext3_real_v2.c)
  target_include_directories(ext3-v2-real-image-test PRIVATE
    "${infiltratr_common_SOURCE_DIR}/include")
  target_link_libraries(ext3-v2-real-image-test PRIVATE ext-${kind}-driver
    InfiltratrCommon::Common)
  target_compile_options(ext3-v2-real-image-test PRIVATE
    -Wall -Wextra -Wpedantic -Werror)
  add_test(NAME ext3-v2-real-media-and-stale-handle
    COMMAND bash "${CMAKE_CURRENT_SOURCE_DIR}/tests/ext3_real_v2.sh"
      "$<TARGET_FILE:ext3-v2-real-image-test>")
  add_executable(ext3-v2-probe-test tests/test_ext_v2_probe.c)
  target_include_directories(ext3-v2-probe-test PRIVATE "${infiltratr_common_SOURCE_DIR}/include")
  # Synthetic metadata-only regression remains a test-only policy provider.
  # Production V2 file namespace and firmware are qualified separately.
  add_library(ext3-metadata-policy-test-only STATIC
    module/ext_v2_probe.c native/filesystems/ext3/core/ext3_core.c)
  target_include_directories(ext3-metadata-policy-test-only PRIVATE
    "${infiltratr_common_SOURCE_DIR}/include")
  target_link_libraries(ext3-metadata-policy-test-only PRIVATE InfiltratrCommon::Common)
  target_link_libraries(ext3-v2-probe-test PRIVATE
    ext3-metadata-policy-test-only InfiltratrCommon::Common)
  target_compile_options(ext3-v2-probe-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
  add_test(NAME ext3-common-v2-probe COMMAND ext3-v2-probe-test)
  add_test(NAME ext3-v2-only-dynamic-export
    COMMAND sh "${CMAKE_CURRENT_SOURCE_DIR}/tests/check_v2_exports.sh" "$<TARGET_FILE:ext-${kind}-driver>")
 endif()
 # EXT2/EXT3 are built solely for cross-format regression.
 # The EXT4 package must not overwrite separately owned EXT2/EXT3 modules.
 if(kind STREQUAL "ext3")
  install(FILES "$<TARGET_FILE:ext-${kind}-driver>" DESTINATION /System/Libraries/Filesystems RENAME "ext3.so")
  install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/docs/EXT3.pdf"
          DESTINATION /System/Resources/Manuals/Filesystems RENAME "ext3.pdf")
 endif()
endforeach()

# The bitmap/descriptor cache regression came from Defragmenter, but the
# private EXT disk implementation and its native unit tests live here.
if(BUILD_TESTING)
 # Preserve historical parser/bitmap regression coverage without shipping
 # any retired worker/host-service ABI in production EXT3.so.
 add_library(ext-legacy-test-support SHARED
  $<TARGET_OBJECTS:ext-core>
  compat/legacy_services.c compat/runtime_alloc.c module/ext_module.c)
 target_compile_definitions(ext-legacy-test-support PRIVATE
  _GNU_SOURCE _FILE_OFFSET_BITS=64 IFS_EXT_FORMAT_ID="ext3")
 target_include_directories(ext-legacy-test-support PRIVATE
  "${EXT_SRC}" "${CMAKE_CURRENT_SOURCE_DIR}/fixtures/include"
  "${CMAKE_CURRENT_SOURCE_DIR}/include"
  "${CMAKE_CURRENT_SOURCE_DIR}/compat"
  "${CMAKE_CURRENT_BINARY_DIR}")
 target_link_libraries(ext-legacy-test-support PRIVATE
  InfiltratrCommon::Common OpenSSL::Crypto SQLite::SQLite3 Threads::Threads)
 add_test(NAME ext3-production-provider-boundary
  COMMAND sh "${CMAKE_CURRENT_SOURCE_DIR}/tests/check_production_boundary.sh"
          "$<TARGET_FILE:ext-ext3-driver>")
 add_library(ext-test-host STATIC tests/test_host_services.c)
 target_include_directories(ext-test-host PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/include" "${CMAKE_CURRENT_SOURCE_DIR}/compat")
 target_compile_definitions(ext-test-host PRIVATE _GNU_SOURCE _FILE_OFFSET_BITS=64)
 target_compile_options(ext-test-host PRIVATE -Wall -Wextra -Wpedantic -Werror)
 target_link_libraries(ext-test-host PUBLIC ext-legacy-test-support)
 add_executable(ext-bitmap-cache-test tests/test_ext_bitmap_cache.c)
 target_include_directories(ext-bitmap-cache-test PRIVATE
   "${CMAKE_CURRENT_SOURCE_DIR}/migration/defragmenter/native" "${CMAKE_CURRENT_SOURCE_DIR}/compat" "${CMAKE_CURRENT_SOURCE_DIR}/tests")
 target_compile_definitions(ext-bitmap-cache-test PRIVATE _GNU_SOURCE _FILE_OFFSET_BITS=64)
 target_compile_options(ext-bitmap-cache-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
 target_link_libraries(ext-bitmap-cache-test PRIVATE ext-test-host InfiltratrCommon::Common OpenSSL::Crypto SQLite::SQLite3 Threads::Threads)
 add_test(NAME ext-bitmap-cache COMMAND ext-bitmap-cache-test)
endif()

# Preserve the original, separately migrated EXT3/JBD format-core tests.
if(BUILD_TESTING)
 add_executable(ext3-format-core-test
   native/filesystems/ext3/core/ext3_core.c tests/ext3_core_test.c)
 # The upstream format-core suite uses assert() as its test oracle.
 # Release builds define NDEBUG, so explicitly keep assertions enabled here.
 target_compile_options(ext3-format-core-test PRIVATE -UNDEBUG -Wall -Wextra -Wpedantic -Werror)
 add_test(NAME ext3-format-core COMMAND ext3-format-core-test)
 # Test the public provider and its feature policy through Common V2.
 add_executable(ext3-shared-core-link-test tests/test_canonical_so_link.c)
 target_include_directories(ext3-shared-core-link-test PRIVATE
   "${infiltratr_common_SOURCE_DIR}/include")
 target_compile_options(ext3-shared-core-link-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
 target_link_libraries(ext3-shared-core-link-test PRIVATE ext-ext3-driver)
 add_test(NAME ext3-shared-core-link COMMAND ext3-shared-core-link-test)
 add_executable(ext3-cross-format-denial-test tests/test_cross_format.c)
 target_include_directories(ext3-cross-format-denial-test PRIVATE "${infiltratr_common_SOURCE_DIR}/include")
 target_link_libraries(ext3-cross-format-denial-test PRIVATE ext-ext3-driver InfiltratrCommon::Common)
 target_compile_options(ext3-cross-format-denial-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
 add_test(NAME ext3-rejects-other-formats COMMAND ext3-cross-format-denial-test)
endif()
