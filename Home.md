# Welcome!

[Minh's Figma](https://www.figma.com/design/EN8qnyeOmFvKoOZYMgZPEi/Climate-Tech-Handbook-Contribution?node-id=145-109&t=LZL40FkvyRHxG4yA-1)

---

## Scripts we're using / testing

- **Where is Della's extractor for Climate Drift etc?**
-  Della's iFrame generator for [Drawdown Prediction Solutions](https://docs.google.com/spreadsheets/d/1qqQvD1svf0cCRexC5LysRVmIInmZ0Ew7ctJYy9SFrjc/edit#gid=502743981)
- Jaiwei, Danlin, Sagar's **automate-insertion.js** works after running `npm install csv-parser` - need to figure out extraction workflow and ranking system
  - `File not found` bug...

---

## Current agile workflow

* Releases are monthly on the 1st
* Iteration sprints are two weeks long - two iterations per monthly release
* Releases go into the **[>>>NEXT RELEASE](https://github.com/orgs/climate-tech-handbook/projects/1/views/2)** GitHub Project board.
* Each iteration should include no more than 15 story points (we are still experimenting with this number)

## To run the Drawdown Solutions predictor:
- Run the [training_stsbenchmark](https://www.sbert.net/examples/training/sts/README.html) to train the model first 
- Run [Solution Predictor Model](https://github.com/climate-tech-handbook/climate-tech-handbook/pull/451/commits/d8e0493c8cb4b5d95e4c883c2baeffaa6603256b) to fit in the data (descriptions)

## Test Mobile TOC

Refer to the "[Mobile TOC PR](https://github.com/climate-tech-handbook/climate-tech-handbook/pull/441)]" if you get lost

## To run the Newsletter markdown script
- `node markdown-map.js`
- See [full documentation instructions](markdown-generator)

## To predict Drawdown Solutions
- we used the [SBER Pretrained Model](https://www.sbert.net/docs/pretrained_models.html)
- **TODO** figure out to check prediction accuracy

[Scratchpad](scratchpad)
