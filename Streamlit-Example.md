```python
import streamlit as st

uploaded_filter_file = st.file_uploader("Choose a DTASelect-filter.txt file", type="txt")


header_lines, peptide_df, protein_df, end_lines = from_dta_select_filter(StringIO(uploaded_filter_file.getvalue().decode('utf-8')))
```