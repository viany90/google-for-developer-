# google-for-developer-
it is problem statement 
import pandas as pd

def detect_issues(df):

    issues = {}

    # Missing values
    issues["Missing Values"] = int(df.isnull().sum().sum())

    # Duplicate rows
    issues["Duplicate Rows"] = int(df.duplicated().sum())

    # Inconsistent text formatting
    issues["Text Columns"] = [
        col for col in df.select_dtypes(include="object").columns
    ]

    # Unnecessary columns
    issues["Empty Columns"] = [
        col for col in df.columns if df[col].isnull().all()
    ]

    return issues


def clean_data(df, fill_missing=True,
               remove_duplicates=True,
               standardize_text=True,
               remove_empty_columns=True):

    df = df.copy()

    # Remove duplicate rows
    if remove_duplicates:
        df = df.drop_duplicates()

    # Fill missing values
    if fill_missing:
        for col in df.columns:

            if df[col].isnull().any():

                if pd.api.types.is_numeric_dtype(df[col]):
                    df[col] = df[col].fillna(df[col].median())
                else:
                    df[col] = df[col].fillna("Unknown")

    # Standardize text
    if standardize_text:
        for col in df.select_dtypes(include="object").columns:
            df[col] = df[col].str.strip().str.title()

    # Remove empty columns
    if remove_empty_columns:
        df = df.dropna(axis=1, how="all")

    return df
