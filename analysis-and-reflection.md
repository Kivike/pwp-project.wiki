# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



Support for different types of game data could be added. Current implementation only supports pure scores, in the future it could handle data such as chess piece positions or D&D character stats. This would allow the system to be used in a wider variety of different games. Games with complex statistics might require specialized clients, that can parse the more complex JSONs sent by the API. API could perhaps accept game data of arbitrary format, and trust that the client knows how to handle it.

The resources initially planned, tournaments and leaderboards would naturally be in the list of new features. Most importantly the future work should be focused with certain types of games in mind, and choose whatever helps them improve the most. Not all games would utilize tournaments for example, so implementing them could be wasteful.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---


If we started this project now, we would in the beginning create resources a bit less ambitiously, and just focus on realising the main functionalities. Perhaps choosing certain game and focusing on it would have been more meaningful.

Another major thing is that greater focus on reading and writing of documentation can easily save time. More thorough reading of lovelace would have revealed instructions for unit test set up. Rather we did it ourselves, and with different testing framework. The latter did not slow us down much, as the part was written by someone with professional experience on similar test framework. Also, documentation written by us was very useful. Fixing minor issues in it that were found along reading would have been beneficial.

## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



We ran into some problems with the project layout. We did not initially think about circular imports or other similar factors, and thus difficulties eventually arose when trying to get to project to run. This lead to some bandaid fixes that most likely are not optimal. 

Overall the project went very well, and cooperation between group members was fluid. 



## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

It should be easier to modify earlier parts of the course work. E.g. changes in database during the API implementation phase can lead to rewrites of DB deadline. This discourages doing proper documentation to earlier deadlines, as some of that work can go to waste.

Course was very useful and educational, even if it demanded a bit more work than many other courses. The exercises supported the project work and learning well. 

Deadlines were split nicely, and they never felt like pushing for too much, as long as things weren't left for the last minute. Even a programmer who is experienced in many of the touched areas learned a lot from having to design all the areas of a web application.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Small overall fixes|Otto Poikajärvi|1h| 
|Analysis and reflection|Otto Poikajärvi|1,5h| 
|Analysis and reflection|Roope Rajala|1,5h| 
|Small fixes, analysis and reflection|Julius Hekkala|2h| 
|||| 
