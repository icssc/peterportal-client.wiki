# AppHeader
The top bar on PeterPortal. Week number is requested from /api/schedule/api/currentWeek.
# GradeDist
Fetches grade distribution for a course or professor (depending on the props passed) using their respective backend endpoints. Returns either a bar chart (Chart component) or pie chart (Pie component) of the grade distribution (also depending on which one the passed props specify). Returns null while data is still being fetched. Returns an error message when data was unable to be fetched (i.e. error 400 returned from PPAPI or just no data stored for that course/professor & an empty array is received).
## Chart
Sub-component of GradeDist. Renders a bar chart of the grade data using [Nivo](https://nivo.rocks/bar/).
## Pie
Sub-component of GradeDist. Renders a pie chart of the grade data using [Nivo](https://nivo.rocks/pie/).
# SearchHitContainer
Scrollable container rendering all of the search results for a course or professor query. Each result is a HitItem component, either CourseHitItem or ProfessorHitItem.
# SearchPopup
Scrollable container with information on the selected course or professor.