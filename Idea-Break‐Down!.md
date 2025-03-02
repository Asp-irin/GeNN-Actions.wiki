## Idea:

We need to move the current CI/CD flow from Jenkins to GitHub Actions. 
Also, we need to add new features like building documentation and automating releases.  

### Deliverables:

1. A proper CI/CD flow in GitHub Actions.  
2. Automated documentation and release process.  
3. Additional features that make our work easier (need to think about this).  

### Questions on My Mind:

1. Why are we switching to GitHub Actions? (I'm curious and really wanted to know to make sure I understand the motto).  
2. Which tool should we use for automated documentation? Also, what does "making releases" mean? Is it about versioning documentation like 1.9, 1.20, etc.?  
3. What else can I add to this flow to follow best practices?  


### Answers which I can get and collected..
1. GitHub Actions has many advanatages be it in
   - ofc Integration as it is natively integrate with github(no web hooks required)
   - maintainence is not needed as jenikins as jenkins we need to maintatin agent nodes.. etc
   - coming to configuration yaml of github actions is easy and more readable and maintable than groovy based pipelines
   - Most importatn will be runnerrs github has inbuilt runner but we require agents in jenkins
   - SCalabilty i jenikins to scale we need multiple agents.

Resources Referred:


