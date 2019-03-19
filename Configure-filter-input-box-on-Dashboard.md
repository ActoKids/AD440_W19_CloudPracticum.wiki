### Configuring the filter input box

**Library**
- You must download the [fuse.js](https://fusejs.io/) library (this assists with filtering the data)
- Run the following command: `npm install fuse.js --save`
- Import library into `GetEvent.js` as such:
`import 'Fuse' from 'fuse.js';`

**Summary**
* The filter box appears on the Dashboard 
* Results will include an event that is both Active (not already passed) Approved (by Super Admin)
* Search options include two unique identifiers: Activity Type and Disability Type (see [Bug #109](https://github.com/ActoKids/AD440_W19_CloudPracticum/issues/109): Filter options to search for more info)
* The search bar is "dynamically" searched meaning that as a user types, results will populate quickly by each letter that is found in common.
* The dynamic search ensures that results appear automatically meaning that no "submit" or enter keys are needed in order to perform the search
- To reload page simply click the "X" clear button and all events reappear (original list reloads)

![](https://github.com/coultergeist/Acto-Kids/blob/master/Screen%20Shot%202019-03-18%20at%208.49.46%20PM.png)

**How the filter is implemented**
- A `filterFunction` was created in the `GetEvent.js` file incorporating a `for loop` to perform the search
- Activity Type (a string) is assigned the `toLowerCase()` methods which ignore user anomalies while still producing the correct results
- Disability Type (an array) was also filtered by 

**Moving Forward**
* Be aware that the more expansive the `filterFunction` becomes the greater the performance suffers, regardless of the program or language used. 
 