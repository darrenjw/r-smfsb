# Makefile
# Makefile for package checking building, installing, uninstalling, etc.

VERSION=1.6
VERSIONSBML=0.1

DEFAULT:
	make check
	make install

check:
	R CMD check smfsb
	R CMD check smfsbSBML

check-cran:
	make build
	R CMD check --as-cran smfsb_$(VERSION).tar.gz
	R CMD check --as-cran smfsbSBML_$(VERSIONSBML).tar.gz

check-all:
	R CMD check --as-cran --run-donttest smfsb

build:
	R CMD build smfsb
	R CMD build smfsbSBML

install:
	make build
	R CMD INSTALL smfsb_$(VERSION).tar.gz
	R CMD INSTALL smfsbSBML_$(VERSIONSBML).tar.gz

install-pkg:
	R CMD INSTALL smfsb
	R CMD INSTALL smfsbSBML

remove:
	R CMD REMOVE smfsb
	R CMD REMOVE smfsbSBML

clean:
	rm -rf *~ smfsb*.tar.gz *.Rcheck


update:
	git pull
	git log|less

commit:
	git commit -a
	git push
	make update



# eof

