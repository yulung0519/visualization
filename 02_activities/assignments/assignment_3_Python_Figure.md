# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 

    > What software did you use to create your data visualization?
    Python. 
    When there were fewer than 5 incidents, the dataset displays "< 5" to protect confidentiality. In the assignment, I changed the cells "<5" to "3" to make it easier to draw the plot. Below is the link to the original dataset:
    https://open.toronto.ca/dataset/fatal-and-non-fatal-suspected-opioid-overdoses-in-the-shelter-system/


    > Who is your intended audience? 
    Public health officers and policy makers. 
    
    > What information or message are you trying to convey with your visualization? 
    Slightly different from the Excel visualization, I am trying to show the trends of fatal and non-fatal overdoses before and after COVID-19. The connected scatterplot clearly showed that there is an increase in the total number of both fatal and non-fatal overdoses, with fatal overdoses increasing drastically. However, the graph may mislead the audience into thinking that fatal and non-fatal overdoses have the same number of cases, although the two y-axes are presented on each side of the graph. Other visualization types may need further exploration. 

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    Clearly show the trends of the two types of overdoses in the shelter system. I used a connected scatterplot to show the trends across time. I plotted the actual counts of fatal and non-fatal overdoses and the year quarters on the graph. 

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    The data source is publicly available, and the Python codes are provided. It is very likely that anyone with the data source can produce the same graph using the Python code.

    > How did you ensure that your data visualization is accessible?  
    The graph used two high-contrast colours, blue and red, to represent two types of overdoses. The data labels, legend, and title are provided to help readers easily follow the graph by different colours. The typeface is the default one in Matplotlib, DejaVu Sans. This typeface addresses accessibility issues. The font size and proportional spacing were also considered when designing the graphs.     

    > Who are the individuals and communities who might be impacted by your visualization?  
    Individuals experiencing overdoses within the shelter system, as well as shelter workers, may be affected by the visualization. Additionally, public health policymakers and officials could be influenced, since the graph illustrates trends in fatal and non-fatal overdoses over time, highlighting a notable increase during the COVID-19 period. 


    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    The key elements of the dataset are counts of overdose incidents (fatal and non-fatal) and years in quarters. I excluded the ID, year, and year_stage variables because they do not provide additional information for the visualization. 
    
    > What ‘underwater labour’ contributed to your final data visualization product?
    The Ontario Office of the Chief Coroner, Toronto Paramedic Services, and the shelter system identified incidents. Analysts and IT staff may also be involved in managing the dataset. 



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
* Submission Due Date: `23:59 - 02/02/2026`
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
