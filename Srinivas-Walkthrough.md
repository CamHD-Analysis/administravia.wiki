Aaron and Srinivas try to get him set up, these are the pain points.


* Install Anaconda and git

* Set up environment in Conda:   `conda create --name camhd` then `source activate camhd`

* Created SSH key and added to Github account

* Cloned camhd_motion_metadata

* Get pycamhd-lazycache and pycamhd-motion-metadata

* cd pycamhd-lazycache; pip install -e .

* go to camhd_motion_metadata

* try `python scripts/make_regions_proof_sheet.py RS03ASHS/PN03B/06-CAMHDA301/2016/01/01/CAMHDA301-20160101T*regions.json`


* Start Lazycache in Docker image name 'amarburg/lazycache_prod'.  Expose port 8080 to port 8080 (we used Kitematic, could also use command line)

* Run region analysis:  `python scripts/make_regions_files.py RS03ASHS/PN03B/06-CAMHDA301/2016/01/01/CAMHDA301-20160101T030000Z_optical_flow.json --force --lazycache-url http://localhost:8080/v1/org/oceanobservatories/rawdata/files/`

