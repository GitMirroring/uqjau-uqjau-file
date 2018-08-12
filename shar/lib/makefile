# define _29r dir macros
SHELL = /bin/bash

TMPF:=$(shell tmpf=$$(mktemp /tmp/ddefs.XXXXXXXXX);_29r_dirdefs-make > $$tmpf;echo $$tmpf)
$(foreach L,$(shell set -- $$(wc -l $(TMPF)); seq $$1),$(eval $(shell sed -ne $(L)p $(TMPF))))
$(shell rm -f $(TMPF))

funct_29r_interactiveORscripts: newer
	echo '# Do NOT edit, instead edit "MK_funct_29r_interactiveORscripts", and run make.' > $@
	./MK_funct_29r_interactiveORscripts >> $@

newer:;
