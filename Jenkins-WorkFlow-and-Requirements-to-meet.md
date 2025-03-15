# Jenkins Workflow Breakdown

## Build Storage Limitations
- Only the latest **100 builds** are stored due to storage constraints.
- **GitHub Actions** allows **500MB** in the free tier.
- Currently, each build takes **18.8MB**, assuming **20MB per build** → **max 25 builds can be stored**.
- Need to discuss this with a mentor.

![image](https://github.com/user-attachments/assets/6013963f-bc48-4549-944b-91d66a5928f0)


## Code Breakdown

### Build Status Update
- This code updates the GitHub UI to show commit status in a CI/CD pipeline.
- Possible statuses:
  - **Pending**
  - **Successful**
  - **Failed**

![image](https://github.com/user-attachments/assets/cdfdd006-4ab1-4608-b57d-eb3785ccb534)


### Selecting Builder Nodes
- The workflow checks all available nodes.
- If a node has the required properties, it is selected as a builder node.

![image](https://github.com/user-attachments/assets/88ec4097-e026-48a5-a046-05a0a5c79a1e)


### Running Tests and Building Artifacts
- Runs **unit tests, feature tests, and coverage metrics**.
- Builds and installs **pyGeNN**.
- Builds and archives **Python wheels** .
- Updates build status as mentioned in the first step.

## Documentation Build Process
1. Trigger the script **genn/pygenn/src/build_doc_strings.sh** → Converts C++ documentation to Python doc strings.
2. Ensure **PyGeNN is built** as described in its installation guide (Currently, the website is down).
3. Generate documentation for the build and deploy it to **GitHub Pages**.


## Questions -> Migration to GitHub Actions
- The official documentation says that we can move Jenkins workflows to **GitHub Actions**.
- However, it also mentions that **not everything can be fully migrated**.
- We need to decide:
  - **Use an auto-migration tool** and manually fix the parts that don’t convert.
  - **Do the entire migration manually**.
- Need to discuss this with a mentor before deciding.

## Next Steps
- Check out **other open-source projects** to see how they manage their workflows and learn from their best practices.

---