# Format: 
* url format: (url)/ophcore/api/default.aspx?mode=(mode)&code=(code)[&guid=(guid)][&no=(no)][&refno=(refno)][&id=(id)][&hostguid=(hostguid)]
* no, refno, id is set in primarycol. 

# Mode List:
## signin:
### Parameter: 
* (form) userid=
* (form) pwd=
### Example:
`<sqroot>`
`<userGUID></userGUID>`
`<hostGUID>2101b68f-1a81-4424-ba54-9cd9b567ab56</hostGUID>`
`</sqroot`>
## account:
Example:
`<sqroot>`
`<hostGUID>2101b68f-1a81-4424-ba54-9cd9b567ab56</hostGUID>`
`<code>MoCUST</code>`
`<env>sls</env>`
`<themeFolder>themeONE</themeFolder>`
`<themePage>tab</themePage>`
`<needLogin>False</needLogin>`
`<signInPage>login</signInPage>`
`<GUID/>`
`<userName/>`
`</sqroot>`
## browse: 
### Parameter:
* (form) sqlFilter
* (form) sortOrder
* (form) stateId
* (form) bPageNo
* (form) bSearchText

## view/form:
### Parameter: None

## save and Preview:
### Explanation: 
* save will send data to server and store in database. Preview will send data to server BUT not store, only send back some information to instruct the browser show or hide some fields.

### Parameter: 
* (form) all forms fields
* flag = 0 (save), 1, 2, 3, ...

## function:
### Explanation: 
* Include in function: delete (temporary delete), restore (restore delete), wipe (permanent delete), execute, force (reject or close), reopen (cancel close), custom (name it as you want)

### Parameter:
* cfunction: name of function: delete, execute, force, ...
* cfunctionList: list of guid
* approvaluserguid: adhoc approval
* pwd: adhoc password

## signout: 

## Parameter: none
 