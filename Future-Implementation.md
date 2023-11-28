Welcome to the animenation wiki!# 

# Users 

## Likes

* Users that are signed in will be able to like animes  

## Dislikes

* Users that are signed in will be able to dislike animes  


## Anime Deletion Refusal

* When an invalid blog is attempted to be deleted:
 * the website will inform user of the reasons why the post/blog could not be deleted
 * the page will redirect to the blog page upon closing of the page

## Anime Read
* Users will be able to see all anime blog pages regardless of being signed in 
 *  On the `/anime/<int:id>/` page: 
  * user will be able to see the anime name a still of the anime as well as a description of the anime and the reviews that have accumulated 
FUTURRRREEE
 *Anime will have a forum for you to comb through in the event that you like the anime or if you dislike the anime
# Reviews

## Review Creation 

* Users that are signed in will have the option to create an anime post review
 *  On the `/anime/review/create` page: 
  * user will be prompted to fill out a form to create the anime blog review
  * Site will redirect the user to the newly created post immediately upon proper satisfaction of the requirements 
* When invalid data is entered on the creation form:
 * the website will inform user of the failed validations, and keep the form as it is
 * Keeping the form as it is would be beneficial to the user anime review creation experience 

## Anime Review Edit

* Users that are signed in will have the option to update any anime post/blog review that they created
 *  On the `/anime/review/<int:id>/edit` page: 
  * user will be prompted to fill out a form to update the anime blog review
  * user will be met with an update form that is pre-populated by the existing anime blog review
  * Site will redirect the user to the newly updated post immediately upon proper satisfaction of the requirements 
  * The site will automatically show the updated site
* When invalid data is entered on the creation form:
 * the website will inform user of the failed validations, and keep the form as it is
 * Keeping the form as it is would be beneficial to the user anime creation experience 

## Anime Review Deletion  
* Users that are signed in will have the option to delete any anime post/blog review that they created
 *  On the `/anime/review/<int:id>/delete` page: 
  * user will be asked if they are sure they want to delete the post and be notified that once the blog is deleted it will no longer be assesible
  * if the blog review has accumulated a total of 10 likes the blog will no longer be able to be deleted unless you have admin rights
  * Site will redirect the user to the anime post page immediately upon deletion of the blog review
* When an invalid blog review is attempted to be deleted:
 * the website will inform user of the reasons why the post/blog review could not be deleted
 * the page will redirect to the blog page upon closing of the page

## Anime Review Read
* Users will be able to see all anime blog page reviews regardless of being signed in 
 *  On the `/anime/<int:id>/` page: 
 * user will be able to see the anime name a still of the anime as well as a description of the anime and the reviews that have accumulated 
