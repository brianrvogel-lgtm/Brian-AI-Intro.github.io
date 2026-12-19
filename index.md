# Introduction to AI

## Assignment 1

### Digital Twin

#### **What emerging technology did you choose? How is AI being used to support this technology?**
##### Digital Twin technology allows me to develop models of the supply chain where I can create scenarios and test hypotheses without making large capital investments.  I use AI to help build and challenge these models, recommend variables and sensitivities to test, and evaluate how changes could affect key supply chain KPIs.  AI also helps me pressure-test different ideas from multiple perspectives and communicate complex modeling outputs to non-technical audiences.

#### **How does the use of AI and this technology affect everyday life?**
##### AI-supported Digital Twin modeling has allowed me to get to potential solutions much faster.  I use AI to review both the models and supporting presentations from the perspectives of different stakeholder groups.  This helps me anticipate questions and concerns before decisions are made and communicate recommendations more effectively.  It also helps me clearly distinguish where I am seeking input or alignment from areas that have already been decided or are considered non-negotiable.

## Assignment 2

### Machine Learning Research

#### **Explain at Least Two of the seven steps of Machine Learning as you would explain to a friend that knows nothing about Machine Learning.**
##### **Evaluation:** Using a smaller sample of your original dataset that is outside of the initial group and running it through your model to see how it responds. It's important to use a separate group of data because the original data was used to make the algorithm, and you want to understand how it would operate in the real world. Same prinicples of making sure the data in the dataset is randomized as well will ensure the model doesn't have a pattern built into it that was unintended.

Prediction:  Is how good your model is at delivering its intended results.  This should depend on the situation: a normal model that gets the answer right 80% of the time should be considered good, but a model built to assess medical conditions should have a higher level of accuracy.

##### **What application of Machine Learning did you discover while researching?** As I was researching this topic, I thought of the repetitive tasks we do every day in our manufacturing facilities.  One area interested me the most we have several individuals that review our paper records of our manufacturing batches to ensure they comply with good documentation practices.  At one of our facilities, we have an extremely high rate of documentation errors because they are newer to the process of filling out these records.  I believe why we have these errors is that the time between recording Information and getting feedback is too long, and I thought machine learning could help to give them real-time feedback on the documents itself.

As I researched this topic, I found out that there are commercially available tools on the market to do this.  As companies have looked to deploy them, they have had to find the right ethical boundaries around how far to take them to ensure they stay in compliance with regulatory laws.  This review process couldn't be completely automated but probably could be a great first step prior to a human reviewing them, as we would be looking for something higher than an 80% success rate.

## Assignment 3

### Machine Learning Model

#### **Teachable Machine** uses machine learning to come up with solutions to an arbitrary problem by using a supervised learning environment to identify certain characteristics of images or sounds that are similar between the various classes of categorized files you provide to it as an input.

**Application of Teachable Machine:** I used images of some products we are producing on a manufacturing line and wanted to see if the machine could detect whether it produced a good tray or a bad tray.

**Problem trying to solve:** If bad trays are intermixed with good trays, when they are combined together, the whole batch of product could become bad product.  By placing a camera and Machine Learning in conjunction with a reject mechanism, you could prevent the bad trays from intermingling with the rest of the good product.  By identifying the problem at the source, you can isolate the defect and minimize the overall impact.

**Why I chose this application:** It would be impractical to have an operator inspect each tray and manually toggle a reject.  This would be costly and prone to error if you can automate the process with Machine Learning, you would produce a better-quality product, with fewer rejects, which would be a win for our consumers.

**Machine Learning Model:** https://teachablemachine.withgoogle.com/models/wzvPCJK7_/

## Assignment 5

### Natural Learning Processing

#### **Choose a classic novel, download it, and upload it into an LLM and interact with it** 
I chose the King James Bible and uploaded it into Copilot.  I did this because I wanted to challenge it to summary a large document and understand how quickly it could do it.  It turns out really quickly, but when I challenged it more, it admitted to using source material outside what I provided.  When I asked it to summarize just based on the source document, it did that quickly as well, but I am a little skeptical that it did it just based on the source material.

** How I interacted with the LLM**
After I got a summary, I asked it to compare and contrast modern-day Christianity to the beliefs, customs, and practices found in the document.  It did a good job of drawing the line between the differences and did a nice job of being objective about those differences, which could be a challenge for most humans.  After that, I asked it to put the document into historical context because I was curious how much when the document was written influenced the book.  It turns out a fair amount, which I imagined to be the case even if it's a list of stories handed down from the beginning of time; you have to imagine that when the document was finally written, those writers incorporated things that were relevant to them at the time.  Lastly, I asked it, if it had to write a modern-day "testament" what some themes would be and how it could connect it back to the Old and New Testament.  It did a great job of capturing modern issues and position shifts and I was surprised how little modern day Christianity positions were not incorporated in the outline of this new chapter.

**Limitations**
I find it very hard to distinguish between material you provide and other material the LLM may have access to.  If you aren't specific in the questions you ask, it's very likely you will get a mixture of both.  The reference if asked for are helpful it's a good way of giving you confidence on how it arrived at its conclusion.

**Patterns and Observations**
The output was provided in outline form, with a lot of bullets, tables, and references.  I think the references are interesting and believe it's something we are looking for today because there is a level of skepticism about the output it is providing.  I imagine over time this will evolve. Will we get more confidence and not require the references, or less either way? Time will tell.

## Assignment 6

### Survival of the Best Fit

#### **Motivating Factors for implementation of Machine Learning in the hiring screening process**
During the game, a sense of urgency was created by the investors who wanted to see results fast; the scale of the company was shifting from a small 3-person team to a medium-sized company with this large investment from an outside group.  To deliver on commitments to investors, they needed to add additional resources quickly and scale their business. I have been in this situation multiple times in manufacturing. The business requirement doesn't change regardless of whether you have people, and finding the right balance between hiring quickly and ensuring you build the right team is critical.

#### **"Good" situations within the game**
Leveraging Machine Learning saved the recruiter time; it converted their resume into objective, measurable metrics like relevant work experience, schooling, and motivation. The results were tailored to the hiring manager through a process of reviewing what they have said "Yes" and "No" to in the past and evaluating the candidates against that scoring.  The ML model also used a larger dataset from a reputable and successful organization to augment the data, giving some credibility to the model.

#### **"Bad" situation within the game**
No one at the organization seemed to understand how the LM model worked.  They were happy with the results, time to fill, but were not monitoring unintended consequences, and qualified candidates were getting rejected.  This created risk for the organization because they unknowingly added bias to the process and opened them up to litigation.  Bias was created through the hiring manager's initial screening and the external dataset they assumed was good based on the organization's success.  Ensuring you have balanced KPI's and you continue to monitor the results can help mitigate some of the risk exposed in this example.

#### **Do Different**
I think it's dangerous to assume that just because this model worked at a different organization, it is right for you.  Having a strong understanding on how it was built will allow you to assess if it is trained the right way to fit your Business need.  I would think a model that leveraged a large organization's dataset is very different from the organization that we were hiring for in the game.  A start-up has very different needs than a more mature company.  Having a strong, balanced KPI will help flesh out and tune the model as well.  This game largely focused on speed to fill and bypassed other metrics like retention, employee success, and engagement that could more holistically assess the candidates.  To make sure the model continues to evolve and is not a set-and-forget tool, building in a process of continuous review will help the tool become more successful and minimize risk of unintended consequences. A deeper understanding of how the model works and the process of building the model will allow leaders to better challenge it upfront and defend it on the backend when it fails.



