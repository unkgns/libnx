#---------------------------------------------------------------------------------
.SUFFIXES:
#---------------------------------------------------------------------------------

ifeq ($(strip $(DEVKITPRO)),)
$(error "Please set DEVKITPRO in your environment. export DEVKITPRO=<path to>/devkitpro")
endif

include $(DEVKITPRO)/devkitA64/base_rules

#---------------------------------------------------------------------------------
# TARGET is the name of the output
# BUILD is the directory where object files & intermediate files will be placed
# SOURCES is a list of directories containing source code
# DATA is a list of directories containing data files
# INCLUDES is a list of directories containing header files
#---------------------------------------------------------------------------------
TARGET		:=	nx
#BUILD		:=	build
SOURCES		:=	source/arm source/kernel source/sf source/services source/crypto source/nvidia source/nvidia/ioctl source/display source/audio source/applets source/runtime source/runtime/devices source/runtime/util source/runtime/util/utf source/memory
DATA		:=	data
INCLUDES	:=	include external/bsd/include

# MALLOC=1 builds libnx_malloc.a, the mimalloc allocator, on its own;
# the rest of the library is libnx_core.a.
ifeq ($(MALLOC),1)
SOURCES		:=	source/malloc
DATA		:=
INCLUDES	+=	external/mimalloc/include
endif
# MALLOC_INIT=1 builds libnx_malloc_init.a: __libnx_init with a strong
# reference to the allocator, which takes the place of init.o in libnx.a.
ifeq ($(MALLOC_INIT),1)
SOURCES		:=	source/malloc_init
DATA		:=
endif

#---------------------------------------------------------------------------------
# options for code generation
#---------------------------------------------------------------------------------
ARCH	:=	-march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIC -ftls-model=local-exec

CFLAGS	:=	-g -Wall -Werror \
			-ffunction-sections \
			-fdata-sections \
			$(ARCH) \
			$(BUILD_CFLAGS)

CFLAGS	+=	$(INCLUDE) -D__SWITCH__ -DLIBNX_NO_DEPRECATION

CXXFLAGS	:= $(CFLAGS) -fno-rtti -fno-exceptions -std=gnu++11

ASFLAGS	:=	-g $(ARCH)

#---------------------------------------------------------------------------------
# list of directories containing libraries, this must be the top level containing
# include and lib
#---------------------------------------------------------------------------------
LIBDIRS	:=

#---------------------------------------------------------------------------------
# no real need to edit anything past this point unless you need to add additional
# rules for different file extensions
#---------------------------------------------------------------------------------
ifneq ($(BUILD),$(notdir $(CURDIR)))
#---------------------------------------------------------------------------------

export VPATH	:=	$(foreach dir,$(SOURCES),$(CURDIR)/$(dir)) \
			$(foreach dir,$(DATA),$(CURDIR)/$(dir))

CFILES		:=	$(foreach dir,$(SOURCES),$(notdir $(wildcard $(dir)/*.c)))
CPPFILES	:=	$(foreach dir,$(SOURCES),$(notdir $(wildcard $(dir)/*.cpp)))
SFILES		:=	$(foreach dir,$(SOURCES),$(notdir $(wildcard $(dir)/*.s)))
BINFILES	:=	$(foreach dir,$(DATA),$(notdir $(wildcard $(dir)/*.*)))

#---------------------------------------------------------------------------------
# use CXX for linking C++ projects, CC for standard C
#---------------------------------------------------------------------------------
ifeq ($(strip $(CPPFILES)),)
#---------------------------------------------------------------------------------
	export LD	:=	$(CC)
#---------------------------------------------------------------------------------
else
#---------------------------------------------------------------------------------
	export LD	:=	$(CXX)
#---------------------------------------------------------------------------------
endif
#---------------------------------------------------------------------------------

export OFILES_BIN	:=	$(addsuffix .o,$(BINFILES))
export OFILES_SRC	:=	$(CPPFILES:.cpp=.o) $(CFILES:.c=.o) $(SFILES:.s=.o)
export OFILES 	:=	$(OFILES_BIN) $(OFILES_SRC)
export HFILES	:=	$(addsuffix .h,$(subst .,_,$(BINFILES)))

export INCLUDE	:=	$(foreach dir,$(INCLUDES),-I$(CURDIR)/$(dir)) \
			$(foreach dir,$(LIBDIRS),-I$(dir)/include) \
			-I. \
			-iquote $(CURDIR)/include/switch/

.PHONY: clean all lib/libnx.a lib/libnxd.a lib/libnx_core.a lib/libnx_cored.a lib/libnx_malloc.a lib/libnx_mallocd.a

#---------------------------------------------------------------------------------
all: lib/libnx.a lib/libnxd.a

install: lib/libnx.a lib/libnxd.a
	@mkdir -p $(DESTDIR)$(DEVKITPRO)/libnx
	@cp -v default_icon.jpg switch_rules switch.ld switch.specs $(DESTDIR)$(DEVKITPRO)/libnx/
	@cp -rv include lib $(DESTDIR)$(DEVKITPRO)/libnx/
	@cp -rv external/bsd/include $(DESTDIR)$(DEVKITPRO)/libnx/

dist-src:
	@tar -cjf libnx-`git describe --tags | sed 's/^v//'`.tar.bz2 include source data external Makefile default_icon.jpg switch_rules switch.ld switch.specs

#dox:
#	@doxygen Doxyfile
#	@doxygen Doxyfile.internal

lib:
	@[ -d $@ ] || mkdir -p $@

release:
	@[ -d $@ ] || mkdir -p $@

debug:
	@[ -d $@ ] || mkdir -p $@

release-malloc:
	@[ -d $@ ] || mkdir -p $@

debug-malloc:
	@[ -d $@ ] || mkdir -p $@

release-malloc-init:
	@[ -d $@ ] || mkdir -p $@

debug-malloc-init:
	@[ -d $@ ] || mkdir -p $@

# mimalloc's own functions and data (mi_*, _mi_*, __mi_*) become local
# symbols of malloc.o: nothing else in libnx uses them, and a program that
# bundles its own mimalloc then links without multiple definitions. Only the
# allocator entry points of source/malloc/malloc.c stay global.
define localize_mimalloc
	@$(PREFIX)objcopy --wildcard --localize-symbol='mi_*' \
		--localize-symbol='_mi_*' --localize-symbol='__mi_*' $(1)
endef

# libnx.a is the whole library, one ordinary archive: libnx_core.a with
# libnx_malloc_init.a's __libnx_init in place of init.o, and the mimalloc
# allocator (libnx_malloc.a) in place of heap.o, whose heap figures are
# newlib's.
define merge_nx
	@rm -f $(1) $(1).tmp
	@printf 'create %s\naddlib %s\ndelete init.o\ndelete heap.o\naddlib %s\naddlib %s\nsave\nend\n' \
		$(1).tmp $(2) $(4) $(3) | $(AR) -M
	@$(AR) s $(1).tmp
	@mv $(1).tmp $(1)
endef

lib/libnx.a : lib/libnx_core.a | lib
	@$(MAKE) --no-print-directory MALLOC=1 lib/libnx_malloc.a
	@$(MAKE) --no-print-directory MALLOC_INIT=1 lib/libnx_malloc_init.a
	$(call merge_nx,$@,lib/libnx_core.a,lib/libnx_malloc.a,lib/libnx_malloc_init.a)

lib/libnxd.a : lib/libnx_cored.a | lib
	@$(MAKE) --no-print-directory MALLOC=1 lib/libnx_mallocd.a
	@$(MAKE) --no-print-directory MALLOC_INIT=1 lib/libnx_malloc_initd.a
	$(call merge_nx,$@,lib/libnx_cored.a,lib/libnx_mallocd.a,lib/libnx_malloc_initd.a)

lib/libnx_core.a : lib release $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=release OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DNDEBUG=1 -O2" \
	DEPSDIR=$(CURDIR)/release \
	--no-print-directory -C release \
	-f $(CURDIR)/Makefile

lib/libnx_cored.a : lib debug $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=debug OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DDEBUG=1 -Og" \
	DEPSDIR=$(CURDIR)/debug \
	--no-print-directory -C debug \
	-f $(CURDIR)/Makefile

lib/libnx_malloc.a : lib release-malloc $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=release-malloc MALLOC=1 OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DNDEBUG=1 -O2" \
	DEPSDIR=$(CURDIR)/release-malloc \
	--no-print-directory -C release-malloc \
	-f $(CURDIR)/Makefile
	$(call localize_mimalloc,$@)

lib/libnx_mallocd.a : lib debug-malloc $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=debug-malloc MALLOC=1 OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DDEBUG=1 -Og" \
	DEPSDIR=$(CURDIR)/debug-malloc \
	--no-print-directory -C debug-malloc \
	-f $(CURDIR)/Makefile
	$(call localize_mimalloc,$@)

lib/libnx_malloc_init.a : lib release-malloc-init $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=release-malloc-init MALLOC_INIT=1 OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DNDEBUG=1 -O2" \
	DEPSDIR=$(CURDIR)/release-malloc-init \
	--no-print-directory -C release-malloc-init \
	-f $(CURDIR)/Makefile

lib/libnx_malloc_initd.a : lib debug-malloc-init $(SOURCES) $(INCLUDES)
	@$(MAKE) BUILD=debug-malloc-init MALLOC_INIT=1 OUTPUT=$(CURDIR)/$@ \
	BUILD_CFLAGS="-DDEBUG=1 -Og" \
	DEPSDIR=$(CURDIR)/debug-malloc-init \
	--no-print-directory -C debug-malloc-init \
	-f $(CURDIR)/Makefile

#---------------------------------------------------------------------------------
clean:
	@echo clean ...
	@rm -fr release debug release-malloc debug-malloc release-malloc-init debug-malloc-init lib docs internal_docs

#---------------------------------------------------------------------------------
else

DEPENDS	:=	$(OFILES:.o=.d)

#---------------------------------------------------------------------------------
# main targets
#---------------------------------------------------------------------------------
$(OUTPUT)	:	$(OFILES)

$(OFILES_SRC)	: $(HFILES)

#---------------------------------------------------------------------------------
%_bin.h %.bin.o	:	%.bin
#---------------------------------------------------------------------------------
	@echo $(notdir $<)
	@$(bin2o)


-include $(DEPENDS)

#---------------------------------------------------------------------------------------
endif
#---------------------------------------------------------------------------------------

