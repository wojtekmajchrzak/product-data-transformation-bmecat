%md
# ETIM BMEcat Generation

This notebook generates a **BMEcat XML file** containing normalized ETIM product attributes.

### Source Table Requirements
The source table must contain the following columns:
- `ean`
- `etim_class`
- `feature_code`
- `feature_value`
- `feature_value_to`

All required columns must be of **STRING** data type.

The source data must be **already normalized and ready for BMEcat generation**. The notebook does not perform additional normalization or transformation of ETIM feature values.

### Process
1. Read normalized ETIM attributes from `gold.etim_data_ready`.
2. Group product data by EAN.
3. Build the BMEcat `PRODUCT` structure.
4. Map ETIM classes and features to `PRODUCT_FEATURES`, `FNAME`, and `FVALUE`.
5. Generate and save the final BMEcat XML file.

**Feature system:** ETIM 11.0  
**Output:** BMEcat XML
