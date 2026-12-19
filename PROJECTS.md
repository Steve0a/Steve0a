# Steve Oduro Amoyaw | Project walkthroughs

[Extern portfolio](https://extern.com/portfolios/steve-oduro-amoyaw#works) · [GitHub profile](https://github.com/Steve0a)

[Amazon people analytics](#amazon-people-analytics) · [HR dashboard](#hr-dashboard) · [Amazon fulfillment](#amazon-fulfillment) · [CPT Myth-Buster](#cpt-myth-buster) · [Employee groups](#employee-groups) · [Walmart reviews](#walmart-reviews) · [Bank complaints](#bank-complaints)

## Amazon people analytics

A 30-minute break can leave much less time to rest when employees have to walk across a warehouse. I investigated how scheduling and workload affect recovery and whether changing break timing could help full-time associates maintain their pace late in a shift.

![Workload findings across 132 sources](https://raw.githubusercontent.com/Steve0a/Amazon-People-Analytics/main/slides/slide-2.png)

### How I approached it

1. Mapped roles and handoffs in a fulfillment center.

2. Cleaned 124 Glassdoor reviews and 8 worker videos in Python.

3. Tagged 603 text segments and compared sentiment. Workload and scheduling appeared in 79 of 132 sources.

4. Ranked five groups and proposed a two-week pilot for full-time associates.

![How Real Break would change rest time](https://raw.githubusercontent.com/Steve0a/Amazon-People-Analytics/main/slides/slide-4.png)

**Proposed pilot** · I proposed starting the break clock when workers reach the rest area. The two-week test would compare rest scores and packages per hour with a similar zone during the final three hours of each shift. This was a pilot proposal.

[View the project on GitHub](https://github.com/Steve0a/Amazon-People-Analytics) · [Five-slide pitch](https://github.com/Steve0a/Amazon-People-Analytics/blob/main/slides/Real-Break-Pilot.pdf) · [Python notebook](https://github.com/Steve0a/Amazon-People-Analytics/blob/main/notebooks/feedback.ipynb)

## HR dashboard

An HR manager needs to know which departments hire most and where departures or pay differences deserve a closer look. I turned fictional workforce records into a Tableau dashboard that lets managers compare teams, locations and roles.

![Workforce overview in Tableau](https://raw.githubusercontent.com/Steve0a/hr-workforce-analytics-dashboard/main/images/HR%20Workforce%20Analytics%20Dashboard.png)

### How I approached it

1. Check the records — I reviewed employee IDs, salaries and hire and termination dates in Excel.

2. Standardize the data — I corrected inconsistent dates and categories.

3. Build measures — I calculated tenure, age and salary bands.

4. Design the dashboard — I connected department, location and compensation views in Tableau.

![Department-level hiring and departures](https://raw.githubusercontent.com/Steve0a/hr-workforce-analytics-dashboard/main/images/Department%20Analysis.png)

**What stood out** · Operations had the most hires, followed by Sales and Customer Service. Branches accounted for about 70% of hires. I would compare departures with team size before deciding whether a department has a retention problem.

[View the project on GitHub](https://github.com/Steve0a/hr-workforce-analytics-dashboard) · [Explore Tableau](https://public.tableau.com/app/profile/steve.o.a/viz/HRDashboard_17909717904240/HRDetails)

## Amazon fulfillment

Who takes over after an item is picked? Where does a new hire turn if something goes wrong? I used my Amazon externship research to build an independent, interactive training prototype that follows a package from arrival to delivery.

![Interactive package journey and role map](https://raw.githubusercontent.com/Steve0a/interactive-bpmn-amazon-fc/main/assets/amazon-fc-fulfillment-dashboard.png)

### How I approached it

1. Map the journey — I traced receiving, storage, picking, packing, sorting and shipping.

2. Clarify ownership — I documented who performs each task and who handles exceptions.

3. Build the walkthrough — I turned the process map into clickable role cards, a guided story and a 3D warehouse view.

4. Connect the steps — Each card identifies the next handoff.

**Training use** · A new employee can follow one package through the warehouse or jump to a specific role to check responsibilities, tools and escalation paths. I would test the design by asking new users to identify the next owner when a package stalls.

[View the project on GitHub](https://github.com/Steve0a/interactive-bpmn-amazon-fc) · [Try the process map](https://fulfillmentcenterjourney.com/)

## CPT Myth-Buster

International students often hear conflicting advice about Curricular Practical Training. I built a search tool that shows the official source behind an answer and directs students to their school adviser for individual decisions.

![Top-ranked answers on 55 test questions](images/cpt-search-test.svg)

### How I approached it

1. Define the questions — I wrote 25 sourced answers and 28 myth cards.

2. Build search — I matched questions by meaning and linked answers to official sources.

3. Check claims — I added quote verification and human review for news.

4. Test accuracy — I compared the search with keyword matching on 55 questions I wrote.

**Test results** · The correct answer ranked first 84% of the time, compared with 40% for keyword matching. It appeared in the top three 96% of the time. The app blocked one unverified quote. Independent user testing would show how well those results hold up.

[View the project on GitHub](https://github.com/Steve0a/cpt-myth-buster) · [Try the app](https://cptmythbuster.steveoamo960.workers.dev/)

## Employee groups

A new employee wants to start an operations roundtable. Is there already a group? Who needs to sponsor it? How will they know whether HR approved it? I adapted the student clubs process I mapped at Park University into a working HR self-service prototype.

![Searchable group directory](https://raw.githubusercontent.com/Steve0a/park-clubs-portal-demo/main/images/directory.png)

### How I approached it

1. Map the choices — I separated joining a group from proposing one.

2. Build the directory — Employees can search by skill or interest before creating a duplicate group.

3. Guide the request — A progress bar tracks five required fields, including the sponsor and charter.

4. Test the handoff — I used the same request ID in the employee and HR views.

![HR reviews a membership and a group proposal](https://raw.githubusercontent.com/Steve0a/park-clubs-portal-demo/main/images/review.png)

**Prototype test** · I approved a membership and left a new proposal under review. Both decisions appeared correctly in the employee view. The demo stores records only until refresh. In a pilot, I would measure time to first decision and follow-up emails per request.

[View the project on GitHub](https://github.com/Steve0a/park-clubs-portal-demo) · [View the five-slide case study](https://github.com/Steve0a/park-clubs-portal-demo/blob/main/Department-Portal.pdf)

## Walmart reviews

A store manager sees a mix of five-star reviews and frustrated comments. Where should the team look first? I analyzed public Google reviews of Walmart Supercenter #4553 in Kansas City to find which parts of the shopping experience drew repeated complaints.

![Sentiment distribution for one Kansas City store](https://raw.githubusercontent.com/Steve0a/Walmart-cx-analysis/main/images/3_Sentiment_Chart.png)

### How I approached it

1. Prepare the data — I cleaned review text in Python and checked common words.

2. Score sentiment — I used VADER to classify comments and compared those scores with star ratings.

3. Locate problems — I grouped feedback by department and customer experience.

4. Check trends — I compared checkout and staff feedback over time.

![Sentiment by store unit](https://raw.githubusercontent.com/Steve0a/Walmart-cx-analysis/main/images/4_Sentiment_Store_Units_Chart.png)

**Recommendation** · 52% of reviews were positive overall, but Checkout and Auto Care drew the most negative feedback. I would start with those two teams and compare recurring complaints with wait times and service records. These findings reflect reviewers at one store.

[View the project on GitHub](https://github.com/Steve0a/Walmart-cx-analysis)

## Bank complaints

A customer spots a new fee on a statement and says it was the first notice they received. In this simulated banking case, I investigated what complaint data could tell a bank about missed or confusing messages.

![Simulated request from the bank](https://raw.githubusercontent.com/Steve0a/SQL-Projects/main/Banking-Customer-Complaint-Analysis-Using-SQL/images/business-problem.png)

### How I approached it

1. Define the comparison — I selected CFPB complaints and FDIC deposit rankings to compare banks.

2. Match institutions — I used BankFind records to reconcile different bank names.

3. Design the database — I linked banks, products, complaints and responses in PostgreSQL.

4. Query the records — I counted issues and compared filing channels with bank responses.

![Initial PostgreSQL entity relationship diagram](https://raw.githubusercontent.com/Steve0a/SQL-Projects/main/Banking-Customer-Complaint-Analysis-Using-SQL/images/banking-erd.webp)

**What the data can tell us** · I found a limit in the data. A complaint filed online does not prove the bank sent its notice online. My next step is to review customer narratives for the timing and wording of notices before drawing conclusions about individual banks.

[View the project on GitHub](https://github.com/Steve0a/SQL-Projects/tree/main/Banking-Customer-Complaint-Analysis-Using-SQL/)
