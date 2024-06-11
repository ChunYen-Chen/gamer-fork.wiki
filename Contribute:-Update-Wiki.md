I'm glad you have something new to contribute to GAMER, and you would like to teach people how to use it.

1. fork the repo
1. create token
1. initialize the wiki page
1. enable action
1. edit wiki
   1. edit wiki from GitHub
      - copy doc to wiki
      - edit on web
      - copy wiki to doc
   1. edit wiki from doc
      - just like how you commit/push the code
1. file a PR

## How to use it
We treat the wiki page on GitHub as a local in this method, and we use the workflow to approach the `pull` and `push` behavior of the wiki.
### Change the wiki to the specific branch version
   * Click `Action` > `Workflows` > `Sync doc to wiki` > `Run workflow` > choose the specific branch > Click green `Run workflow`. Once the workflow is done, the wiki is also updated to the specific branch version.

   <img width="1414" alt="Screenshot 2024-04-27 at 11 20 57" src="https://github.com/ChunYen-Chen/CheckNode/assets/70311975/2cd3d25b-160c-4fd7-8d4f-359675ed99ee">

### Update the wiki content to the specific branch
   * Click `Action` > `Workflows` > `Sync wiki to doc` > `Run workflow` > choose the specific branch > Click green `Run workflow`. Once the workflow is done, the docs in the specific branch are updated to the latest wiki.

   <img width="1416" alt="Screenshot 2024-04-27 at 11 22 00" src="https://github.com/ChunYen-Chen/CheckNode/assets/70311975/1d5482a2-8c33-41ee-bd2b-f7119924db81">