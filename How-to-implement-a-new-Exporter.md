You have to consider following parts for implementing of an Exporter:

1. Writing your Exporter
2. Register your Exporter 
3. Get your Exporter into the *MSML core*

**Attention** This is a draft until issues [5](https://github.com/CognitionGuidedSurgery/msml/issues/5) and [7](https://github.com/CognitionGuidedSurgery/msml/issues/7) are solved. 
 
## Writing your Exporter

You should start by deriving from `Exporter` class. It provides the default functionality for the variable resoltuion (`Exporter.lookup`) and slot linking (`Exporter.link`, `Exporter.gather_inputs`).
The function `Exporter.evaluate_node` provides an easy access for variables in the `Memory`.

Normally you only need to override:

```python
    def render(self):
        """Builds the File (XML e.g) for the external tool"""
        pass

    def execute(self):
        "should execute the external tool and set the memory"
        pass
```

* In `self.render()` you should create the export file (e.g. Abaqus: *.inp, Sofa: *.scn).  The function can access the current executor (`self._executor`), the memory (`self._memory`) and the MSML file object (`self._msml_file`).
* In `self.execute` you should call the external program and set the requested result into Memory (`self._memory`)

## Register your Exporter 

There are to choices for providing Exporters for the command line interface (`--exporter, -e` option).
The module `msml.exporter` provides the global register `__REGISTER`. 

### Choice 1: Exporter in MSML Core

Exporter that are deliviered with `MSML core` can be inserted in the `__REGISTER` directly:

1. Import module/class in `src/msml/exporter/__init__.py`
2. Add entry to dictionary `__REGISTER` (L51) with name and constructor. 

Please see the notes below for adding an Exporter to the *MSML core*

### Choise 2: Exporter not in MSML

If your exporter is not available in *MSML* you can embbedd him with your *user file* (normally `~/.config/msmlrc.py`, can be changed on command line).

In the rc file you can import your exporter and register it:

```python
# msml rc file: ~/.config/msmlrc.py
from yourpackage import yourexporter
from msml.exporter import register_exporter

register_exporter("yourexporter",  yourexporter)
```

## Get your Exporter into the *MSML core*

Following requirements are needed for inclusion of your Exporter:

1. source code under gplv3 with preamble from *MSML*
2. Variables with `__author__ = "Name <email>"`, `__version__` and `__date__`

The Exporter should only use plain python with minimal use of libraries.

You can submit your code per E-Mail, Issues or Pull Request. 
A grant of write access is possible. 



