9/17/18 - Eugenia started to put together instruction page

HNET: Main page with map and site/push status

Sites: Public page with pull down menu of sites - 5 minute data 

HNET Sites: Private page with pull down menu of site.  10 sec data and 5 minute aggregates that can be edited

Composites:

Data Management: 

Admin:

About:  Site location, site picture, ect.



## Site Set-up
Go to **Admin** and on the left side menu click on **LiveSites** and select **New**

### Set up at the computer end
* The folder HNET should be included in the C drive.
The Push_Data batch file need to reflect the specific site name.  The bolded c below represents the drive the data is located on.  C: for most sites, D: for high schools.
XXXX_DAQData should represent the site name

echo C:\HNET\rsync -avz --no-iconv --chmod=ugo=rx --timeout=10 --password-file=/cygdrive/c/HNET/rsync.secret /cygdrive/**c**/DAQFactory/Data/* hnetdata@hnet.uh.edu::incoming/current/**UHCBH_DAQData** >> %OUTFILE%

C:\HNET\rsync -avz --no-iconv --chmod=ugo=rx --timeout=10 --password-file=/cygdrive/c/HNET/rsync.secret /cygdrive/**c**/DAQFactory/Data/* hnetdata@hnet.uh.edu::incoming/current/**UHCBH_DAQData** >> %OUTFILE





## Data Pushing to TCEQ
* Channel Activity:  Active= Data pushes to TCEQ    Inactive= Data does not pushes to TCEQ but still shows in our website for editing and viewing.
