build errors

```
root ➜ /epics/ts02k-motion (epics7)
$ make
make -C ./configure install
make[1]: Entering directory '/epics/ts02k-motion/configure'
perl -CSD /epics/epics-base/bin/linux-x86_64/makeMakefile.pl O.linux-x86_64 ../..
mkdir -p O.Common
make -C O.linux-x86_64 -f ../Makefile TOP=../.. \
    T_A=linux-x86_64 install
make[2]: Entering directory '/epics/ts02k-motion/configure/O.linux-x86_64'
perl -CSD /epics/epics-base/bin/linux-x86_64/convertRelease.pl checkRelease
make[2]: Leaving directory '/epics/ts02k-motion/configure/O.linux-x86_64'
make[1]: Leaving directory '/epics/ts02k-motion/configure'
make -C TS02K-MO-IOC-01App/Db install
make[1]: Entering directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/Db'
perl -CSD /epics/epics-base/bin/linux-x86_64/makeMakefile.pl O.linux-x86_64 ../../..
mkdir -p O.Common
make -C O.linux-x86_64 -f ../Makefile TOP=../../.. \
    T_A=linux-x86_64 install
make[2]: Entering directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/Db/O.linux-x86_64'
"/epics/epics-base/bin/linux-x86_64/msi" -D    -I. -I.. -I../O.Common -I../../../db -I/epics/support/asyn/db -I/epics/support/busy/db -I/epics/support/calc/db -I/epics/support/idMotion/db -I/epics/support/idPLC/db -I/epics/support/motor/db -I/epics/support/pmac/db -I/epics/epics-base/db -I/epics/support/pvxs/db -I/epics/support/iocStats/db -I/epics/support/sscan/db -I/epics/support/autosave/db -I/epics/support/positioner/db -o ../O.Common/TS02K-MO-IOC-01_expanded.db -S../TS02K-MO-IOC-01_expanded.substitutions  > TS02K-MO-IOC-01_expanded.db.d
Inflating database from ../TS02K-MO-IOC-01_expanded.substitutions
"/epics/epics-base/bin/linux-x86_64/msi"    -I. -I.. -I../O.Common -I../../../db -I/epics/support/asyn/db -I/epics/support/busy/db -I/epics/support/calc/db -I/epics/support/idMotion/db -I/epics/support/idPLC/db -I/epics/support/motor/db -I/epics/support/pmac/db -I/epics/epics-base/db -I/epics/support/pvxs/db -I/epics/support/iocStats/db -I/epics/support/sscan/db -I/epics/support/autosave/db -I/epics/support/positioner/db -o TS02K-MO-IOC-01_expanded.db -S../TS02K-MO-IOC-01_expanded.substitutions
Installing created db file ../../../db/TS02K-MO-IOC-01_expanded.db
mkdir ../../../db
make[2]: Leaving directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/Db/O.linux-x86_64'
make[1]: Leaving directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/Db'
make -C TS02K-MO-IOC-01App/src install
make[1]: Entering directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/src'
perl -CSD /epics/epics-base/bin/linux-x86_64/makeMakefile.pl O.linux-x86_64 ../../..
mkdir -p O.Common
make -C O.linux-x86_64 -f ../Makefile TOP=../../.. \
    T_A=linux-x86_64 install
make[2]: Entering directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/src/O.linux-x86_64'
/usr/bin/g++  -D_GNU_SOURCE -D_DEFAULT_SOURCE          -D_X86_64_ -DUNIX  -Dlinux      -O3 -g   -Wall      -mtune=generic     -m64  -I. -I../O.Common -I. -I. -I.. -I../../../include/compiler/gcc -I../../../include/os/Linux -I../../../include      -I/epics/support/asyn/include   -I/epics/support/busy/include   -I/epics/support/calc/include         -I/epics/support/motor/include   -I/epics/support/pmac/include    -I/epics/epics-base/include/compiler/gcc -I/epics/epics-base/include/os/Linux -I/epics/epics-base/include   -I/epics/support/pvxs/include   -I/epics/support/sequencer/include  -I/epics/support/iocStats/include/os/Linux -I/epics/support/iocStats/include   -I/epics/support/sscan/include  -I/epics/support/autosave/include/os/Linux -I/epics/support/autosave/include            -MM -MF TS02K-MO-IOC-01Main.d  ../TS02K-MO-IOC-01Main.cpp
Creating dbd file TS02K-MO-IOC-01.dbd
perl -CSD /epics/epics-base/bin/linux-x86_64/dbdExpand.pl   -I. -I.. -I../O.Common -I../../../dbd -I/epics/support/asyn/dbd -I/epics/support/busy/dbd -I/epics/support/calc/dbd -I/epics/support/idMotion/dbd -I/epics/support/idPLC/dbd -I/epics/support/motor/dbd -I/epics/support/pmac/dbd -I/epics/support/pvlogging/dbd -I/epics/epics-base/dbd -I/epics/support/pvxs/dbd -I/epics/support/iocStats/dbd -I/epics/support/sscan/dbd -I/epics/support/autosave/dbd -I/epics/support/positioner/dbd -o TS02K-MO-IOC-01.dbd base.dbd pvlogging.dbd asyn.dbd drvAsynPowerPMACPort.dbd motorSupport.dbd devSoftMotor.dbd busySupport.dbd pmacAsynMotorPort.dbd calcSupport.dbd
perl -CSD /epics/epics-base/bin/linux-x86_64/registerRecordDeviceDriver.pl   -I. -I.. -I../O.Common -I../../../dbd -I/epics/support/asyn/dbd -I/epics/support/busy/dbd -I/epics/support/calc/dbd -I/epics/support/idMotion/dbd -I/epics/support/idPLC/dbd -I/epics/support/motor/dbd -I/epics/support/pmac/dbd -I/epics/support/pvlogging/dbd -I/epics/epics-base/dbd -I/epics/support/pvxs/dbd -I/epics/support/iocStats/dbd -I/epics/support/sscan/dbd -I/epics/support/autosave/dbd -I/epics/support/positioner/dbd    -o TS02K-MO-IOC-01_registerRecordDeviceDriver.cpp \
            ../O.Common/TS02K-MO-IOC-01.dbd TS02K-MO-IOC-01_registerRecordDeviceDriver /epics/ts02k-motion
/usr/bin/g++  -D_GNU_SOURCE -D_DEFAULT_SOURCE          -D_X86_64_ -DUNIX  -Dlinux      -O3 -g   -Wall      -mtune=generic     -m64  -I. -I../O.Common -I. -I. -I.. -I../../../include/compiler/gcc -I../../../include/os/Linux -I../../../include      -I/epics/support/asyn/include   -I/epics/support/busy/include   -I/epics/support/calc/include         -I/epics/support/motor/include   -I/epics/support/pmac/include    -I/epics/epics-base/include/compiler/gcc -I/epics/epics-base/include/os/Linux -I/epics/epics-base/include   -I/epics/support/pvxs/include   -I/epics/support/sequencer/include  -I/epics/support/iocStats/include/os/Linux -I/epics/support/iocStats/include   -I/epics/support/sscan/include  -I/epics/support/autosave/include/os/Linux -I/epics/support/autosave/include            -MM -MF TS02K-MO-IOC-01_registerRecordDeviceDriver.d  TS02K-MO-IOC-01_registerRecordDeviceDriver.cpp
Installing created dbd file ../../../dbd/TS02K-MO-IOC-01.dbd
mkdir ../../../dbd
/usr/bin/g++  -D_GNU_SOURCE -D_DEFAULT_SOURCE          -D_X86_64_ -DUNIX  -Dlinux      -O3 -g   -Wall      -mtune=generic     -m64  -I. -I../O.Common -I. -I. -I.. -I../../../include/compiler/gcc -I../../../include/os/Linux -I../../../include      -I/epics/support/asyn/include   -I/epics/support/busy/include   -I/epics/support/calc/include         -I/epics/support/motor/include   -I/epics/support/pmac/include    -I/epics/epics-base/include/compiler/gcc -I/epics/epics-base/include/os/Linux -I/epics/epics-base/include   -I/epics/support/pvxs/include   -I/epics/support/sequencer/include  -I/epics/support/iocStats/include/os/Linux -I/epics/support/iocStats/include   -I/epics/support/sscan/include  -I/epics/support/autosave/include/os/Linux -I/epics/support/autosave/include            -c TS02K-MO-IOC-01_registerRecordDeviceDriver.cpp
/usr/bin/g++  -D_GNU_SOURCE -D_DEFAULT_SOURCE          -D_X86_64_ -DUNIX  -Dlinux      -O3 -g   -Wall      -mtune=generic     -m64  -I. -I../O.Common -I. -I. -I.. -I../../../include/compiler/gcc -I../../../include/os/Linux -I../../../include      -I/epics/support/asyn/include   -I/epics/support/busy/include   -I/epics/support/calc/include         -I/epics/support/motor/include   -I/epics/support/pmac/include    -I/epics/epics-base/include/compiler/gcc -I/epics/epics-base/include/os/Linux -I/epics/epics-base/include   -I/epics/support/pvxs/include   -I/epics/support/sequencer/include  -I/epics/support/iocStats/include/os/Linux -I/epics/support/iocStats/include   -I/epics/support/sscan/include  -I/epics/support/autosave/include/os/Linux -I/epics/support/autosave/include            -c ../TS02K-MO-IOC-01Main.cpp
/usr/bin/g++ -o TS02K-MO-IOC-01  -L/epics/ts02k-motion/lib/linux-x86_64 -L/epics/epics-base/lib/linux-x86_64 -L/epics/support/asyn/lib/linux-x86_64 -L/epics/support/busy/lib/linux-x86_64 -L/epics/support/calc/lib/linux-x86_64 -L/epics/support/motor/lib/linux-x86_64 -L/epics/support/pmac/lib/linux-x86_64 -L/epics/support/pvlogging/lib/linux-x86_64 -Wl,-rpath,/epics/ts02k-motion/lib/linux-x86_64 -Wl,-rpath,/epics/epics-base/lib/linux-x86_64 -Wl,-rpath,/epics/support/asyn/lib/linux-x86_64 -Wl,-rpath,/epics/support/busy/lib/linux-x86_64 -Wl,-rpath,/epics/support/calc/lib/linux-x86_64 -Wl,-rpath,/epics/support/motor/lib/linux-x86_64 -Wl,-rpath,/epics/support/pmac/lib/linux-x86_64 -Wl,-rpath,/epics/support/pvlogging/lib/linux-x86_64          -rdynamic -m64         TS02K-MO-IOC-01_registerRecordDeviceDriver.o TS02K-MO-IOC-01Main.o    -lcalc -lpmacAsynMotorPort -lbusy -lsoftMotor -lmotor -lpowerPmacAsynPort -lasyn -lpvlogging -ldbRecStd -ldbCore -lca -lCom
Installing created executable ../../../bin/linux-x86_64/TS02K-MO-IOC-01
mkdir ../../../bin
mkdir ../../../bin/linux-x86_64
make[2]: Leaving directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/src/O.linux-x86_64'
make[1]: Leaving directory '/epics/ts02k-motion/TS02K-MO-IOC-01App/src'
make -C iocBoot/iocTS02K-MO-IOC-01 install
make[1]: Entering directory '/epics/ts02k-motion/iocBoot/iocTS02K-MO-IOC-01'
perl -CSD /epics/epics-base/bin/linux-x86_64/makeMakefile.pl O.linux-x86_64 ../../..
mkdir -p O.Common
make -C O.linux-x86_64 -f ../Makefile TOP=../../.. \
    T_A=linux-x86_64 install
make[2]: Entering directory '/epics/ts02k-motion/iocBoot/iocTS02K-MO-IOC-01/O.linux-x86_64'
Installing created executable ../../../bin/linux-x86_64/../stTS02K-MO-IOC-01.sh
make[2]: *** No rule to make target '../../../bin/linux-x86_64/stTS02K-MO-IOC-01.boot', needed by 'inc'.  Stop.
make[2]: Leaving directory '/epics/ts02k-motion/iocBoot/iocTS02K-MO-IOC-01/O.linux-x86_64'
make[1]: *** [/epics/epics-base/configure/RULES_ARCHS:58: install.linux-x86_64] Error 2
make[1]: Leaving directory '/epics/ts02k-motion/iocBoot/iocTS02K-MO-IOC-01'
make: *** [/epics/epics-base/configure/RULES_DIRS:85: iocBoot/iocTS02K-MO-IOC-01.install] Error 2
root ➜ /epics/ts02k-motion (epics7 ✗)

```

I need a rule for the creation of stTS02K-MO-IOC-01.boot 
I did not know there was a target 'inc' ....
