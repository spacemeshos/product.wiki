# Full Node Operational Requirements
Note that the requirements below are tentative and subject to change pending further testing.
 
#### Minimum System Requirements 
- Desktop computer with modern Intel or AMD multi-core CPU (2 or more cores)
- 4GB RAM
- 150GB free space on a magnetic hard-drive or SSD drive (1)
- An always on unmetered broadband Internet connection
- OS X, Windows 10, or Linux
- Internet connection speed. Download: TBD mbps. Upload: TBD mbps
- Configuration to accept incoming Internet connections to a port

#### Supported Linux Distributions
- The `Spacemesh App` software distribution which includes the full node, a GUI wallet and a full node dashboard is an Electron App. Electrons apps are supported on Ubuntu 12.04 and newer, Fedora 21 and Debian 8. [Additional Info](https://electronjs.org/docs/tutorial/support)
- You can still run a full node and sue a wallet if you are running another flavor of Linux which doesn't support 'Electron Apps`. On such a system, you can install the `Full Node Linux Distro` which includes the full node and a CLI wallet, or build and run the full node and CLI wallet from source

#### Recommended System Requirements
- A modern AMD or Nvidia GPU with OpenCL support (2)
- 16 GB RAM
- 4 or more CPU cores
- Internet connection speed. Download: TBD mbps. Upload: TBD mbps.

#### Operational Requirements 
1. As long as a user's system and configuration meet the recommended system requirements, the Full Node use of CPU should be limited during normal operation (post the initial setup phase) to one CPU core
2. By default, not all GPU cores should be used during the setup phase, so the user is able to use its PC for playing games.

(1) Subject to change pending further testing
(2) A modern GPU considerably reduces a Spacemesh full node setup time. It is possible to setup a Spacemesh full node on a system without a GPU, but in this case, the setup phase will take up to x100 longer than with the same system with a GPU supporting OpenCL

#### POST Setup Requirements
1. POST setup phase should use the PC's GPU as it the most efficient way to perform the setup work, with at least x10 improvement over a CPU implementation

