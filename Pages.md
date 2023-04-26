# Search
Index param of the url (/search/:index) defines whether the page is searching for courses or professors (i.e. /search/courses).
The page is divided into two panes. Left side has the search bar ([[SearchModule|components#SearchModule]]) and search results (SearchHitContainer). Right side is a popup of information for a selected result (either [[CoursePopup|Pages#CoursePopup]] or [[ProfessorPopup|Pages#ProfessorPopup]]). Only the left pane is shown on mobile due to screen width.
## CoursePopup
Component of SearchPage that serves as a wrapper for [[SearchPopup|components#SearchPopup]], providing course information.
## ProfessorPopup
Component of SearchPage that serves as a wrapper for [[SearchPopup|components#SearchPopup]], providing professor information.