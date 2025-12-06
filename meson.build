# SPDX-License-Identifier: GPL-2.0-only
################################################################################
project(
  'mtd-utils', ['c'],
  meson_version: '>= 0.50.0',
  license: 'GPL-2.0-only',
  version: '2.3.0',
  default_options: [
    'c_std=gnu99',
    'buildtype=debugoptimized',
    'prefix=/usr/local',
    'warning_level=1',
  ]
)

################################################################################
cc = meson.get_compiler('c')
###############################################################################
conf = configuration_data()

configure_file(
    output: 'config.h',
    configuration: conf
)
