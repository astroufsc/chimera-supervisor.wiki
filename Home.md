Welcome to chimera-supervisor wiki!
======================

This is a chimera module that enables robotization of chimera-powered observatories. Chimera is an open source observatory control system (OCS), entirely written in python. For more information on chimera and how to use it, visit the project page [here](https://github.com/astroufsc/chimera).

The module contains two controllers; supervisor and robobs. The first controller is responsible for taking care of the observatory. When configured, it will watch for weather conditions, open and close the dome at the specified time, schedule calibrations and observations. The second module works together with chimera's scheduler to execute observing programs. 

In this wiki we gather information on how to install, configure and develop for this module to run an autonomous observatory. 


Usage
-----


