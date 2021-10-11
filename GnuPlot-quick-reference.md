To print the location of all end-nodes:

	std::ofstream locationFile;
	locationFile.open ("endDeviceLocations.txt");
	for (NodeContainer::Iterator j = endDevices.Begin (); j != endDevices.End (); ++j)
	{
		Ptr<MobilityModel> mobility = (*j)->GetObject<MobilityModel> ();
		Vector position = mobility->GetPosition ();
		locationFile << position.x << " " << position.y << std::endl;
	}
	    
this will generate a 'endDeviceLocations.txt' file containing x y coordinates of every end-node.
To display this run:

	gnuplot
	plot 'endDeviceLocations.txt'


if you have multiple files of data, you can use something like this:

	plot 'gatewayLocations.txt' using 1:2 title "Gateways", 'endDeviceLocations.txt' using 1:2 title "End Nodes"
	
you may need to zoom out a lot to see the data.


you can append some text data to the third column of any of the datasets and then run the following to have it displayed:

	plot 'gatewayLocations.txt' using 1:2:3 with labels title "Gateways", 'endDeviceLocations.txt' using 1:2:3 with labels title "End Nodes"

## Automation.
Let's create a file called `generate_graphs.sh` in your `ns-3.35` folder. Assuming you have a `dat_output` folder with all your .dat files in it, paste the following script into your sh file:

	#!/bin/bash
	cd dat_output;\
	gnuplot -e "\
	set terminal png size 1024,1024;\
	set output 'device_locations.png';\
	plot 'gatewayLocations.dat' using 1:2 title 'Gateways', 'endDeviceLocations.dat' using 1:2 title 'End Nodes';\
	quit";\
	cd ..

Now let's give this file execution permission

	chmod +x generate_graphs.sh

now you can execute this script right after running your simulation and it'll generate some nice pngs for you in your dat_output folder:

	./generate_graph.sh