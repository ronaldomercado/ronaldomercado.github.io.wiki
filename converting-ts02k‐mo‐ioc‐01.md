ibek support urls
```
https://github.com/epics-containers/ibek-support.git

git@github.com:ronaldomercado/ibek-support.git
```
idMotion

https://github.com/ronaldomercado/idMotion

https://github.com/ronaldomercado/idPLC

It seems that the rule needed is
```
  $(COMMON_DIR)/%.template: %.vdb $(VDB_DEPS)
      @echo "rule to make $@ "
      @echo "VDB_DEPS = $(VDB_DEPS) ${VDB_DEPS}"
      @echo "Flattening $< to produce $@ "
      #/scratch/ronaldo/id1044/extensions/VisualDCT/flatdb.sh --disable-macro-warnings $< $@
      #/dls_sw/prod/tools/RHEL7-x86_64/defaults/bin/flatdb --disable-macro-warnings $< $@
      /scratch/ronaldo/id1044/extensions/vdct270/flatdb --disable-macro-warnings $< $@
```
There might be an extra rule to get the "depends"

The "include" folder EPICS_DB_INCLUDE_PATH is also needed
```
$(COMMON_DIR)/%.template: %.vdb $(VDB_DEPS)
    @echo "rule to make $@ "
    @echo "VDB_DEPS = $(VDB_DEPS) ${VDB_DEPS}"
    @echo "Flattening $< to produce $@ "
    EPICS_DB_INCLUDE_PATH=.:.. flatdb.sh --disable-macro-warnings $< $@
```
Local rule for the makefile
```
NX102_axisexp.template: NX102_axisexp.vdb
    EPICS_DB_INCLUDE_PATH=. flatdb.sh --disable-macro-warnings $< $@
```
