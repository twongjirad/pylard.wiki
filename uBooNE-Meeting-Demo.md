### Installation

Do you have ROOT, PyQt4?

Install pip and virtualenv

get the repo

    git clone https://github.com/twongjirad/pylard.git

make a new directory and virtual env

    mkdir pylardemo
    cd pylardemo
    virtualenv --system-site-packages env
    source env/bin/activate

go back to pylard directory

    python setup.py install


### Looking at MC/Data

#### LArLite

return to pylardemo folder. download MC file

    rsync -av --progress [username]@uboonegpvm03.fnal.gov:/uboone/data/users/tmw/pylard_demo_files/larlite_mcchargedpi_sample.root .

run pylard with larlite file

first start up your larlite environment

    cd [larlite folder]
    source config/setup.sh

then run the viewer

    cd pylardemo
    cp [pylard folder]/view_larlite.py .
    python view_larlite.py larlite_mcchargedpi_sample.root

#### RawDigitsWriter File

if not a larlite user. use output of LArSoft module, uboonecode/uboone/RawData/util/RawDigitsWriter_module.cc

    rsync -av --progress [username]@uboonegpvm03.fnal.gov:/uboone/data/users/tmw/pylard_demo_files/mc_piplus_rawdigits.root .

    cd pylardemo
    cp [pylard folder]/view_opdata.py .
    python view_opdata.py mc_piplus_rawdigits.root

#### Data

download data file. output from uboonecode/uboone/RawData/util/RawDigitsWriter_module.cc

    rsync -av --progress [username]@uboonegpvm03.fnal.gov:/uboone/data/users/tmw/pylard_demo_files/pmtrawdigits_run3566.root .


#### Install Tips Mac OSX

Don't have most packages?  Get them with [MacPorts](https://guide.macports.org/#installing.macports)

Get ROOT

    sudo port install root5 +python27 +x11

Get PyQt4 (and Qt4)

    sudo port install py27-pyqt4

To remove Mac Ports Software:

    rm -rf /opt

(add sudo to front in order to get this command to actually work)

