# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  

### Link to visualization

[TTC LRT Delay on OpenData](https://open.toronto.ca/dataset/ttc-lrt-delay-data/)

## Visualization image
This markdown is for this visualization, completed in R.

![R Leaflet plot showing Line 6 layout with amount of delays and total number of delays.](./assignment_3_R_plot.png "R plot for Assignment 3")

## Visualization description
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    
    I used the Leaflet package, a program originally from Javascript, adapted for R. The code is written in R markdown format, and is interactive when used in IDEs such as Rstudio and VisualStudioCode, provided you have the Tidyverse (data manipulation written for this program) and Leaflet. 

    > Who is your intended audience? 
    The intended audience for a visualization like this would be for laymans living in Toronto, especially those living near the new Line 6, and I would expect it in media such as the Toronto Star, Spacing Magazine, or the Local.  

    > What information or message are you trying to convey with your visualization? 
    This visualization is intended to showcase where the delays are occuring within the new LRT, i.e. bottlenecks, as well as try to show how long delays are taking on average. 

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    
    The focus for this visualization was aesthetics, rather than accuracy. This was applied to the choice of graph, a map, and the scaling of the visualization, where the focus was on how nice it looked rather than if it was a completely accurate representation. 


    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

    An R markdown file was used to follow every step of the data cleaning / manipulation process and subsequent visualization. Comments were added to ensure code was accessible and clear. 
    
    > How did you ensure that your data visualization is accessible?  

    While not shown in the screenshot, the visualization is interactive and has a popup of the average number of delays, for those who may not be able to distinguish the colours. The use of 'green, yellow, and red' was to utilize known colours that resemble go, slow, and stop for those who may not be fluent in English. 
    
    > Who are the individuals and communities who might be impacted by your visualization?

    This is a visualization of Line 6 LRT delay data, which has been covered much in local media. Affected communities are those who live along this line, such as Rexdale and Jane + Finch, which are historically home to marginalized and low-income communities.    
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

    Since a map visualization can only show a limited amount of information without becoming overwhelming, I chose the main message which is how long delays are along the route on average and in total.
    
    > What ‘underwater labour’ contributed to your final data visualization product?

    Much of the data collection work on recording delays is thanks to the Toronto Transit Commission. A key form of underwater labour, i.e. not fully appreciated in the dataset, are the local advocates for transit, such as city councillors and groups such as TTCriders, who ensure the government is accountable and transparent over the performance of this new light rail line.

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 11/02/2025`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * This file (assignment_3.md)
        * Two data visualizations 
        * Two markdown files for each both visualizations with their written descriptions.
        * Link to your dataset of choice.
        * Complete and commented code as an appendix (for your visualization made with Python, and for the other, if relevant) 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
