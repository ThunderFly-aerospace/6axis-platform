VPATH = $(SRC_DIR)

# Names of files (without .scad) that should not be processed
SKIP?=
SOURCES=$(filter-out $(SKIP:%=$(SRC_DIR)/%.scad), $(wildcard $(SRC_DIR)/*.scad))
AMF_TARGETS=$(patsubst $(SRC_DIR)/%.scad, $(AMF_DIR)/%.3mf, $(SOURCES))
GCD_TARGETS=$(patsubst $(SRC_DIR)/%.scad, $(GCD_DIR)/%.gcode, $(SOURCES))

OPENSCAD?=openscad-nightly
SLICER?=~/Slic3r.AppImage

NAME_PREFIX?=''
SLIC3R_PROFILE?=''
PROCESSOR3D_PARAM?=

RED=" \e[91m "
GRN=" \e[32m "
YEL=" \e[33m "
DEF=" \e[39m "

# Run with STRICT= to stop on a failed file
STRICT=-

all: default

default: $(AMF_TARGETS)
$(AMF_DIR)/%.3mf: $(SRC_DIR)/%.scad
	@echo "\n\n"
	@echo $<
	@echo "\n"
	$(STRICT)processor3D \
		--output_folder $(GIT_ROOT)/$(OUTPUT_FOLDER) \
		--name_prefix $(NAME_PREFIX) \
		$(PROCESSOR3D_PARAM) $<


# gdefault: $(TARGETS)
# $(GCD_DIR)/%.gcode: $(SRC_DIR)/%.scad
# #     @echo ============== $<
#       processor3D --output_folder $(GIT_ROOT) $<

#model:
#	echo $(f)
#	processor3D --output_folder $(GIT_ROOT) $(f)
