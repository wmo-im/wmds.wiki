# Use Cases and Recommendations

The WMO Codes Registry is designed to provide immutable URLs that users and systems can rely on. In general, a term or a registry should **never be removed**! However, when necessary, this guidance should be followed. 

| Use Case | Recommendation| Status of original entry  
|-------|--------------|--------|
| Entry needs typographical edits or additional information to add and the notation does not change  | edit entry | Stable
| Entry needs updates and the concept remains the same, but edits will change the 'notation' that becomes part of the URL | supersede with new entry | Superseded
| Entry needs edits _and_ the fundamental concept or definition changes  | keep entry and create a new entry with new concept| Stable
| Entry is too broad and needs to be broken up into more precise terms  | keep entry and create new more precise terms (it is impossible to supersede one entry by many)| Stable or Retired
| Multiple entries are too narrow and there needs to be a broader term | supersede multiples entries with one entry | Superseded
| Two entries represent the same concept | supersede one of them with other | Superseded
| Entry is no longer relevant and there is no substitute  | change status to retired | Retired
| Entry is _obviously_ wrong or is an error and there is no substitute  | change the status to invalid (this should be very rare)| Invalid  

# WMO Codes Registry Details
## Status Values 

| Label | Status       | Application                       |   
|-------|--------------|-----------------------------|  
| ![](https://user-images.githubusercontent.com/5168866/108332565-374f1d00-71d0-11eb-969a-f8e31efdeca0.png)| submitted | for initial inclusion of a term or registry, not used in production registry | 
| ![](https://user-images.githubusercontent.com/5168866/108332095-b8f27b00-71cf-11eb-9d92-c3392c27088b.png)| experimental | not yet approved or operational | 
| ![](https://user-images.githubusercontent.com/5168866/108332298-ec350a00-71cf-11eb-934e-0e5719e36290.png)| stable | approved and operational | 
| ![](https://user-images.githubusercontent.com/5168866/108332988-b6dcec00-71d0-11eb-9f37-9e8476a753cd.png) | superseded | remains in registry, visible to public, URL provides link preferred term or registry |
| ![](https://user-images.githubusercontent.com/5168866/108332753-72e9e700-71d0-11eb-96db-f232e2ad7257.png)| retired | remains in registry, visible to public with label | 
| ![](https://user-images.githubusercontent.com/5168866/108332393-08d14200-71d0-11eb-912f-20395d894acf.png)| invalid | remains in registry, not visible to public, URL returns a 404 | 

## Actions
1. Edit 
   * administrator runs a program to programmatically add or update from GitHub (don't use the UI edit function manually!)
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
   * **Not recommended** - results in hard removal of content and the URL returns a 404 
   * programmatic updates do not delete anything, manual action only  

### Preparation of branches

Case: Entry is considered "invalid" ==> remove entry from table  

Case: Entry is considered "retired" ==> remove entry from table  

Case: Entry is superseded by another entry ==> remove entry from table and include the superseded entry in the file `superseded.txt`  
    Example:  
> `URL from, URL to`  
> `https://codes.wmo.int/wmdr/ObservingMethodAtmosphere/326,https://codes.wmo.int/wmdr/ObservingMethodAtmosphere/183`

