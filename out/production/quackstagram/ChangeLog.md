# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2024-03-03
### Added
Introduced ImageRepository class to encapsulate the image fetching process, enhancing separation of concerns and code modularity. <br>

Introduced FollowStat class to encapsulate the following, followers fetching process, enhancing separation of concerns and code modularity.
### Changed
Updated InstagramProfileUI to utilize the new ImageRepository for image data fetching, improving maintainability and adhering to the Single Responsibility Principle.

Updated InstagramProfileUI to utilize the new FollowStat for Stat data fetching, improving maintainability and adhering to the Single Responsibility Principle.

## [1.0.1] - 2024-03-04
### Added
Move the main method to class Main instead keeping it in SignIn. <br>
Introduced class NavigationManager to handle createNavigationPanel logic. <br>
Introduced class ButtionFactory to handle create icon button logic.<br>


## Changed 

Removed excessive constructor InstagramProfileUI in InstagramProfileUI class. <br>
Removed createNavigationPanel method due to the introduction of Navigation class. <br>
Removed createIconButton method due to the introduction of ButtonFactory class. <br>
Moved ImageUploadUI, openProfileUI, notificationsUI, openHomeUI, exploreUI to another Button
Factory class.<br>

## [1.0.1] - 2024-03-04
### Added
Extract method createBioPanel to the new class createBioPanel, class createBioPanel will handle the logic of createBioPanel

Introduced class UserProfileManager to handle user-relevant logic such as fetching, check isCurrentUser.

Introduced static method createFollowingButton to handle the logic of creating Following button. 


## Changed
Change method in BioRepository to static method.

Remove method createFollowingButton out of InstagramProfileUI

## [1.0.1] - 2024-03-05
### Added


## Changed
Change the file path in UserRelationShipManager so that it will write and read to following.txt instead of follower.txt.

Modify the logic in isAlreadyFollowed so that the method will check the current follow state in the format of follow: followed; followed
Previously, it checked the format follow:followed. 

Move HandleAction Logic to UserProfileManager.

## [1.0.1] - 2024-03-07
### Added
Introduced class ImageLoader to load image from database.


## Changed
Modify initilizeImageGrid in InstagramProfile to adapt ImageLoader

## [1.0.1] - 2024-03-08
### Added


## Changed
Remove excessive code from displayImage() ExploreUI.

![Screenshot 2024-03-08 at 13.32.33.png](..%2F..%2F..%2F..%2F..%2F..%2F..%2F..%2Fvar%2Ffolders%2Fnh%2Fszgrk_lj0p7c5cp5vmsqjf180000gn%2FT%2FTemporaryItems%2FNSIRD_screencaptureui_HTHg8f%2FScreenshot%202024-03-08%20at%2013.32.33.png)

Extract panel-creating methods from ExploreUI and move it to ExploreUIPanel

