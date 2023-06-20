1. Register for an account on [https://urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov)https://urs.earthdata.nasa.gov/. In order to create a profile, you will be prompted to provide a username, password, email address, and data about your title/role/institution. You'll receive an e-mail asking you to confirm account activation, don't forget to click on the link in that e-mail to fully activate your account!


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