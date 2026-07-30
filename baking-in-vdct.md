vdct

Rule
/dls_sw/epics/R3.14.12.7/base/configure/RULES.Dls

```
# flatten any vdb files into a template file
$(COMMON_DIR)/%.template: %.vdb $(VDB_DEPS)
    @echo "Flattening $< to produce $@ "
    flatdb --disable-macro-warnings $< $@


```

```
RUN apt-get update -y && \
    apt-get install -y  openjdk-25-jdk-headless maven && \
    rm -rf /var/lib/apt/lists/*

COPY vdct/patchScript.txt /epics/patchScript.txt
RUN cd /epics && \
    git clone https://github.com/epics-extensions/VisualDCT.git \
    -b v2.8.4 extensions/VisualDCT && \
    cd /epics/extensions/VisualDCT && \
    mvn install && \
    ln -s target/VisualDCT-2.8.4.jar VisualDCT.jar && \
    patch < /epics/patchScript.txt && \
    rm /epics/patchScript.txt


```

Where the patching has to do with replacing /bin/sh with /bin/bash
The contents of the patch are
```
diff --git a/flatdb.sh b/flatdb.sh
index 9312a8a..31f5992 100755
--- a/flatdb.sh
+++ b/flatdb.sh
@@ -1,4 +1,4 @@
-#!/bin/sh
+#!/bin/bash
 # VisualDCT flatdb run script

 if [ -z "$VDCT_HOME" ]; then
```


- insertionDevice/insertionDeviceApp/Db
- insertionDevice/insertionDeviceApp/Db4
- insertionDevice/insertionDeviceApp/Db2
- insertionDevice/insertionDeviceApp/Db3


```
ifeq ($(EPICS_BASE),/dls_sw/epics/R3.14.12.7/base)

FLATDB=flatdb

else

FLATDB=flatdb.sh

../O.Common/NX102_axisexp.template: ../NX102_axisexp.vdb
    EPICS_DB_INCLUDE_PATH=.:.. $(FLATDB) --disable-macro-warnings $< $@

NX102_axisexp.template.d:
    touch NX102_axisexp.template.d

endif

```
