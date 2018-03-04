# Component Hierarchy with Wireframes

## General 
* App
  * Navbar
  * Main Content 
  * Topic/Tags Sidebar
  * Improvement Feed(optional)

## Sign Up and Login Page
  ![Sign Up and LogIn Page](https://github.com/mi-ruan/Korra/blob/master/wiki/login_page.PNG)


## Main Page
  * MainPageContainer
    * QuestionIndex
    * QuestionItem
      * AnswerItem(child of question item)
  * Navbar at top absolute position
  * main content container in the center with infinite scroll
  * topic/tags sidebar on the left side absolute position 
  * improvement feed sidebar on the right side absolute position
![Main Page](https://github.com/mi-ruan/Korra/blob/master/wiki/main_page.PNG)

## Question Page 
  * QuestionPageContainer
    * QuestionItem
      * AnswerItem(child of question item)
![Question Page](https://github.com/mi-ruan/Korra/blob/master/wiki/question_page.PNG)  

## Write Answers Page
  * AnswerPageContainer
    * QuestionItem 
  * same navbar at top 
  * questions sidebar container on left absolute position
  * answers container in center with infinite scroll 
![Answer Page](https://github.com/mi-ruan/Korra/blob/master/wiki/answer_page.PNG)

## Topic Questions Page
  * TopicPageContainer
    * QuestionItem
  * same layout as main page
![Topic Page](https://github.com/mi-ruan/Korra/blob/master/wiki/topic_page.PNG)

## Question Search 
  * QuestionSearchIndexContainer
    * QuestionSearchIndex
      * QuestionSearchIndexItem
![Question Search Dropdown](https://github.com/mi-ruan/Korra/blob/master/wiki/question_search.PNG)

## Profile Page
  * ProfilePageContainer 
    * Feed Container 
      * AnswerIndex(users answers)
      * AnswerItem
  * navbar at top 
  * photo profile and name container 
  * feed sidebar on left
    * links to user's answers index (default)
    * links to update feed container with question's index
    * links to update feed container with topic's index
  * credentials and highlights on right sidebar
![Profile Page](https://github.com/mi-ruan/Korra/blob/master/wiki/profile_page.PNG)




