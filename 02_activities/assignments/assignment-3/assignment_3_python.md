# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  


### Link to visualization

[TTC LRT Delay on OpenData](https://open.toronto.ca/dataset/ttc-lrt-delay-data/)

## Visualization image
This markdown is for this visualization, completed in Python.

![Matplotlib object showing a line, bar, and circle graph of delays by date, time of day and vehicle respectively.](./assignment_3_python_plot.png "Python plot for Assignment 3")

## Visualization description
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    
    I used the MatPlotLib package, the visualization package for Python.

    > Who is your intended audience? 
    The intended audience for a visualization like this would be for presentations to authorities responsible for Line 6, namely Metrolinx, the provincial transit operator, and the Toronto Transit Commission. 

    > What information or message are you trying to convey with your visualization? 
    This visualization is intended to showcase when the delays occurred in December, when delays occur most often during operation, and which vehicles are causing the most delay.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    
    The focus for this visualization was accuracy rather than aesthetics. This was applied by what type of visualizations were chosen being usual ones such as a line, bar, and pie graph. Furthermore, minimal data clean-up was performed for this visualization (i.e. only erroneous data was removed) to ensure complete accuracy. 

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

    An Jupyter Notebook was used to follow every step of the data cleaning / manipulation process and subsequent visualization. Comments were added to ensure code was accessible and clear. 
    
    > How did you ensure that your data visualization is accessible?  

    Clean annotations were used in each visualization. Despite choosing a red palette, additional annotations such as percentages were added for clarity. 
    
    > Who are the individuals and communities who might be impacted by your visualization?

    This is a visualization of Line 6 LRT delay data, which has been covered much in local media. Affected communities are those who live along this line, such as Rexdale and Jane + Finch, which are historically home to marginalized and low-income communities.    
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

    I chose features that would be most relevant to decision-makers for the new light rail. This meant focusing on when delays occured, and what to learn from it (i.e. delays occured during the snowstorm, delays happen most during 10am and 3pm). 
    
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
