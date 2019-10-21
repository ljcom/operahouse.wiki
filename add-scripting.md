You can create your custom stored procedure before/following the event like saving, deleting, submitting/executing approval, rejecting/forcing close and also viewing browse/form.

## doc.[code]_save_before
* format: @hostGUID uniqueidentifier, @GUID uniqueidentifier, @parentKey uniqueidentifier, [all editable fields], @msg nvarchar(max) output
* Fields: should be optional. Example: @itemName nvarchar(max)=null

## doc.[code]_save after
* format: @hostGUID uniqueidentifier, @guid uniqueidentifier, @parentKey uniqueidentifier, @isupdate bit, @reload bit=0 output
* @reload can be used to refresh the browse list after multiple insert or deleting certain list. 

## doc.[code]_save preview
* format: @hostGUID uniqueidentifier, @GUID uniqueidentifier, @parentKey uniqueidentifier, [all editable fields], @preview int
* Fields: should be optional. Example: @itemName nvarchar(max)=null
* @preview should bigger than 0. For @preview=1, will be used one after display completed. @preview>1, will be used in selected fields. You need to add at infomation in column about preview number
* Result: result should be generated in xml format without bracket `<message>`. Example:
`  <ContentDate>1/1/2000</ContentDate>`
`  <ContentUpload display="hide" />`

 
## doc.[code]_delete_before
## doc.[code]_delete_after
* format: 
## doc.[code]_execute_before
* format: 
## doc.[code]_execute_after
* format: @hostGUID uniqueidentifier, @GUID uniqueidentifier, @reload bit=0 output
* @reload can be used to refresh the list after multiple insert or deleting certain list. 
## doc.[code]_force_before
* format: 
## doc.[code]_force_after
* format: 

## doc.[code]_browse_before (proposal)
## doc.[code]_form_before (proposal)


