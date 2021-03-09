# Command Line

### My Git Strategy

**Het schrijven van Git commit messages**

In mijn git commit messages ga ik beschrijven wat ik net heb gewijzigd of toegevoegd heb in mijn code editor.   
Als ik grote algemene veranderingen heb gemaakt zullen dit git commit messages zijn die er ongeveer zo uitzien:   

`git commit -m "updates & changes"`

Als ik alleen veranderingen heb uitgevoerd in een file, dan zal de git commit message er bijvoorbeeld zo uitzien:

`git commit -m "index.js database verbonden"`

Git commit messages moeten beschrijvend en duidelijk zijn, zelf merk ik dat dit soms lastig is.  
Vooral als je druk bezig bent met het coderen, maar het is belangrijk om je veranderen goed te beschrijven indien nodig is om dit te herzien.

### Git Commands

Een aantal git commands die vaak voorbij komen of ik vaak heb gebruikt:

 `git add .`  
_geeft aan git aan dat je veranderingen in meerdere bestanden toezegt om straks te commiten._

 `git log`  
_geeft de geschiedenis weer van al je commit messages_

 `git push origin main`  
_geeft aan git aan dat je de veranderingen in een of meerdere bestanden wil verzenden naar je github repository. Vervolgens wordt er gevraagd of je github gebruikersnaam & github wachtwoord intikt._  

 `git status`  
_geeft bestanden weer waarvan veranderingen in je locale bestanden zijn gesignaleerd_

 `git merge`  
_twee branches samenvoegen tot een branch_

`git branch`  
_geeft aan in welke branch je project zich bevind, dit wordt aangegeven met een sterretje '*'_

## Git Blame

Terwijl ik bezig was met research kwam ik deze git command tegen, de naam vind ik best grappig en ik vroeg mij meteen af wat deze command nou eigenlijk doet.  

`git blame`  
_met git blame kan je grondig zoeken in de geschiedenis om problemen te kunnen onderzoeken, wat waren laatste wijzigen in het bestand._

***


Bronnen  
[Git Flight Rules](https://github.com/k88hudson/git-flight-rules/)

[Git Tips](https://github.com/git-tips/tips)

[Atlassian](https://www.atlassian.com/git/tutorials/inspecting-a-repository#:~:text=The%20git%20status%20command%20displays,regarding%20the%20committed%20project%20history.)

[Atlassian git blame](https://www.atlassian.com/git/tutorials/inspecting-a-repository/git-blame)



