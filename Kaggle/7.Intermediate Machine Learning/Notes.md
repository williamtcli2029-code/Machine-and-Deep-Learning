3approaches:  
1.Drop columns with missing values  
2.fill the value with some number: ex: mean of the column  
3.Create variable that indicates something’s missing and filling the value

Simple Imputer  
from sklearn.impute import SimpleImputer  
*\# Imputation*  
my\_imputer \= SimpleImputer()  
imputed\_X\_train \= pd.DataFrame(my\_imputer.fit\_transform(X\_train))  
Fit\_tranform calculates statistical parameters on the df  
imputed\_X\_valid \= pd.DataFrame(my\_imputer.transform(X\_valid))  
Transform just plug in values.  
*\# Imputation removed column names; put them back*  
imputed\_X\_train.columns \= X\_train.columns  
imputed\_X\_valid.columns \= X\_valid.columns  
print("MAE from Approach 2 (Imputation):")  
print(score\_dataset(imputed\_X\_train, imputed\_X\_valid, y\_train, y\_valid))

*\# Make copy to avoid changing original data (when imputing)*  
X\_train\_plus \= X\_train.copy()  
X\_valid\_plus \= X\_valid.copy()

*\# Make new columns indicating what will be imputed*  
for col **in** cols\_with\_missing:  
    X\_train\_plus\[col \+ '\_was\_missing'\] \= X\_train\_plus\[col\].isnull()  
    X\_valid\_plus\[col \+ '\_was\_missing'\] \= X\_valid\_plus\[col\].isnull()  
\#defining 2 new columns containing  
*\# Imputation*  
my\_imputer \= SimpleImputer()  
imputed\_X\_train\_plus \= pd.DataFrame(my\_imputer.fit\_transform(X\_train\_plus))  
imputed\_X\_valid\_plus \= pd.DataFrame(my\_imputer.transform(X\_valid\_plus))  
*\# Imputation removed column names; put them back*  
imputed\_X\_train\_plus.columns \= X\_train\_plus.columns  
imputed\_X\_valid\_plus.columns \= X\_valid\_plus.columns  
print("MAE from Approach 3 (An Extension to Imputation):")  
print(score\_dataset(imputed\_X\_train\_plus, imputed\_X\_valid\_plus, y\_train, y\_valid))

.isnull() apply and return true/false on same dtype  
.where(rule,val1,val2)return a column with either original value/val1  
column.where(rule,other=val1) return a column with either original value/val1

X \= X\_full.select\_dtypes(exclude=\['object'\])  
\#excludes the datatypes of “object”

X,y–splitted to train\&validation Xtest,ytest

1\. X\_train\[col\]: Selects a single column (a pandas Series) from the X\_train DataFrame using the column name stored in col.  
2\. .isnull(): Checks every cell in that column and replaces its value with True if it is missing (NaN or None) or False if a value is present. This produces a temporary list of True/False values.  
3\. .any(): Looks through that temporary list of True/False values and collapses it into a single answer:	  
• Returns True if at least one item is True (meaning there is at least one missing value in that column).  
• Returns False if every item is False (meaning the column has zero missing values).

X\_full.dropna(axis=0, subset=\['SalePrice'\], inplace=True)  
Dropping all rows with null values in column \[SalePrice\]  
For categorical variables  
1.Drop Categorical Variables  
2.Ordinal Encoding  
Ordinal encoding assigns each unique value to a different integer.  
Assumes ordering of categorical variables. Ordinal variables  
3.One-hot Encoding  
Creating a bunch of columns with booleans that indicate the presence or absence of the particular thing. Nominal variables with no specific ordering. Ex. colors

*\# Get list of categorical variables*  
s \= (X\_train.dtypes \== 'object')  
\#filtering using itself..  
object\_cols \= list(s\[s\].index)  
print("Categorical variables:")  
print(object\_cols)

X\_valid.select\_dtypes(exclude\=\['object'\])  
Excluding all columns with types of object

from sklearn.preprocessing import OrdinalEncoder  
*\# Make copy to avoid changing original data*   
label\_X\_train \= X\_train.copy()  
label\_X\_valid \= X\_valid.copy()  
*\# Apply ordinal encoder to each column with categorical data*  
ordinal\_encoder \= OrdinalEncoder()  
label\_X\_train\[object\_cols\] \= ordinal\_encoder.fit\_transform(X\_train\[object\_cols\])  
label\_X\_valid\[object\_cols\] \= ordinal\_encoder.transform(X\_valid\[object\_cols\])  
print("MAE from Approach 2 (Ordinal Encoding):")   
print(score\_dataset(label\_X\_train, label\_X\_valid, y\_train, y\_valid))  
One-Hot-Coder  
from sklearn.preprocessing import OneHotEncoder  
*\# Apply one-hot encoder to each column with categorical data*  
OH\_encoder \= OneHotEncoder(handle\_unknown\='ignore', sparse\=False)  
\#ignores new categorical types in valid  
\#sparse returns me a numpy array  
OH\_cols\_train \= pd.DataFrame(OH\_encoder.fit\_transform(X\_train\[object\_cols\]))  
OH\_cols\_valid \= pd.DataFrame(OH\_encoder.transform(X\_valid\[object\_cols\]))  
*\# One-hot encoding removed index; put it back*  
OH\_cols\_train.index \= X\_train.index  
OH\_cols\_valid.index \= X\_valid.index  
*\# Remove categorical columns (will replace with one-hot encoding)*  
num\_X\_train \= X\_train.drop(object\_cols, axis\=1)  
num\_X\_valid \= X\_valid.drop(object\_cols, axis\=1)  
*\# Add one-hot encoded columns to numerical features*  
OH\_X\_train \= pd.concat(\[num\_X\_train, OH\_cols\_train\], axis\=1)  
OH\_X\_valid \= pd.concat(\[num\_X\_valid, OH\_cols\_valid\], axis\=1)  
*\# Ensure all columns have string type*  
OH\_X\_train.columns \= OH\_X\_train.columns.astype(str)  
OH\_X\_valid.columns \= OH\_X\_valid.columns.astype(str)  
print("MAE from Approach 3 (One-Hot Encoding):")   
print(score\_dataset(OH\_X\_train, OH\_X\_valid, y\_train, y\_valid))

Doing processing.transform(df) removes the column names/index names  
Restored index to concat them.  
Important\*\* astype method to make all column names a string

\# Categorical columns in the training data  
object\_cols \= \[col for col in X\_train.columns if X\_train\[col\].dtype \== "object"\]

\# Columns that can be safely ordinal encoded  
good\_label\_cols \= \[col for col in object\_cols if   
                   set(X\_valid\[col\]).issubset(set(X\_train\[col\]))\]       
\# Problematic columns that will be dropped from the dataset  
bad\_label\_cols \= list(set(object\_cols)-set(good\_label\_cols))  
print('Categorical columns that will be ordinal encoded:',good\_label\_cols)  
print('\\nCategorical columns that will be dropped from the dataset:', bad\_label\_cols)

To prevent this type of data leakage, any variable updated (or created) after the target value is realized should be excluded.

If your validation is based on a simple train-test split, exclude the validation data from any type of fitting, including the fitting of preprocessing steps. This is easier if you use scikit-learn pipelines. When using cross-validation, it's even more critical that you do your preprocessing inside the pipeline\!
