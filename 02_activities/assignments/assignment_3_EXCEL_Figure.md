# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 

Please check the two individual md files for the following answers.

    > What software did you use to create your data visualization?
    Excel. In the original dataset, when a cell has fewer than 5 incidents, it displays "<5" to protect confidentiality. For the purpose of the assignment, I changed the cells "<5" to "3" to make it easier to draw the plot. 
    https://open.toronto.ca/dataset/fatal-and-non-fatal-suspected-opioid-overdoses-in-the-shelter-system/

    > Who is your intended audience? 
    Public health officers and policy makers. 

    > What information or message are you trying to convey with your visualization? 
    To show the trends in both fatal and non-fatal opioid overdose cases. Specifically, to compare the two types of overdose incidents to show that changes over time may be related to COVID-19.
    
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    I would like to compare the two trends. I used counts of fatal and non-fatal overdoses and selected the graph that combines them. For each year quarter, it shows the percentages of fatal or non-fatal cases among the total overdoses. There are three elements of the graph: the number of fatal overdoses, the number of non-fatal overdoses, and the year quarters.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
     The data source is publicly available, and the EXCEL tool is accessible for most Microsoft users. It is very likely that anyone with the data source can produce the same graph. 

    > How did you ensure that your data visualization is accessible?  
    The graph used pure, high-contrast colours to represent two categories, fatal and non-fatal death. I also uploaded the file to the colour blindness simulator website to see if it may be difficult to change. The data labels, legend, and title are provided to help readers easily follow the graph. The typeface is Aptos, a sans-serif font that addresses accessibility issues. The font size and proportional spacing were also taken into account.
    
    > Who are the individuals and communities who might be impacted by your visualization?  
    People who experience overdoses incident in the shelter system and the workers in the shelter system might be impacted by the visualization. More importantly, public health policymakers and officers might also be impacted by the visualization, as the graph shows how the number of fatal and non-fatal overdoses changes over time. 

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    The key elements of the dataset are counts of overdose incidents and periods. Both features were selected in the visualization to show the key point of the subject. 

    > What ‘underwater labour’ contributed to your final data visualization product?
    To make this dataset possible, the Ontario Office of the Chief Coroner and Toronto Paramedic Services, as well as the shelter system, were involved to identify the fatal or non-fatal incidents. Analysts and IT support staff may also be behind the scenes, populating, cleaning, and publishing the dataset. 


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
