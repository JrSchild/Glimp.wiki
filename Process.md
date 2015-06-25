*In this file the process of the development will be documented.*

**June 25, 2015**  
Reorganize files, Controllers to Controllers dir, Views to Views dir  
Work on REPORT and README  
Add custom logo to Login- and RegisterView  
When answering a Glimp automatically remove it from incoming glimp requests  
Add comments, refactor code, remove println's  
Move magic numbers to Constants  

**June 24, 2015**  
Move VPCropper files to specific folder  
Remove NSLogs  
Automatically sort Friends when data is refreshed or friends have been loaded  
Provide feedback when user is not found  

**June 23, 2015**  
When toggling all friends, set sendBar before reloading data  
Fix countdown overlay  
Remove unused properties  
Sort friends on outgoing glimp requests and shared Glimps  
Create timerbutton, set the timer for expires_at of glimp request  
Use camera for answering Glimps  
Properly remove received Glimp request when expired  

**June 22, 2015**  
Change Profile picture: Either take photo or choose from camera roll  
GlimpView: Use Glimps received, rather than sent Glimps  
Import new Cropper and implement this in HomeViewController  
Always hide statusbar in VPViewController  
Remove old BABCropperView and implement new cropper in ProfileView  
When toggling all/none friends, exclude friends that are already requested  

**June 19, 2015**  
Use custom signup delegate on logInController to hide signup view after register  

**June 17, 2015**  
Automatically refresh data when a push notification comes in  
Add logOut button, implement logOut functionality on App Delegate  

**June 16, 2015**  
Add shadow color to countdown timers for improved visibility  
Import app icons for iPhone  
Only use portrait mode  
First work on shared Glimps view: create view controllers, storyboard, exit segues  
Add Long press observer on cells  
Add findSharedGlimps method to GlimpsCollection  
Implement SharedGlimpViewController  
Subclass UICollectionView to ThumbnailCollectionView: add specific properties like 4 column layout  
Use new ThumbnailCollectionView class in ViewControllers, removes duplicate code  
Create RefreshData method to reload all data in parallel, DRYs out code  
Remove old EventEmitter  
Implement NSNotificationCenter in Collections  
Add Constants file  
Observer events from Collections in ViewControllers to automatically refresh data  

**June 15, 2015**  
Change bundle identifier and deployment target to iOS 7.1  
Move ImagePicker buttons further down to the bottom    
First setup of push notifications in app  
Instantiate collectionView from Glimp+HomeControllers to fix cell-margin bug on device  
UIAlertController is iOS-8 only, use a UIAlertView  
Subtly adjust size of profile information  

**June 14, 2015**  
Method for selecting friends  
Implement select all/none button  
All elements of ThumbnailCell are userInteractionEnabled=NO because otherwise it will block tap events sometimes  
When resetting ThumbnailCollectionViewCell also reset state of selected  

**June 13, 2015**  
Fix the profile view, profile images, edit profile image  
Show profile images in HomeView  
Show username, email + icons in profile view  
Set profile photo on incoming Glimp requests  
Set a bottom overlay on friend requests so the whole thumbnail has an overlay  
Fix timeroverlay-top so it doesn't have a double opacity background on each other  

**June 12, 2015**  
Extract CollectionCells into separate xib files, move them to Cells folder  
Work on GlimpView  
Load sent Glimps into GlimpsController  
Add ImageView to storyboard  
Subclass PFImageView so it can be used in storyboard  
Keep statusbar hidden after UIImagePIckerController  
Bugfix: Didn't give the proper count of glimp requests  
Better format countdown times  
Rename Segues and move to Segues directory  
Initialize ProfileViewController  
Create the unwind segue for ProfileViewController (by modifying XML)  
Fix SwipeLeftSegue(+Unwind) and move to Segue folder  

**June 11, 2015**  
Import BABCropperView and bridge between them  
Create a new CropperView + ImagePickerViewController  
Answer with your own glimp, get it working  
Add answerGlimpRequestIn to GlimpsCollection  
Show indicator on cell when answering glimp  

**June 10, 2015**  
TimerOverlay in cell is now a UIView, load glimps on app load  
Reset selected friends after sending glimp request  
Set request object on cell if there is one  
Add loads of comments, some cleanup here and there  
Nicely overlay the request in friends  
Create a countdown timer  
Render incoming requests in section 1  
Create empty cell with message if there are no requests  
Remove home data, it was dummy stuff after all  

**June 9, 2015**  
Import a simple EventManager  
Create GlimpsCollection with sendRequest method  
Init GlimpsCollection in LoginViewController  
Implement sendRequests from HomeViewController  
Add timer overlay to cells and remove unused constraints  
Create the queries and filtering for glimps (requests and pictures)  
Remove requests after they expire  
Load Glimps after log in  
Rename EventManager to EventEmiter  

**June 8, 2015**  
Collections: Manually reset the collections rather than destroying before reloading  
Implement UIRefreshControl: Reload data on pull to refresh  
selected users is a dictionary with user_id as key  
Bugfix where refreshing loses selected users  

**June 7, 2015**  
Create Collection classes to abstract data handling out.  
Import clock.png in Images and set on the ThumbnailCollectionViewCell.  
Fix outgoing requests, check and filter everything. Delete outgoing friend requests, show outgoing friend requests in collection  
Move addFriend code to FriendRequestsCollection. Clean code up bit.  

**June 5, 2015**  
Write DESIGN doc  
Create and import designs  
Fix constraint warning in SendBar  

**June 4, 2015**  
First work on Friend system  
Send (and create) FriendRequests through UIAlertController  
Retrieve Friends when logging in  
Create ThumbnailCell from Storyboard, cleans up code  
Accept and ignore friend requests  
Show requests in CollectionView  
Retrieve Requests when logging in

**June 3, 2015**  
Initialize GlimpViewController  
Custom Segues for transition to GlimpView  
Attach swipe gestures  
Create LoginViewController  
Simple version of Login  

**June 2, 2015**  
First work on CollectionView grid in the HomeView  
Set up cells for in the view. Create dummy data  
Create reusable HeaderCells  
Set up Add-friend button  
Hide statusbar  
First version of send bar  
Custom cell classes for thumbnails with toggle  
Select cell with check-image  
Work on README  

**June 1, 2015**  
First draft on README  
Initialize XCode project and HomeViewController  