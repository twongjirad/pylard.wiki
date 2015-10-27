
The OpDetDisplay window can be used to plot information related to the MicroBooNE optical information.  The goal is to provide an interface that will allow different types of data formats to display on the various canvases. For a description of the various canvases see the OpDetDisplay wiki page. Here we focus on how one gets information onto those canvases.

For examples of how this is suppose to be done see:

* pylardata/rawdigitsopdata.py: This is a tree with a list of waveforms
* larlite_interface/larliteopdata.py: This is an interface to optical information packed in a larlite file

## OpDataPlottable abstract base class

### Data

All data should inherit from the class OpDataPlottable found in pylardata/opdataplottable.  This class is an abstract base class, which means that an implementation must have certain functions and also register itself. For more info on an ABC go [here](https://pymotw.com/2/abc/).

The point for this somewhat restrict definition is to ensure that the OpDetDisplay gets certain information it wants.  

What the user is required to provide:

* event information:
    * self.event
    * self.run
    * self.subrun
* beam waveform data:
    * to be stored in the beamwfmvec object self.beamwaveforms
    * use self.beamwfms.addWaveform( ch, slot, trigtime, wfm )
* cosmic discriminator waveforms:
    * to be stored in the CosmicDiscVector object (in pylard/cosmicdisc.py) self.cosmics
    * the above is a container around a class meant to store the waveform, CosmicDiscWindow
    * use self.cosmicwfms.addWaveform( CosmicDiscWindow( wfm, slot, ch, time ) )

The user can also provide optional data:

* a graph to plot on the waveform plot:
    * make a UserWaveformData( t, v, slot, ch, default_color=(255,255,255,255), highlighted_color=(whatever cyan is) )
    * add it to the display as self.userGraphs( UserWaveformData( ... ) )

### Methods

The OpDetDisplay will call opdata.gotoEvent( event, run, subrun ) when it wants a specific event. When the user wants the next event, OpDetDisplay will call opdata.getNextEntryID() and expect that opdata.run, opdata.subrun, opdata.event will be filled.

Note that OpDetDisplay will call getNextEntryID() to load the first event.


### HACK ALERT

    Traceback (most recent call last):
       File "run_example.py", line 52, in <module>
          det = prestonbox()
       File "/home/nudot/chroma_uboone/prestonbox/prestonbox.py", line 17, in __init__
          super(prestonbox,self).__init__( "prestonbox", "prestonsBox.dae" )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux x86_64.egg/chroma/importgeo/uservg4daegeo.py", line 26, in __init__
       DAENode.parse( daefile, sens_mats=[] )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux-x86_64.egg/chroma/g4daenode/g4daenode.py", line 285, in parse
       cls.parse_extra_surface( dae )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux-x86_64.egg/chroma/g4daenode/g4daenode.py", line 305, in parse_extra_surface
       assert extra is not None
    AssertionError