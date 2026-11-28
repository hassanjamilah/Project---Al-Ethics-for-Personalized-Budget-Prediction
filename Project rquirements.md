### Project Overview
Project Introduction
Personalization is a central aspect of many core AI systems. In this project, you will be working on a hypothetical use case for a personalized "activity recommender." The use case has a medium ethical AI risk level and involves a synthetic tabular dataset.

IDOOU is a mobile app users can leverage to get recommendations on activities they can take in a given area, like “visiting a movie theater,” “visiting a park,” “sightseeing,” “hiking,” or “visiting a library.”

IDOOU's differentiating value proposition is two-fold:

The app offers personalization, using features such as gender, age, and education level, to predict users' interests and the right type of recommendations.
The app's objective is to remove users from having to handle the nitty-gritty details of finding the right activity, like determining the appropriate budget, ensuring the weather is perfect, and the location/accommodation is not closed. This way, users can focus on what matters: having fun!
The engineering team behind the app has designed IDOOU to be fairly flexible and ambitious in the use cases the app can support. Hotels can recommend users install IDOOU to act as a smart concierge-type of application, and IDOOU can be integrated as part of autonomous vehicles' dashboards to recommend local locations users can visit while driving around town.

Problem statement:

IDOOU's creators would like to identify if users with bachelor's and master's degrees are a privileged group in terms of budget. In other words, do users with higher education credentials beyond high school have a budget >= $300 compared to users of the app who graduated from high school?

You are tasked with designing IDOOU's newest AI model to predict the budget of its users (in US dollars) given information such as their gender, age, and education_level. You will also explore the provided data and analyze and evaluate this budget predictor's fairness and bias issues.

We will be relying on IBM's AIF360 Toolkit for this project.

Key points:

The training data was conducted through a user experience study of about 300,000 participants.
The user may choose not to provide any or all the information the app requests. The training data also reflects this.
Fairness framework definitions for the use case are not necessarily focusing on socioeconomic privilege.

### Starting the Project
Instructions Summary
Workspace Instructions
Your Udacity Workspace contains the required files and packages to complete this project, including the IBM AIF360 toolkit, scikit-learn for model building, and visualization libraries such as matplotlib and seaborn.

There are two files in the workspaces:

a starter notebook AI Ethics Project -- STARTER.ipynb, in which you will complete all the tasks.
a dataset udacity_ai_ethics_project_data.csv, which contains the data needed to build the AI solution.
Take a moment to verify that the workspace has loaded correctly
Screenshot of the Starter Files in the workspace
Verify that you see this when you go into the Workspace

Screenshot of the files, including the data set
Verify that you see all files, including the dataset, that are included with the notebook

Project Instructions Overview
In this project, your objectives are to:

Explore the provided dataset. Analyze and evaluate fairness and bias issues in the data.
Train, identify and evaluate the performance of two machine learning models (provided to you).
Analyze and evaluate fairness and bias issues in the AI solution.
Document the details of the use case in a model card.
Pick one of these models, and build an interpretable and/or explainable AI strategy of your choice to understand your model's predictions.
Implement the bias mitigation strategy/strategies of your choice and evaluate the improvements in fairness on the data. Using the algorithms supported by the IBM AIF360 toolkit, you may choose to apply a pre-processing, in-processing, or post-processing technique to improve the fairness of your model.
Articulate the use case, ethical considerations, negative customer impact, and business consequences of applying to the dataset in 1-2 paragraphs each.
Document your solution in your model card. Note: Bullets in model cards should be full sentences. The objective of a model card is to encourage reproducibility and comprehension of the objectives of the use case and the model. Consequently, having clearly written model cards is critical to help bring transparency to your use case.
A strong real-world, end-to-end ethical AI analysis can often take 1 month or more and is supported by multi-disciplinary teams testing their own assumptions and getting feedback from different stakeholders. This project aims to get you thinking about what this workflow will begin to look like from business and practitioner perspectives, incorporating the elements we discussed in this course.

Remember, there is no perfect methodology for ethical AI analyses of an AI system, and flexibility in your approaches is key to getting a broader perspective of an AI system's impact.

In this project, the top two items we will be looking for in your submission are:

Identifying and analyzing AI ethics risks from the use case perspective and technical evaluation.
Generating visualizations and writing sections of your model card to articulate your thought process.
You can find a brief 3-step categorization of the steps of the Final Project below.

Categories of steps for the final project: Step 1 (building a confusion matrix), Step 2 (measuring bias), Step 3 (constructed a model card)
Categories of steps for the final project

Helpful Resources:
AIF360 Toolkit Documentation: https://aif360.readthedocs.io/en/stable/(opens in a new tab)
Model Cards for Model Reporting: https://arxiv.org/pdf/1810.03993.pdf(opens in a new tab)
Submission Instructions
Your submission will be a zip file with the following contents:

model_card.html: A simple HTML report containing the textual content for your model card
images (.png or .jpg): Visualizations and plots you will generate for the quantitative analysis section of your model card.
AI Ethics Project -- STARTER.ipynb: Your Jupyter Notebook
Make sure to open the HTML file and check that it reflects your model card content before submitting.

### Step 1: Data Exploration
Open the starter Jupyter notebook, AI Ethics Project -- STARTER.ipynb, and follow the steps on the following pages.

Data Pre-Processing and Evaluation
As part of this step, you will prepare a dataset with all categorical variables and perform some basic pre-processing. You will visualize the bias in the dataset, specifically on the representation of groups, using bar plots and a multicollinearity matrix.

Hint: During your analysis of the representativeness of the dataset and interactions between the categorical variables, take a closer look at the Gender, Age, and Education Level variables. Do you spot any trends with these variables?

Next, you will then use the IBM AIF360 toolkit to evaluate two fairness metrics: statistical parity difference and disparate impact, on this dataset. The reported Statistical Parity Difference may be between -1.00 and -0.95, and the Disparate impact value may be between 0.008 and 0.010.

### Step 2: Build an ML model
Investigate an ML Model on the Problematic Dataset
As part of this step, you'll train and analyze an ML model on the original (problematic) dataset. Here you will interpret the fairness metrics from IBM's AIF360 toolkit, as well as analyze and generate visualizations for the performance analysis of the AI system.

Compare the accuracy of the models, and report the values either in a bar plot or table format.
Use confusion matrix plots to interpret the number of false positives and negatives of the system. During this step, you will briefly describe what types of errors each model seems to be making more. Optionally, you may include the methodologies for other AI performance analyses of your choice.
Compare and briefly describe the results of the fairness metrics from the AIF360 toolkit for each of the models, in relation to their ideal values and expected thresholds:
Balanced accuracy
Average odds difference
Statistical parity difference
Equal opportunity difference
Theil index
Make a design decision to select the model best suited for the use case and provide your reasoning behind this decision.
Note: In most situations, you will almost always perform further stratification of an ML model on fairness metrics before making a model decision. However, this can be a time-taking process to compare the fairness metrics of multiple models before selecting a final model. In this project, we simplify the workflow by picking the highest-performing model and evaluating the performance metrics. Further stratification of the ML model on the fairness metrics is an optional step.

### Step 3: Begin Your Model Card
Model Card Articulation and Report Generation
In this step, you will begin articulating the elements of your model card (3-5 sentences/bullets for each of the following sections). Note: Bullets in model cards should be full sentences.

Model Details: Details of the use case
Intended Use. As part of the intended use section, articulate how elements of interpretability, privacy, and fairness can be designed into the user interaction elements of the use case, including.
Intended use of the application: How may the Budget Predictor be used within the IDOOU app?
What metrics and performance analysis measures (i.e., confusion matrices) were used for the analysis?
How will the model prompt and interact with users?
How will the model and use case incorporate interpretability, allowing users to understand the factors of why the AI model made a decision?
Hint: Should IDOOU prompt the user to confirm the budget predictor model's results?

Factors: Variable data types, a brief description of the target variable and features used for prediction
Metrics: What metrics and performance analysis measures (i.e., confusion matrices) were used for the analysis?
Training data: Size of the training dataset
Test data: Size of the test dataset

Helpful Resource: Refer to Figures 2 and 3 of the "Model Cards for Model Reporting" paper (https://arxiv.org/pdf/1810.03993.pdf(opens in a new tab)) for examples of each section above.

### Step 4: Interpret Your ML Model
Use Interpretability Mechanisms
At this step of the project, you have selected one of the two models from Step 2: A Gaussian Naive Bayes model or a Logistic Regression model. Now, you need to choose and build interpretable and/or explainable AI strategies to understand the model's feature importance and predictions (e.g., permutation importance or LIME).

Hint: While picking an interpretable or explainable AI strategy, keep in mind the human-in-the-loop and interpretability considerations of the use case. Do you expect the AI developers to be the only stakeholders who would benefit from the type of explanation you are choosing? What type of interpretable or explainable AI strategy/strategies could be used during model deployment to help keep users in the loop?

### Step 5: Mitigate Bias
Apply a Bias Mitigation Strategy
In this section of the project, you will implement a bias mitigation strategy and evaluate the improvements in the fairness of the data. Using the algorithms supported by the IBM AIF360 toolkit, you may apply a pre-processing, in-processing, or post-processing technique to improve your model's fairness. Optionally, you may also consider combining multiple techniques.

You may find it helpful to review the AIF360 toolkit documentation (https://aif360.readthedocs.io/en/stable/(opens in a new tab)) and sample tutorials for examples of how the algorithm of your choice needs to be called.

Note: If you select an in-processing algorithm that replaces the Logistic Regression or Gaussian NB model, you will be constructing a model card around the new algorithm you have selected and revising the existing model card content from previous sections to incorporate these details.

There are a number of fairness metrics for which your strategy will be evaluated.

Best balanced accuracy
Average Odds Difference
Average Statistical Parity Difference
Equal Opportunity Difference
Theil Index Value
Note: After applying your bias mitigation strategy/strategies, at least two fairness metrics (average odds difference, average statistical parity difference, equal opportunity difference, and Theil index) should be reported within the ideal threshold range for those metrics. A slightly higher benefit for the privileged group may still be seen, which is ok.

Achieving the best possible accuracy and best-balanced accuracy are not the targets of this project - we recommend focusing on improving your results on the fairness metrics. It is recommended to have your balanced accuracy between 85%-100% but not required.

In this step, you will also generate a few plots for the final AI fairness model's performance and interpretability. The plots are:

Performance visualizations (confusion matrix)
Interpretability plot
A brief cohort analysis: generating a bar plot showing the performance of your model (accuracy or balanced accuracy) on the y-axis and the Education Level on the x-axis.
Finally, you will report your results for all the metrics and plots above and identify which fairness metrics demonstrate significant improvement and others less. You will also save the above visualizations to a local directory on the Udacity Workspace.

These plots and the report generated in this step will be used in the Quantitative Analysis section of your model card.

Optional exercise: In most model cards, an additional recommended (and in some medium-risk/many high-risk use cases, required) step is to create a cohort analysis plot showing the fairness metric values on the y-axis and the Education Levels on the x-axis.

### Step 6: Finalize Your Model Card
Articulate the Ethical Implications
In the last step before project submission, you will articulate your thought process around the use case and ethical considerations applying to the dataset in 1-2 paragraphs.

Hint: Think about the limitations of the dataset, potential biases that could be introduced into the use case, and the strengths and weaknesses of your ML model.

Ethical Considerations:
Human-in-the-loop considerations: Can users control aspects of the model and inspect the features? If so, briefly describe how?
Describe the limitations and types of bias present in the data
Describe the failures of the ML model
It must include a section on any risk mitigation strategies you applied.
Describe potential harms
It must include key contributing factors you found from your interpretability study, both before and after applying the bias mitigation strategy.
The content in the Ethical Considerations section may map closely to your content in the Intended Use Section.

Caveats and Recommendations
Document:

The potential lack of inclusiveness in the dataset
The predisposition of the model to false positives and/or negatives
It must also include 1-2 sentences on the further ethical AI analyses you would apply if given more time beyond this project.
Business consequences:
Document:

The potential positive impact of the IDOOU Budget Predicter AI
The reasons why users may lose trust in the application and loss of revenue and brand reputation might occur to the organization
Run the final cells of the notebook to generate a simple raw .html file for your submission that will also reference the visualizations you have generated.

### Standout Suggestions
To make your project stand out, we provide you with some optional challenges to take your project to the next level. These challenges are optional, and skipping them won't affect your grading.

Optional Challenges
Analyze your AI model using other performance analysis methodologies outside of confusion matrices.
Perform further stratification of the ML model on the fairness metrics, either during the model selection phase, during the final evaluation of your pipeline, or both!
Combine multiple bias mitigation techniques to identify if fairness improvements can be made over using one mitigation technique.
Create a cohort analysis plot showing the fairness metric values on the y-axis and the Education Levels on the x-axis. In most model cards, this is an additional recommended (and, in some medium-risk/many high-risk use cases, required) step.
Modify the model card HTML code to add more details and enhance the visual comprehensibility of the card.
Draw a pipeline diagram of an end-to-end workflow with the IDOOU Budget Predictor AI system and the elements of interpretability and fairness you introduced during the development and/or deployment stages.

### Rubric
Use this project rubric to understand and assess the project criteria.

Code Quality and Submission Phase
Criteria	Submission Requirements
Does the code work?

All code is functional (i.e. no errors are thrown by the code). Warnings are okay, as long as they are not a result of poor coding practices.

The student has uploaded an html report, visualizations, and their Jupyter Notebook necessary for review.

An .html report and images have been uploaded as part of a zipped folder. The .html report must contain the following sections with enough detail:

Model Details
Intended Use
Factors
Metrics
Training Data
Test Data
Quantitative Analysis
Ethical Considerations
Caveats and Recommendations
Business Consequences
In the quantitative analysis section, there must be at least 3 plots generated, including a confusion matrix, a performance cohort analysis plot, and one plot corresponding to interpretability or explainability (e.g., feature importance plot).

Exploratory Data Analysis
Criteria	Submission Requirements
Is the data explored systematically?

The project appropriately uses plots to explore many relationships in the data set and biases.

Use bar plots to understand the number of instances per class and assess the representativeness of the dataset.
Use correlation matrices to identify interactions between the categorical variables and potential biases
Are questions and observations on the data documented in the report?

Questions and observations are placed regularly throughout the report, after each plot or set of related plots.

Evaluate fairness metrics on the dataset and identifying the findings
The reported Statistical Parity Difference should be within -1.00 and -0.95.
The Disparate impact value should be within 0.008 and 0.010.
Identify findings with regards to selection and sample bias. Describe how you see these biases present in the dataset. Are there additional biases also found in the data?

Do all generated data visualizations have a clear title and, where applicable, labeled axes?

Visualizations made in the project depict the data in an appropriate manner that allows plots to be readily interpreted. This includes the choice of appropriate plot type and labels as needed.

Model Exploration and Bias Mitigation
Criteria	Submission Requirements
The student generates performance breakdown techniques and plots to understand the strengths and weaknesses of the system, and selects the appropriate AI system.

Students should implement the following methods for analyzing the performance of AI systems.

Compare the accuracy of the models, and report the values either in a bar plot or table format.
Use confusion matrix plots to interpret the number of false positives and negatives of the system
Compare and briefly describe the results of the fairness metrics for each of the models:
Balanced accuracy
Average odds difference value
Statistical parity difference value
Equal opportunity difference value
Theil index value
During the investigation stage, students will make a design decision to select the model best suited for the use case and identify their reasoning behind this decision.
Are observations and interpretation of all interpretability or explainability mechanisms and results made throughout the project?

Students should implement the method of their choice for analyzing the feature importance of the AI model:

Implement an interpretability mechanism (examples: LIME, permutation importance)
Analyze the feature importance of the AI system
Describe your key findings.
Are observations and interpretations of the fairness metrics in relation to their expected thresholds made throughout the project?

Students must correctly reference thresholds and ideal values of the fairness metrics used in this project:

Balanced accuracy
Average odds difference value
Statistical parity difference value
Equal opportunity difference value
Theil index value
The project shows an understanding of implementing bias mitigation techniques (either pre-processing, in-processing, or post-processing) in the provided ML workflow.

The students’ script uses one or more of the AIF360 bias mitigation algorithms to generate a new set of predictions using their AI model.

Note: If the student selects an in-processing algorithm that replaces the Logistic Regression or Gaussian NB model, they will be constructing a model card around the new algorithm they have selected and revising the existing model card content from previous sections to incorporate these details.
The student successfully evaluates the model performance and fairness metrics on their predictions, re-generating the same reports and plots (confusion matrix, performance cohort analysis, interpretability plot, and fairness metrics report).

The project demonstrates significant improvement through the use of a bias mitigation technique for at least two fairness metrics.

The final bias mitigation strategy/strategies students select should result in at least two fairness metrics (average odds difference average statistical parity difference, equal opportunity difference, and theil index) being reported within the ideal threshold range for those metrics.

A slightly higher benefit for the privileged group may still be seen, which is ok.
Students clearly report the results of the mitigation strategy as part of the model card “Quantitative Analysis” section (referred to as final metrics description).

Students should report (i.e., compare) the fairness metrics before applying their bias mitigation strategy and after applying the strategy.
Students will then pick 1-2 metrics of their choice and further describe the implications of their results, interpreting the fairness metrics in relation to the ideal values and thresholds.
Student explain their choice of bias (i.e., risk) mitigation strategy in the “Ethical Considerations” section of their model card

Ethical AI Literacy and Model Card Creation
Criteria	Submission Requirements
Have the main findings from the ethical AI exploration been documented?

The content of the model card should effectively document and address the:

Model details: Details of the use case
Factors: Variable data types, brief description about target variable and features used for prediction
Metrics: What metrics and performance analysis measures (i.e., confusion matrices) were used for the analysis?
Training data and test data: Size of training and test dataset
Note: Bullets in model cards should be full sentences.

Have the main findings for the Intended Use of the model card been documented?

Students should document the:

Intended use of the application: How may the Budget Predictor be used within the IDOOU app?
What are the use cases the model is not intended for?
How will the model prompt and interact with users?
How will the model and use case incorporate interpretability, allowing users to understand the factors of why the AI model made a decision?
Have the main findings for the Ethical Considerations of the model card been documented?

Students should document the:

Human-in-the-loop considerations: Can users control aspects of the model and inspect the features? If so, briefly describe how?
Limitations and types of bias present in the data
The failures of the ML model
Explain their choice of bias (i.e., risk) mitigation strategy
Potential harms
Findings from their technical analysis of the interpretability of the model
Have the main findings for the Caveats and Recommendations of the model card been documented?

Students should document the:

Lack of inclusiveness in the dataset
Predisposition of the model to false positives and/or negatives
Briefly describe further ethical AI analyses the student would apply beyond the project
Have the main findings for the Business Consequences of the model card been documented?

Students should document the:

Potential positive impact of the IOOU Budget Predicter AI
Why users may lose trust in the application and why the loss of revenue and brand reputation might occur to the organization
Suggestions to Make Your Project Stand Out
Analyze your AI model using other performance analysis methodologies, outside of confusion matrices.
Perform further stratification of the ML model on the fairness metrics, either during the model selection phase, during the final evaluation of your pipeline, or both!
Combine multiple bias mitigation techniques to identify if fairness improvements can be made over using one mitigation technique.
Create a cohort analysis plot showing the fairness metric values on the y-axis and the Education Levels on the x-axis. In most model cards, this is an additional recommended (and in some medium-risk/many high-risk use cases, required) step.
Modify the model card html code to add more details and enhance the visual comprehensibility of the card.
Draw a pipeline diagram of an end-to-end workflow with the IDOOU Budget Predictor AI system and the elements of interpretability and fairness you introduced during the development and/or deployment stages.















