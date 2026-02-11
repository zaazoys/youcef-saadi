# youcef-saadi
import pandas as pd

df = pd.read_csv("C:/Users/User/Desktop/etape4/AI/AmesHousing.csv")
df.head()
 # Dimensions
df.shape
# Types de colonnes
df.dtypes
# Valeurs manquantes
df.isnull().sum().sort_values(ascending=False)
# Variables numériques
num_cols = df.select_dtypes(include=["int64", "float64"]).columns

# Variables catégorielles
cat_cols = df.select_dtypes(include=["object"]).columns
