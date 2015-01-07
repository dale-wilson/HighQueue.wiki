# Dependencies
HighQueue depends on
* MPC V4.1 or later. (http://www.ociweb.com/products/mpc)
    * Used to create the build projects
* Boost Test (any recent version) (http://www.boost.org/)
    * Used in functional and performance testing.  Not needed by the HighQueue library itself.
    * Follow the instructions on the boost site for building the boost libraries.  You probably want the address-model=64 option on the b2 command.
* A modern C++ compiler that implements the C++11 standard.
    * VisualStudio 12 (2013) works.
    * gcc 4.7.2 works.

#Initial Preparation.
There is a setup script (setup.cmd for Windows, setup.sh for linux, et al.) that sets up the build environment.  You should make a copy of this script (I call my copies s.cmd or s.sh) and edit it to indicate where MPC and BOOST can be found.

You only need to do this once, but you need to run the edited setup file every time you begin development work on HighQueue.  You do not need the setup script to *use* the HighQueue library.

If you prefer you could set the necessary environment variables permanently.
   On Windows: use the Computer|Properties|Advanced Settings|Environment screen.
   On Linux use the .bashrc script in your home directory.

#To Build the HighQueue library.
  * cd to the home directory for the HighQueue project (where the setup script can be found)
  * Run the edited copy of the setup command.  
     * If you are on linux be sure to source the command (i.e. ". ./s.cmd) 
  * Run the mpc command (mpc.cmd on Windows, mpc.sh on linux)
  * On Windows type "HighQueue.sln" to start visual studio
     * Starting from the command line ensures that the necessary environment variables are set.
  * On Linux type "make".


