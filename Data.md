# Downloading Datasets from Earthdata

## Shell Script (More Time-Consuming; doesn't require python) 
1. Register for an account on [https://urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov). In order to create a profile, you will be prompted to provide a username, password, email address, and data about your title/role/institution. You'll receive an e-mail asking you to confirm account activation, don't forget to click on the link in that e-mail to fully activate your account!


$~~~~$


2. Locate the dataset you would like to download on [https://search.earthdata.nasa.gov/](https://search.earthdata.nasa.gov/) and click on it. Once selected, press the green "Download Data" button. 

$~~$
<img src="https://i.ibb.co/NNKgzzQ/Screen-Shot-2023-06-20-at-3-00-37-PM.png"  width="50%" height="50%">

$~~~~$

3. Wait until the download is 100% ready. 

$~~$
<img src="https://i.ibb.co/Qbj93ts/Screen-Shot-2023-06-20-at-3-01-12-PM.png"  width="50%" height="50%">

$~~~~$


4. Click the "Download Script" tab. Create a path on the Remote Directory to store your data. In the desired folder, create a shell (`.sh`) file (called `download.sh`, for example). Copy and paste the provided script into your shell (`.sh`) file. 
$~~$
<img src="https://i.ibb.co/mhCN5vK/Screen-Shot-2023-06-20-at-3-01-29-PM.png"  width="50%" height="50%">


$~~~~$

5. In the terminal, run the command `chmod 777 download.sh` (replace "download" with whatever you named your shell file). This command just allows you to access and run the shell file.  



$~~~~$

6. In the terminal, run the command `./download.sh` (once again, replace "download" with whatever you named your shell file). You will be prompted to type your Earthdata username and password. 

$~~~~$


7. The download will begin! :D 

## Downloading through Podaac (needs python >= 3.7)
1. Register for an account on [https://urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov). In order to create a profile, you will be prompted to provide a username, password, email address, and data about your title/role/institution. You'll receive an e-mail asking you to confirm account activation, don't forget to click on the link in that e-mail to fully activate your account!


$~~~~$

2. Locate the dataset you want to download. Click the download button under Capabilities and jot down the PO.DAAC Data Subscriber code.
For example, the GRACE dataset is located in [GRACE website](https://podaac.jpl.nasa.gov/dataset/TELLUS_GRAC_L3_CSR_RL06_LND_v04#) and the PO.DAAC Data Subscriber code is `podaac-data-subscriber -c TELLUS_GRAC_L3_CSR_RL06_LND_v04 -d ./data/TELLUS_GRAC_L3_CSR_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z`

$~~~~$

3. Now, we can follow the instruction to download the data from [PODAAC's Github page](https://github.com/podaac/data-subscriber). Note the following command works on Macbook, Windows users should consult the Github page for more detail. First, run the following command in terminal `pip install podaac-data-subscriber`. This requires Python >= 3.7.

$~~~~$

4. Run `echo $HOME`, then `pwd`. Make sure the two locations are the same.


$~~~~$

5. Create and write a `.netrc` file by running the following commands at the same location `touch .netrc`, then `nano .netrc`. In the `.netrc` file, you should put in the following information:` machine urs.earthdata.nasa.gov`
    `login <your username>`
    `password <your password>`
The username and password is your login information from [https://urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov).
Then, save and close the file using control+o, enter, and then control+w


$~~~~$

6. Then, download the dataset you want by entering the PO.DAAC Data Subscriber code in step 2 to the terminal. If you want to "download PO.DAAC data once in a while or prefer to do it 'on-demand'", instead of "continuously pulling the latest data from the PO.DAAC archive", change the `subscriber` in the command line to `downloader` and add an end date to the data you want to download. For example, for GRACE data, you can change the command line from `podaac-data-subscriber -c TELLUS_GRAC_L3_CSR_RL06_LND_v04 -d ./data/TELLUS_GRAC_L3_CSR_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z` to `podaac-data-downloader -c TELLUS_GRAC_L3_CSR_RL06_LND_v04 -d ./data/TELLUS_GRAC_L3_CSR_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z --end-date 2017-10-19T00:00:00Z`

# Commands to download data 

## CSR 
GRACE CSR 

 podaac-data-downloader -c TELLUS_GRAC_L3_CSR_RL06_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRAC_L3_CSR_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z --end-date 2017-10-19T00:00:00Z

GRACE-FO CSR 

podaac-data-downloader -c TELLUS_GRFO_L3_CSR_RL06.1_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRFO_L3_CSR_RL06.1_LND_v04 --start-date 2018-05-22T00:00:00Z --end-date 2023-06-23T00:00:00Z

## GFZ
GRACE GFZ

podaac-data-downloader -c TELLUS_GRAC_L3_GFZ_RL06_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRAC_L3_GFZ_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z --end-date 2017-10-19T00:00:00Z

GRACE-FO GFZ 

podaac-data-downloader -c TELLUS_GRFO_L3_GFZ_RL06.1_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRFO_L3_GFZ_RL06.1_LND_v04 --start-date 2018-05-22T00:00:00Z --end-date 2023-06-23T00:00:00Z



## JPL 
GRACE JPL 

 podaac-data-downloader -c TELLUS_GRAC_L3_JPL_RL06_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRAC_L3_JPL_RL06_LND_v04 --start-date 2002-04-05T00:00:00Z --end-date 2017-10-19T00:00:00Z

GRACE-FO JPL 

podaac-data-downloader -c TELLUS_GRFO_L3_JPL_RL06.1_LND_v04 -d ~/remoteData/GRACE/TELLUS_GRFO_L3_JPL_RL06.1_LND_v04 --start-date 2018-05-22T00:00:00Z --end-date 2023-06-23T00:00:00Z

# Datasets & Technical Notes 

## GRACE & GRACE-FO 

+ GRACE goes until Oct 2017; GRACE FO starts in May 2018 
+ After 2018, they shut the accelerometer off on one of the satellites, resulting in degradation of data quality. 
+ There are 3 processing centers and the documentation suggests averaging all three. 

Questions with GRACE data: 

* What's the difference between Mascon solution data and spherical harmonic solution?
  - Spherical harmonic solutions are used to account for the Earth not being perfectly spherical and oblate. Mascon solutions bin the 
    earth into a grid and by binning you can get more precise measurements within the bin. So use mascon data for more granular analysis. Because mascon solution and spherical harmonic solutions use different models with different assumptions, use the mascon solution for Hydrology applications. More details on [site](https://grace.jpl.nasa.gov/data/choosing-a-solution/)

* When should we apply the gain factor?
  - The mascon solutions use 3 degree resolution of mass concentration blocks as a starting point to derive surface mass. To get finer resolution, they applied a hydrology model at 0.5 degree resolution and derived a set of global gain factors. This gain factor should be applied to data over land. It is not suitable to be used for mountain glaciers or ice sheets. 
  - More official documentation on the gain factors and instructions on how to apply them can be found [here](https://grace.jpl.nasa.gov/data/get-data/jpl_global_mascons/). A step by step use case of using mascon solutions and applying gain factors can be found in the Appendix A section (starting on page 44) of the [user handbook](https://deotb6e7tfubr.cloudfront.net/s3-edaf5da92e0ce48fb61175c28b67e95d/podaac-ops-cumulus-docs.s3.us-west-2.amazonaws.com/gracefo/open/docs/GRACE-FO_L3_Handbook_JPL.pdf?A-userid=None&Expires=1689206453&Signature=dA7-n3M4RBHPOKqnq5fLuHViTQMSNvaiggKD5xOT4IlTH91jswki8b9viLYAemwFA1w-Vf4~mTUpf2j2Ts9we0B0f0PS0-GiQv3-CkFbMBVDIclOQpk44GbPzqTmOYAYOjaIs9Gv3Xjp8Ye-Eq1KM3pnKL3vXhg6JPE4aLW-nh4lKcm7hSRmBf1kZcSGoUhMSAuD5fkpU5JMbOTPUIFOvzHK3tihZfkd4JwKw2fhXtNNc2HrAVxWGWpAAXedF86vPTpb0iHXRpICElJ3egu2CAe8tVf~MdCsFHLv2sCrwB17ES-vhzJFY2s7-pBs4l21BLMjO~6oBVYQYV8Jy5xWdA__&Key-Pair-Id=K353YVLLPST7AQ).
* What does uncertainty mean?

    - From the website: Over land, the formal uncertainty is scaled to roughly match uncertainty estimates that we derive using methods described in [Wahr et al., (2006)](http://dx.doi.org/10.1029/2005GL025305). The provided estimates of uncertainty are regarded to be conservative. Since we implement a Kalman filter in our solution process to link adjacent months together temporally, monthly solutions both at the very beginning and end of the time series have slightly larger uncertainties than monthly solutions in the middle of the time series. 

Other relevant paper: https://agupubs.onlinelibrary.wiley.com/doi/10.1002/2016WR019344 


* How should we think about aggregating over a region？
* Do we still need to average over different processing centers for Mascon data?