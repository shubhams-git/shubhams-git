<img src="./art/grid.svg" width="100%" alt="Shubham Sharma, AI and full-stack developer. A robot stands on the left of an isometric maze, with an orange flag on the right.">

**Can you get the robot to the flag?** Move one tile at a time, edge to edge. The purple blocks are walls.

<details>
<summary>Reveal the shortest route and how I found it</summary>

<img src="./art/route.svg" width="100%" alt="One 16-move solution. From the robot, go down-right once, down-left once, down-right twice, up-right twice, down-right twice, up-right four times, down-right three times, then up-right once.">

The tempting route goes straight for the flag. The trick is to take a step away from it early and slip around the end of the first wall.

I used **breadth-first search** to check the answer. It visits tiles in order of distance from the robot. The flag first appears at 16 moves, so no shorter route exists.

This puzzle is based on my [Robot Navigation Visualizer](https://github.com/shubhams-git/AI-Project-Algorithm-Visualizer). You can run six search algorithms on the same map in Python and Pygame, or [compare the implementations](https://github.com/shubhams-git/AI-Project-Algorithm-Visualizer/blob/master/Agent.py).

</details>

## What I build

I work across Python, FastAPI and React. A question behind much of my work is how to get from a folder full of financial documents to a chart that tells you where a business is headed.

### [Universal Data Extractor](https://github.com/shubhams-git/universal-extractor)

A scanned invoice and an Excel workbook can hold the same information. My Python tool detects the file type, converts Office documents to PDF when needed, and uses Gemini to extract JSON. [See how it handles each format](https://github.com/shubhams-git/universal-extractor/blob/master/main.py).

### [Financial Projections API](https://github.com/shubhams-git/ocr-engine)

I built a FastAPI service that reads financial PDFs and CSVs and produces forecasts for revenue, expenses, gross profit and net profit. [Explore the backend](https://github.com/shubhams-git/ocr-engine/tree/master/backend).

### [Projections Visualizer](https://github.com/shubhams-git/projections-visualizer)

How far is a business from its target? I built a React dashboard that plots actuals, forecasts and goals together. You can isolate a metric, toggle each series and hover over a month to compare the numbers. [Explore the charts in React and Recharts](https://github.com/shubhams-git/projections-visualizer/blob/master/src/App.jsx).

---

[Connect on LinkedIn](https://www.linkedin.com/in/ss-shubham-sharma/) &nbsp; · &nbsp; [View my credentials](https://www.credly.com/users/shubham-sharma.ccac7455) &nbsp; · &nbsp; [Browse all repositories](https://github.com/shubhams-git?tab=repositories)
