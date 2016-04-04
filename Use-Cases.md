# Things

#### US 01.01.01
###  As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.

Use Case Name: AddItem  
Participating Actors: Owner  
Goal: Add an item to the list of loanable items.  
Trigger: Owner taps the "Add" button.  
Precondition: Owner has provided appropriate tags, description and photo.  
Postcondition: On success, the item is viewable from the list of "My items" for the owner and it is searchable in the Item Search tab.  
Basic Flow:
   1. Owner opens app.
   2. From the starting screen, user clicks the "Add item" toolbar.
   3. Upon display, the Owner is presented with three fields to fill in: name, description and photo.
   4. Owner provides values for these fields and taps the "Add" button.
   5. Upon completion, the owner is returned to the starting screen with a new entry in his/her "My items" list.
   6. The new item is added to the system.


#### US 01.02.01
###  As an owner, I want to view a list of all my things, and their descriptions and statuses.

Use Case Name: ViewingMyItems  
Participating Actors: Owner  
Goal: See a list of owners items.  
Trigger: Upon opening the app.  
Precondition: Owner has downloaded the app and has an account. 
Postcondition: Owner sees a list of his items  
Basic Flow:  
   1. Owner opens app. 
   2. A list of the owner's items will be displayed upon opening and the user will be able to navigate up and down the list.

#### US 01.03.01
###  As an owner, I want to view one of my things, its description and status.

Use Case Name: ViewItem  
Participating Actors: Owner  
Goal: Owner can see description and status of one of his/her items.  
Trigger: Owner taps on an item.  
Precondition: There is an item in the owners list.  
Postcondition: The owner can view the description and status of his/her item.  
Basic Flow:  
   1. Owner opens app.
   2. Owner is presented with a list of his items upon opening the app.
   3. Owner taps on an item.
   4. The owner is sent to an Item info view with the description and status.

#### US 01.04.01
###  As an owner, I want to edit a thing in my things.

Use Case Name: EditItem  
Participating Actors: Owner  
Goal: Edit an item in the list of loanable items.  
Trigger: Owner taps on the "Edit" button from the Item info view.  
Precondition: Owner has an item to edit.  
Postcondition: An item will be edited and the changes will be propagated through the system.  
Basic Flow:  
   1. Owner opens the app.
   2. Owner is presented with a list of his items in the initial view.
   3. Owner taps on one of his/her items.
   4. The Item info view is presented.
   5. Owner taps on the "Edit" button.
   6. The Edit item view is presented.
   7. Owner adjusts the values and taps the save button.
   8. The Item info view is presented with the new information.

#### US 01.05.01
###  As an owner, I want to delete a thing in my things.

Use Case Name: DeleteItem  
Participating Actors: Owner  
Goal: Remove an item from the list of loanable items.  
Trigger: Owner taps the "Delete" button from the Item info view.  
Precondition: Owner has an item to delete.  
Postcondition: An item will be removed from all lists in the system.  
Basic Flow:  
   1. Owner opens the app.
   2. Owner is presented with a list of his items in the initial view.
   3. Owner taps on one of his items.
   4. The Item info view is presented.
   5. Owner taps on the "Delete" button.
   6. The My items view is presented and the deleted item is removed.
Exception: The item is currently borrowed -> Deny delete action.  

# Status

#### US 02.01.01
###  As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

Use Case Name: ViewStatus  
Participating Actors: Owner  
Goal: View the status of an item from the list of loanable items.  
Trigger: Owner opens the app.  
Precondition: Owner has an item.  
Postcondition: Owner will be able to see the status of his/her item.  
Basic Flow:  
   1. Owner opens the app.
   2. Owner is presented with a list of his items in the initial view.
   3. The status of the items is presented in the list view.

# User profile

#### US 03.01.01
###  As a user, I want a profile with a unique username and my contact information.

Use Case Name: Profile
Participating Actors: User  
Goal: User has a unique username and can provide contact information.  
Trigger: Upon initial opening or "Edit Profile" toolbar tap.  
Precondition: User has the app downloaded.  
Postcondition: User has a unique username and has contact information.  
Basic Flow:  
   1. User opens the app for the first time.
   2. User is presented a prompt to provide a username.
   3. User enters a username and taps "Submit".
   4. User taps the "Edit Profile" toolbar button.
   5. The Edit profile view is displayed.
   6. User enters his/her contact information into the text box.
   7. User taps the "Save" button.
   8. User's information is updated across the system.
Exception: Username is not unique -> Prompt user for a different username.  
Exception: Contact information missing -> Notify user that he/she must enter contact information.  

#### US 03.02.01
###  As a user, I want to edit the contact information in my profile.

Use Case Name: EditContactInfo  
Participating Actors: User  
Goal: User can edit his/her contact information.  
Trigger: Owner taps the "Edit Profile" toolbar.  
Precondition: Owner knows his contact information.  
Postcondition: Owners contact information is updated.  
Basic Flow:  
   1. User opens the app.
   2. User is presented with the initial view.
   3. User taps on the "Edit Profile" toolbar button.
   4. The Edit profile view is presented.
   5. User edits his contact information.
   6. User taps the "Save" button.
   7. User's contact information is updated across the system.
Exception: User deletes all contact information and taps "Save" -> Notify user that he/she must enter contact information. 

#### US 03.03.01
###  As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

Use Case Name: ViewUserContactInfo  
Participating Actors: User  
Goal: View a user's contact information based on an item being viewed.  
Trigger: User taps on Owner field in the Item info view.  
Precondition: User is in the Item search/Item info view for a specific item.  
Postcondition: User is able to view contact information for the owner of an item.  
Basic Flow:  
   1. User opens the app.
   2. User is presented with a the initial start-up view.
   3. User taps on the "Search" button.
   4. The Item search view is shown.
   5. User enters an a keyword to search.
   6. User taps the "Search Keyword" button.
   7. An item (or items) appears in the Item search view.
   8. User taps on the item.
   9. The Item info view is displayed.
   10. The information about the item is displayed (including the owners name).
   11. User taps on the owners name.
   12. The User info view is displayed.
   13. The contact information is displayed in the User info view for the user.

# Searching

#### US 04.01.01
###  As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.

Use Case Name: KeywordsSearch  
Participating Actors: Borrower  
Goal: Show all available items that match the set of keywords.  
Trigger: Borrower taps the "Search Keywords" button.  
Precondition: Borrower knows the keywords he wishes to search.  
Postcondition: A list of items matching the set of keywords is displayed.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Search" button.
   4. The Item search view is displayed.
   5. Borrower enters his/her desired Keywords.
   6. Borrower taps the "Search Keywords" button.
   7. A list of items associated with the specified set of keywords is shown in the Item search view.

#### US 04.02.01
###  As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status.

Use Case Name: SearchResults
Participating Actors: Borrower  
Goal: Show all available items that match the set of keywords.  
Trigger: Borrower taps the "Search Keywords" button.  
Precondition: Borrower knows the keywords he wishes to search.  
Postcondition: A list of available items matching the set of keywords is displayed.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Search" button.
   4. The Item search view is displayed.
   5. Borrower enters his/her desired Keywords.
   6. Borrower taps the "Search Keywords" button.
   7. A list of items associated with the specified set of keywords that are nor currently being borrowed is shown in the Item search view.

# Bidding

#### US 05.01.01
###  As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).

Use Case Name: Bid  
Participating Actors: Borrower  
Goal: Place a bid in a monetary rate for an available item.  
Trigger: Borrower taps the "Bid" button.  
Precondition: Borrower knows the amount he wants to bid.  
Postcondition: Borrower's bid is placed.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Search" button.
   4. The Item search view is displayed.
   5. Borrower enters his/her desired Keywords.
   6. Borrower taps the "Search Keywords" button.
   7. A list of items associated with the specified set of keywords is shown in the Item search view.
   8. Borrower taps on an item in the list.
   9. The Item info view is displayed.
   10. Borrower enters a bid at the bottom of the view in the "Amount" text field.
   11. Borrower taps the bid button.
   12. The Other items view is displayed showing the My bids tab with the new bid.
   13. The owner is notified of the new bid.
Exception: Borrower enters negative value -> Deny bid.

#### US 05.02.01
###  As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.

Use Case Name: ViewBids  
Participating Actors: Borrower  
Goal: Show all of the borrower's pending bids.  
Trigger: Borrower taps the "Other Items" button.  
Precondition: Borrower wishes to see his/her pending bids.  
Postcondition: A list of items the borrower has placed a bid on appears.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Other Items" button.
   4. The Other items view is displayed.
   5. Borrower can brows his/her list of pending bid approval items in the Other items view.

#### US 05.03.01
###  As an owner, I want to be notified of a bid.

Use Case Name: BidNotification  
Participating Actors: Owner and Borrower  
Goal: Notify the owner of an available item when a bid has been placed for the item.  
Trigger: A borrower places a bid on an item which is owned by the owner.  
Precondition: The owner has indicated that the item in question is available.  
Postcondition: The item for which the bid was placed provides a notification email.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Search" button.
   4. The Item search view is displayed.
   5. Borrower enters his/her desired Keywords.
   6. Borrower taps the "Search Keywords" button.
   7. A list of items associated with the specified set of keywords is shown in the Item search view.
   8. Borrower taps on an item in the list.
   9. The Item info view is displayed.
   10. Borrower enters a bid at the bottom of the view in the "Amount" text field.
   11. Borrower taps the bid button.
   12. Owner is notified of the bid via email.


#### US 05.04.01
###  As an owner, I want to view a list of my things with bids.

Use Case Name: ViewBiddedItems  
Participating Actors: Owner  
Goal: Show all of the owner's items that have a bid.  
Trigger: Owner taps filter "Bidded" drop-down.  
Precondition: Owner wishes to view his/her items with bids.  
Postcondition: A list of the owner's items with a bid will be displayed.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view.
   3. Owner taps on the "Filter" button.
   4. Owner selects "Bidded" from the drop-down list.
   5. Owner can brows his/her list of pending bid approval items in the My items view.

#### US 05.05.01
###  As an owner, I want to view the bids on one of my things.

Use Case Name: ListBids  
Participating Actors: Owner  
Goal: Show all of the bids for an owner's chosen item.  
Trigger: Owner taps on an item in the My items view.  
Precondition: Owner wishes to see bids for his/her chosen item.  
Postcondition: A list of bids for the owner's item is displayed.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view.
   3. Owner taps on an item in the My items view.
   4. The Item info view is displayed.
   5. Owner can brows the list of bids for the item.

#### US 05.06.01
###  As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)

Use Case Name: AcceptBid  
Participating Actors: Owner  
Goal: Accept a bid, set status to borrowed and decline other bids.  
Trigger: Owner taps the "Accept" button in the User info view.  
Precondition: Owner has an item with a bid.  
Postcondition: The bid is accepted, status is set to borrowed and all other bids are declined.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view with a list of his items.
   3. Owner taps on an item with the bidded status.
   4. The Item info view is displayed.
   5. Owner taps on a bid in the current bids list.
   6. The User info view is displayed.
   7. Owner taps the "Accept" button.
   8. The Item info view is displayed again.
   9. The item's status is updated to borrowed.
   10. All other bids are declined and the bids are removed across the system.

#### US 05.07.01
###  As an owner, I want to decline a bid on one of my things.
Use Case Name: DeclineBid  
Participating Actors: Owner  
Goal: Decline a bid and remove the bid from the database.  
Trigger: Owner taps the "Decline" button in the User info view.  
Precondition: Owner has an item with a bid.  
Postcondition: The bid is declined and the bid is removed from the system.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view with a list of his items.
   3. Owner taps on an item with the bidded status.
   4. The Item info view is displayed.
   5. Owner taps on a bid in the current bids list.
   6. The User info view is displayed.
   7. Owner taps the "Decline" button.
   8. The Item info view is displayed again.
   9. The item's bid list no longer contains the declined bid.
   10. The bid is removed across the system.
   11. If the only bid listed was the one that was declined, the item's status is returned to available.

#### US 05.08.01
###  As an borrower, I want to be notified of an accepted bid which I have placed.

Use Case Name: BidAcceptionNotification  
Participating Actors: Owner and Borrower  
Goal: Notify a borrower who has placed a bid for an item when that bid has been accepted.  
Trigger: Owner rejects a bid which has been placed by the borrower.  
Precondition: The borrower has placed a bid on the item in question.  
Postcondition: The item for which the bid was accepted provides an email.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view with a list of his items.
   3. Owner taps on an item with the bidded status.
   4. The Item info view is displayed.
   5. Owner taps on a bid in the current bids list.
   6. The User info view is displayed.
   7. Owner taps the "Accept" button.
   8. The Item info view is displayed again.
   9. The item's status is updated to borrowed.
   10. All other bids are declined and the bids are removed across the system.
   12. Borrower is notified of the bid via email. 

#### US 05.09.01
###  As an borrower, I want to be notified of a rejected bid which I have placed.

Use Case Name: BidRejectionNotification  
Participating Actors: Owner and Borrower  
Goal: Notify a borrower who has placed a bid for an item when that bid has been rejected.  
Trigger: Owner rejects a bid which has been placed by the borrower.  
Precondition: The borrower has placed a bid on the item in question.  
Postcondition: The item for which the bid was rejected provides an email.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view with a list of his items.
   3. Owner taps on an item with the bidded status.
   4. The Item info view is displayed.
   5. Owner taps on a bid in the current bids list.
   6. The User info view is displayed.
   7. Owner taps the "Accept" button.
   8. The Item info view is displayed again.
   9. The item's status is updated to borrowed.
   12. Borrower is notified of the bid via email.

# Borrowing

#### US 06.01.01
###  As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.

Use Case Name: ViewBorrowings  
Participating Actors: Borrower  
Goal: Show all of the borrower's borrowed items.  
Trigger: Borrower taps the "Other Items" button.  
Precondition: Borrower wishes to see his/her pending bids.  
Postcondition: A list of items the borrower has placed a bid on appears.  
Basic Flow:
   1. Borrower opens the app.
   2. Borrower is presented with the initial view.
   3. Borrower taps on the "Other Items" button.
   4. The Other items view is displayed.
   5. Borrower taps the "Borrowing" toolbar button.
   6. The Other items view is displayed in the Borrowing setting.
   7. Borrower can brows his/her list of borrowed items.

#### US 06.02.01
###  As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.

Use Case Name: ViewBorrowed  
Participating Actors: Owner  
Goal: Show all of the Owner's borrowed items.  
Trigger: Owner taps filter "Borrowed" drop-down.  
Precondition: Owner wishes to view his/her items currently being borrowed.  
Postcondition: A list of the owner's items with a bid will be displayed.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view.
   3. Owner taps on the "Filter" button.
   4. Owner selects "Borrowed" from the drop-down list.
   5. Owner can brows his/her list of borrowed items in the My items view.

# Returning

#### US 07.01.01
###  As an owner, I want to set a borrowed thing to be available when it is returned.

Use Case Name: SetAvailable  
Participating Actors: Owner  
Goal: Return status of Owner's item to available.  
Trigger: Owner taps status "Available" drop-down.  
Precondition: Owner has had his item returned and wishes for it to be borrowed again.  
Postcondition: Owner's item receives a status of available.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view.
   3. Owner taps on an item with the borrowed status.
   4. The Item info view is displayed.
   5. Owner taps on the status of the item.
   6. A drop-down list appears.
   7. Owner selects available from the list.
   8. The items status is updated to available.
   9. Previous borrower has this item removed from his list of borrowed items.

# Offline behaviour

#### US 08.01.01
###  As an owner, I want to define new things while offline, and push the additions once I get connectivity.

Use Case Name: AddOffline  
Participating Actors: Owner  
Goal: Add an item to the list of loanable items.  
Trigger: Owner taps the "Add" button.  
Precondition: Owner has provided appropriate tags, description and photo.  
Postcondition: On success, the item is viewable from the list of "My items" for the owner and it is searchable in the Item Search tab once the phone gains internet connectivity.  
Basic Flow:
   1. Owner opens app.
   2. From the starting screen, user clicks the "Add item" toolbar.
   3. Upon display, the Owner is presented with three fields to fill in: name, description and photo.
   4. Owner provides values for these fields and taps the "Add" button.
   5. Upon completion, the owner is returned to the starting screen with a new entry in his/her "My items" list.
   6. When internet connectivity returns, the item is added to the online system. 


#Photographs

#### US 09.01.01  
### As an owner, I want to optionally attach a photograph to a thing of mine  

Use Case Name: AddPicture  
Participating Actors: Owner  
Goal: Add a picture to the item info of a specific thing.  
Trigger: Owner taps the add picture button.  
Precondition: Owner has the photo saved somewhere on their device  
Postcondition: On success, the picture is viewable when the item is selected by anyone.  
Basic flow:  
   1. Owner opens app   
   2. Owner chooses to display their things  
   3. Owner selects their thing that they want to add a picture to  
   4. Owner taps the add picture button  
   5. Owner selects the picture from their files  
   6. Upon completion the owner is returned to the screen of the thing with the new picture displayed  
   7. The picture is saved to the thing  


#### US 09.02.01  
### As an owner, I want to delete any attached photograph of a thing of mine  

Use Case Name: DeletePicture  
Participating Actors: Owner  
Goal: Delete a picture of their thing  
Trigger: Owner taps picture and selects delete  
Precondition: The thing has a picture saved to it  
Postcondition: The Thing no longer has the picture saved to it  
Basic flow:  
   1. Owner opens app  
   2. Owner chooses to display their things  
   3. Owner selects their thing with the picture that they want to delete  
   4. Owner taps the picture and selects the delete option  
   5. Upon completion the owner is returned to the thing screen with the picture no longer displaying  
   6. The picture is deleted from the thing  


#### US 09.03.01  
### As an owner or borrower, I want to view any attached photograph for a thing  

Use Case Name: ViewPicture  
Participating Actors: User (Owner or Borrower)  
Goal: To view a picture of an thing  
Trigger: Click on the picture in the thing screen  
precondition: The thing has a picture saved to it   
Basic flow:   
   1. User opens app  
   2. User finds and selects an thing  
   3. User taps on the picture  
   4. App enlarges picture for viewing   


#### US 09.04.01  
### As a sys admin, I want each photograph to be under 65536 bytes in size  

Use Case Name: PictureSize  
Participating Actors: App  
Goal: restrict the size of pictures that can be saved  
Trigger: Owner tries to add a picture to their thing  
Precondition: Owner has a picture saved on their device  
Postcondition: Picture is added to their thing  
Basic flow:  
   1. Owner tries to add thing  
   2. App checks if the size of the picture is under 65536 bytes   
   3. App saves the picture to the thing  

# Location


#### US 10.01.01  
### As an owner, I want to specify a geo-location on a map of where to receive a thing  

Use Case Name: SetLocation  
Participating Actors: Owner  
Goal: Save a location to the thing for where the item will be picked up  
Trigger: Owner selects SetLocation button.  
Precondition: Owner has one of their things selected  
Postcondition: Location is saved to the thing  
Basic flow:  
   1. Owner opens app  
   2. Owner chooses to display their thing  
   3. Owner selects their thing that will have the location added to it  
   4. Owner taps SetLocation button  
   5. Owner selects location  
   6. App returns to the thing screen  
   7. Location is saved to the thing  

#### US 10.02.01  
### As a borrower, I want to view the geo-location of where the receive a thing I will be borrowing  

Use Case Name: GetLocation  
Participating Actors: Borrower  
Goal: Get the location of an item that the borrower wants  
Trigger: Borrower selects the GetLocation button  
Precondition: the item has a location saved to it  
Basic flow:  
1) Borrower opens the app  
2) Borrower finds the desired item  
3) Borrower selects item   
4) Borrower tops the GetLocation button  
5) App displays the location of that item

# Wow

#### US 11.01
###  As an owner, I want subscribe an item to have it to show higher in search and be bolded.
Use Case Name: SubscribeItem  
Participating Actors: Owner  
Goal: Subscribe an item.  
Trigger: Owner taps the "Subscribe" button in the Edit Item view.  
Precondition: Owner has an item.  
Postcondition: The item is subscribed.  
Basic Flow:
   1. Owner opens the app.
   2. Owner is presented with the initial view with a list of his items.
   3. Owner taps on an item.
   4. The Item info view is displayed.
   5. Owner taps on the Edit Item button.
   6. The Edit Item view is displayed.
   7. Owner enters a subscription amount in the provided text box.
   8. Owner taps the "Subscribe" button.
   9. The item is "subscribed" and it now appears higher in other users' searches and the item text is bolded.