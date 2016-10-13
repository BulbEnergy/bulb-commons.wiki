```
The Auth0 export is generated as a large (10M+) CSV file. That generation process takes a while, so once the process is triggered you have to wait for it to 
complete. 

You can start the generation process by entering this URL: https://api.bulb.co.uk/admin/auth0export (it is not revealed, but there's no authentication yet).
 The file is generated on-demand but no more than one per 4 hrs. Usually the generation process takes around 30mins, so just refresh the page in order to 
check if the result is available.

Here is the code that generates single line of the report: 
https://git.nbcdn.io/agency/BulbEnergy-API/blob/79c7631b4829c98b2e76f2622006ffa2a2b13c7c/src/BulbEnergy/Api/Admin/Service/Auth0Scrapper.ts

Raw data acquisition is made by abstract class `AbstractAuth0Scrapper`, and usually you don't need to modify this one.
```