Defects as of 8/30/20

### Issue 1 
**POST/posts route is not working properly**
* Expected: Create posts
* Actual: Endpoint returns '200', but a post is not created

**Solution**
* Issue was likely due to premature implementation of the 'withAuth' middleware. The POST route was actually redirecting the user to the login page, which was deemed a "success". Removing this middleware allows posts to be created as expected. 
* The plan will be to reinstate the 'withAuth' middleware once the front end form to add posts has been finalized so that the end-to-end flow of an authenticated user creating a post can be completed.

***

### Issue 2 
**Issues with eventListeners on dashboard-self.js**
* eventListeners throw console errors due to elements being 'undefined'

**Solution**
[TBD]

***


### Issue 3 
**Navigation issues**
* Expected: [insert details]
* Actual: [further details]

**Solution**
[TBD]
***

### Issue 4 
**"Fam creation" button does not redirect properly**
* Expected: User is redirected to root after creating a Fam
* Actual: A '?' is appended to the URL

**Solution**
* A new 'fam' table record was actually not being created. 
* We weren't hitting the 'fetch' properly because the generatedFamKey was actually 'undefined'. Although we were creating a famKey, we weren't grabbing it from the <p> tag. A lesson in the important difference between .value and .textContent!
* Once that was resolved, the variable wasn't actually being properly called to use the generatedFamKey to create a new 'fam' record.
The flow worked as expected once the post route was updated from this:
  `Fam.create({
    famKey: req.body.famKey
  })`
to this:
  `Fam.create({
    famKey: req.body.generatedFamKey
  })` 



***

### Issue 5
**Image upload issues**
* Expected: Images can be attached and uploaded
* Actual: Images are not being stored as expected

**Solution**
[TBD]