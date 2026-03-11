# TT13-Machine_Learning_Project

The Model Fitness gym chain is developing a customer interaction strategy based on analytical data. Model Fitness has digitized some of its customer profiles. The task is to analyze them and come up with a customer retention strategy.

## Objectives:

    Learn how to predict the probability of churn (for the following month) for each customer

    Create profiles of typical users: select the most notable groups and describe their main characteristics

    Analyze the factors that most impact turnover

    Draw basic conclusions and develop recommendations on how to improve customer service:
        Identify target groups
        Suggest measures to reduce turnover
        Describe any other patterns you see with regard to customer interactions
        
## Conclusion

    The users were divided in 5 groups by a K-means model (0 to 4)
    
    Group 0 is mainly defined by regular users (groups 1 and 2) who are in the final months of their contract. During this period, the cancellation rate rises from <7% to 27%, even without a significant drop in average usage in the last month when compared to the total. The only other indicator that stood out about this group is that it tends to be composed of people who have been using the gym for less time than customers in groups 1 and 2. Because of this, it is interesting to collect more information about these customers, as well as feedback, as this behavior may indicate dissatisfaction with the environment/classes/instructors, or the loss of customers to a competitor.

    Groups 3 and 4, on the other hand, have a very high turnover rate of almost 50%. The main factor that defines these groups is that they are composed of customers who mainly use monthly contracts, although group 1 also shares this characteristic, maintaining a turnover rate of 7%. The characteristics that separate these groups from group 1 are: low total frequency and low participation in group sessions.
    To try to convert customers in groups 3 and 4 into customers in group 1, with low turnover, it is interesting to invest efforts in marketing campaigns for group classes. As these groups show a considerable drop in the month prior to cancellation, it may be worthwhile to run a campaign with incentives to increase attendance or discounts on contract renewals to try to retain these customers for longer.

    In addition, it is worthwhile to conduct a more focused analysis of the habits and customs of groups 3 and 4 to identify whether the high turnover is linked to the times and days when these groups attend the gym. Perhaps the low participation in group sessions is a symptom of the lack of these sessions at the times frequented by these groups. Or overcrowding at certain times may cause a lack of equipment, discouraging someone who is just starting out or has taken out a one-month plan to try out the environment.