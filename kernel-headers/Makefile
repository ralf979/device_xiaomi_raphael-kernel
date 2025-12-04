VERSION = 4
PATCHLEVEL = 14
SUBLEVEL = 352

headers_install:
	@mkdir -p $(O)/usr
	@rsync -mrq $(shell pwd)/* $(O)/
	@find $(O)/usr/include -type f -name "*.h" -exec sed -i 's/struct sched_param/struct __kernel_sched_param/g' {} +

all:
	@true
