#Purpose

The purpose of the herein presented activity is to merge the [Web Database](https://github.com/stefanosts/reporting/wiki/Web-Database-Runs) with the latest publicly available [EEA database](http://www.eea.europa.eu/data-and-maps/data/co2-cars-emission-10), in order to use and assign registration numbers available at the latter, to each single record of the former.  

#Methodology

Two different methodologies have been used:

1. The first, is based on merging the two databases on **groups of data with the same range of vehicle mass and CO2 emissions**. This methodology has been used and is analytically described in the following two papers:

   * [The change in the average European CO2 emissions from passenger cars due to the introduction of the WLTP. A Monte Carlo analysis based on CO2MPAS.](http://docs.trb.org/prp/16-5130.pdf)

   * **A simulation based approach for supporting CO2 reduction policies for light duty vehicles. A case study on WLTP introduction.**; under review for publication in the _Transportation Research Procedia, 2017_.

2. The second, is based on a more "sophisticated" approach, using **string matching and clustering algorithms**, and tries to group together all records of both databases which refer to each individual vehicle on the market. The on-going work is provided and described on the relevant **ipython notebook** [here](https://gist.github.com/stefanosts/ec13e20102104ceab3712eefaa8e3b2f), while the raw files of the on-going work are available on dropbox [here](https://www.dropbox.com/sh/lxgyirq32vvelns/AACsI6PVEPhp_fryK1qWvEusa?dl=0).

#Results

To be filled.