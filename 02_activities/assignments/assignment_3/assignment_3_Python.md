# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
    > Chosen dataset: ob_report_2026 from Outbreaks in Toronto Healthcare Institutions last updated on January 29, 2026 (Link: https://open.toronto.ca/dataset/outbreaks-in-toronto-healthcare-institutions/)
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    > This data visualization was created with Python version 3.11.13.

    > Who is your intended audience? 
    > The intended audience includes: all potential knowledge users such as individuals responsible for infection prevention and control; administrators, directors and managers responsible for monitoring, managing and reporting outbreaks to Toronto Public Health (TPH); staff, patients and residents of the healthcare institutions; those involved in sanitation protocols and the general public. 
    
    > What information or message are you trying to convey with your visualization? 
    > This visualization is a heat map. Heat maps display patterns and are useful when visualizing variance across several variables (https://datavizproject.com/data-type/heat-map/). This visualization depicts the frequency of active outbreaks across outbreak settings and causative agents. Based on the visualization, there is a higher frequency of outbreaks in long-term care homes (LTCH), however, the causative agent is pending. There is also a relatively high frequency of respiratory syncytial virus in LTCH. The colour gradient represents the number of outbreaks, with a darker colour indicating higher frequency. 
    
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    > The following aspects were considered: axes labels, titles, colour. To apply these considerations, I wrapped the x-axis text and ensured the font was 12 points or greater and from the sans-serif family (Arial) to maintain readability. I also changed the rotation and horizontal justification of the axis labels and the heat map colour.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    > The tool used to create this visualization (Python) is a programming language with libraries specifically for data visualization. It is a free and open source that requires coding knowledge. Python generates reproducible visualizations that can be checked when the data, code and analysis methods are available to other researchers. Using the commented Python code in Appendix 2 and the ob_report_2026 dataset, the steps to generate this visualization can be repeated, yielding the same output. 
    
    > How did you ensure that your data visualization is accessible?
    > The Blues sequential colour palette was used. Sequential palettes are ideal for data with values progressing from low to high as shades of a single colour symbolize values increasing by transitioning from light to dark (https://www.geeksforgeeks.org/data-visualization/assigning-colors-to-values-in-a-seaborn-heatmap/). There are data labels on each axis and clear axis and graph titles. Additionally, the typeface of the text is Arial and the font is 12 point or larger, ensuring more accessibility.   
    
    > Who are the individuals and communities who might be impacted by your visualization?  
    > The individuals who may be impacted are those who are employed at healthcare institutions in Toronto, patients, residents or potential visitors of these institutions, TPH employees working to prevent and control these institutional outbreaks and individuals living in surrounding communities.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization?
    > To compliment the first graph and provide additional useful information, the dataset was restricted to 'Active' cases only and the following features plotted: Outbreak Setting, Causative Agent-1 and Causative Agent-2 concatenated since there was only 1 incidence with more than one causative agent. Therefore, Date Declared Over was not explicitly used in either visualization. Additionally, instead of specific institutional details such as name and address, Outbreak Setting (e.g., LTCH) was used.  
    
    > What ‘underwater labour’ contributed to your final data visualization product?
    > The 'underwater labour' includes the individuals at the institutions reporting this data, individuals at TPH who are facilitating the collection and accessibility of this data as it is an open source and the designers of the programming language (Python), its colour palettes and data visualization features.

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
