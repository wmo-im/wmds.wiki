The WMO Codes Registry is designed to provide immutable URLs that users and systems can rely on. In general, **we should never consider removing a term or a registry**. However, when necessary, this guidance should be followed. 


## Registry Status Values 

| Label | Status       | Usage                       |   
|-------|--------------|-----------------------------|  
| ![](https://user-images.githubusercontent.com/5168866/108332565-374f1d00-71d0-11eb-969a-f8e31efdeca0.png)| submitted | for initial inclusion of a term or registry, not used in production registry | 
| ![](https://user-images.githubusercontent.com/5168866/108332095-b8f27b00-71cf-11eb-9d92-c3392c27088b.png)| experimental | not yet approved or operational | 
| ![](https://user-images.githubusercontent.com/5168866/108332298-ec350a00-71cf-11eb-934e-0e5719e36290.png)| stable | approved and operational | 
| ![](https://user-images.githubusercontent.com/5168866/108332988-b6dcec00-71d0-11eb-9f37-9e8476a753cd.png) | superseded | remains in registry, visible to public, URL provides link preferred term or registry |
| ![](https://user-images.githubusercontent.com/5168866/108332753-72e9e700-71d0-11eb-96db-f232e2ad7257.png)| retired | remains in registry, visible to public with label | 
| ![](https://user-images.githubusercontent.com/5168866/108332393-08d14200-71d0-11eb-912f-20395d894acf.png)| invalid | remains in registry, not visible to public, URL returns a 404 | 

## Registry Actions
1. Edit 
   * administrator runs a program to programmatically add or update from GitHub, this action is not used manually in the UI
   * new codes get a status of experimental
   * status of updated codes do not change 
1. Set status
   * administrator uses UI to change status 
   * submitted ==> experimental, stable, or invalid
   * experimental ==> stable, invalid, or retired   
   * stable ==> invalid, retired, or superseded
   * superseded ==> invalid
   * retired ==> invalid
   * invalid ==> cannot change or reverse
1. Delete
   * **Not recommended**
   * programmatic updates do not delete anything, manual action only  
   * Results in hard removal of content and URL returns a 404 