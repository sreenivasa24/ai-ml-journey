# Week 2 notes
# day 1
When i did the environment check after deactivating conda and running source .venv/bin/activate, it changed from conda to venv.

no git command surprised me

one change from tomorrow onwards is that i'll run which python everytime before setting up the environment

Ran through the git status, git add, git commit and git push cycle for creating this file under the week-02 folder.
git add, adds the files selected or mentioned to staging
git commit, takes everything in staging to a permanent timestamped snapshot in our local repo
git push, pushes the commits from the local device to the github repo

# day 2
did the matrix multiplication (transformation)
A = [[1, 2], [0, 1]]
v = [1, 1]
my guess/calculations,
A @ v = [3 1], correct
v @ A = [3 1], wrong -> [1 3] (numpy output)
A.T @ v = [1 3], correct

i got the second one wrong because i didnt know the numpy promoting behaviour in this
A dimensions is 2x2
v's 1x2

so the dimensions of v changes based on which side v is in @ with A
if left = v @ A then v's dimensions are 1x2 so answer is [1 3]
if right = A @ v then v's dimensions are 2x1 so answer is [3 1]

the graph for the transformation is in matrix-vector-sketch.png
i made a mistake in the graph also (which is not there in the picture), that i plotted everything correctly including the transformed bases but plotted the v as it is that is [1, 1] in the transformed bases itself. actually i have to plot the transferred v that is [3, 1] in the new bases.

#day 3
matrix multiplication
A = [[1, 2], [0, 1]]
B = [[0, -1], [1, 0]] (90 degree rotation)
A @ B = [[1, -2], [0, -1]], wrong -> [[2, -1], [1, 0]] (numpy output)
B @ A = [[0, -3], [1, 0]], wrong -> [[0, -1], [1, 2]] (numpy output)

i got the formula part wrong,
formula => [[a, b], [c, d]] @ [[e, f], [g, h]]
        => [[ae + bg, fa + hb], [ce + dg, fc + hd]]

graphically plotted both shear ([[1, 1], [0, 1]])
and rotation ([[0, -1], [1, 0]]), separately

then plotted composition of rotation then shear, that is, s @ r
and shear then rotation, that is, r @ s. both depicted in the png file named "composition-sketch"

**day 4**
completed kaggle lists and loops section alongwith the exercises. all the predicted and actual outputs were correct for those exercises. the code cells of the exercises are in "python-lists.ipynb" file.
tripped on none of them, all correct

my prediction for the following [2, 4, 6]
[x * 2 for x in [1, 2, 3]]

actual output : [2, 4, 6]

**day 5**
DataFrame
A DataFrame is a labelled table; each column is a typed Series. A list of lists has positions only, while a DataFrame has names, types and built-in operations

**day 6**
downloaded titanic.csv from kaggle
ran eda commands on the csv to get general info of the data we are going to play with
so got to know that there were 891 rows as the number of passengers were the same
it has 12 columns
some this data i got to know from the data dictionary in the kaggle titanic site
then ran some more commands to know that cabin is the column which has the most amount of missing non-null values
then got to know that pclass 3 has the least survived than pclass 2 then pclass 1
then age is null to get to know the amount of null values in the column
i got surprised by the commands for eda, the chain commands like df.groupby('Pclass')['Survived'].mean() and the df['Age'].isna().sum()
read pandas lesson 2, performed exercises of lesson 2 as well.
some commands with iloc and loc where getting confused for the syntax but now i got it after the practice

**day 7**
read a batch article
it has many insightful news
1 PNAS paper tested a GPT-4 tutor for high school maths. Students who had unrestricted access scored about 17% lower on exams taken without the tutor, while a version with guardrails largely avoided that drop
source: https://pnas.org/doi/10.1073/pnas.2422633122

went to through kaggle pandas lesson 4 grouping and sorting, but the examples given in the kaggle website were difficult to understand so planning to understand the concepts from youtube. which will be pushed to week 3 as time ran out.