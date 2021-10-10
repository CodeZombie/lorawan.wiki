### NS3 setup and installation
These steps need to be performed either in a Linux environment or within the Linux Subsystem for Windows.\
These steps may require you to install some linux/python packages. Install any of the required packages as it asks you to.\
The following link contains more detailed information about required packages: [nsnam.org/wiki/Installation](https://www.nsnam.org/wiki/Installation)

1. Choose/create a directory you want your ns-3 folder to exist within and cd into it.
2. Run `git clone https://gitlab.com/nsnam/ns-3-allinone.git`
3. This will create a folder called `ns-3-allinone`. Cd into it.
4. Run `./download.py -n ns-3.35`. This will download the latest ns3.
5. Cd into the new `ns-3.35` folder.
6. Cd into the `contrib` folder.
7. Run the following command. `git clone https://github.com/CodeZombie/lorawan.git`. This will include the lorawan library in your ns3 install.
8. Now let's configure the ns3 build tool. `cd ../..` to return to the `ns-3.35` folder. 
9. Run `./waf configure --enable-examples` and then `./waf build --enable-examples`. This will take some time.
10. When that's finished, you can run `./waf --run "research-example"` to run one of the simulations.