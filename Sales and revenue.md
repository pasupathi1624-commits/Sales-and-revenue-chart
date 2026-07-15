import streamlit as st
import pandas as pd
import plotly.express as px

# ---------------- PAGE CONFIG ----------------
st.set_page_config(
    page_title="Sales & Revenue Dashboard",
    page_icon="📊",
    layout="wide"
)

st.title("📊 Sales & Revenue Analysis Dashboard")
st.write("Analyze sales performance, revenue trends, and top-performing products.")

# ---------------- FILE UPLOAD ----------------
uploaded_file = st.file_uploader(
    "Upload Sales Data",
    type=["csv", "xlsx"]
)

if uploaded_file is not None:

    # Read CSV or Excel
    if uploaded_file.name.endswith(".csv"):
        df = pd.read_csv(uploaded_file)
    else:
        df = pd.read_excel(uploaded_file)

    st.success("Data imported successfully!")

    # ---------------- DATA PREVIEW ----------------
    st.subheader("📋 Data Preview")
    st.dataframe(df.head())

    # Expected columns:
    # Date, Product, Category, Quantity, Sales, Revenue

    required_columns = [
        "Date",
        "Product",
        "Category",
        "Quantity",
        "Sales",
        "Revenue"
    ]

    missing_columns = [
        col for col in required_columns
        if col not in df.columns
    ]

    if missing_columns:
        st.error(
            "Missing columns: "
            + ", ".join(missing_columns)
        )
        st.stop()

    # ---------------- DATA CLEANING ----------------
    df["Date"] = pd.to_datetime(
        df["Date"],
        errors="coerce"
    )

    df["Sales"] = pd.to_numeric(
        df["Sales"],
        errors="coerce"
    )

    df["Revenue"] = pd.to_numeric(
        df["Revenue"],
        errors="coerce"
    )

    df["Quantity"] = pd.to_numeric(
        df["Quantity"],
        errors="coerce"
    )

    df = df.dropna(
        subset=["Date", "Revenue", "Sales"]
    )

    # ---------------- SIDEBAR FILTERS ----------------
    st.sidebar.header("🔍 Dashboard Filters")

    categories = st.sidebar.multiselect(
        "Select Category",
        options=df["Category"].unique(),
        default=df["Category"].unique()
    )

    products = st.sidebar.multiselect(
        "Select Product",
        options=df["Product"].unique(),
        default=df["Product"].unique()
    )

    min_date = df["Date"].min().date()
    max_date = df["Date"].max().date()

    date_range = st.sidebar.date_input(
        "Select Date Range",
        value=(min_date, max_date),
        min_value=min_date,
        max_value=max_date
    )

    # ---------------- FILTER DATA ----------------
    filtered_df = df[
        (df["Category"].isin(categories)) &
        (df["Product"].isin(products))
    ]

    if len(date_range) == 2:
