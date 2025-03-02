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


### Answers I Found and Collected  

1. **Why GitHub Actions?**  

   - **Seamless Integration**: Since GitHub Actions is built into GitHub, no need for webhooks.  
   - **Less Maintenance**: Unlike Jenkins, there’s no need to manage agent nodes.  
   - **Easier Configuration**: GitHub Actions uses YAML, which is more readable and maintainable than Jenkins’ Groovy-based pipelines.  
   - **Built-in Runners**: GitHub provides its own runners, while Jenkins requires setting up agents.  
   - **Better Scalability**: Scaling Jenkins requires multiple agents, whereas GitHub Actions handles it more smoothly.  

### Resources Referred:  

- [Official Docs: Migrating from Jenkins to GitHub Actions](https://docs.github.com/en/actions/migrating-to-github-actions/manually-migrating-to-github-actions/migrating-from-jenkins-to-github-actions)  
- [A real migration case study on Medium](https://medium.com/@yarindeoh/a-journey-for-migrating-jenkins-to-github-actions-4fc635f541d4)  
- [Reddit Discussion: Why switch from Jenkins to GitHub Actions?(A friendly Debate)](https://www.reddit.com/r/devops/comments/vkvrjn/why_migrate_to_github_from_jenkins/?rdt=38609)  

