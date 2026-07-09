# EECE 5644 Assignment 3

## What this project does
This repository is about the WheelsBazaar dataset, which is an online used-car marketplace operating across India. Sellers list their vehicles on the platform and buyers browse, compare and purchase. There are roughly 5,000 listings per month across metros and tier-2 cities. The buisness problem is that:
1. Overpriced listings sit unsold. So cars priced more than ~15% above market value take 3x longer to sell, clogging inventory and hurting buyer trust in the platform. 
2. Underpriced listings cost sellers money and generate complaints when sellers later discover they sold below market, which damages retention. 
3. Manual review doesn't scale and the pricing analysts can only review ~40 listings a day. So at 5,000 listings/month they review less than 25% of inventory

## Repository contents
| File | Description |
|---|---|
| `wheels_bazaar.ipynb` | Analysis notebook, organized by buisness problem |
| `car_details_v4.csv` | Raw Car Details dataset |
| `data_dictionary.md` | Column-by-column description of the dataset |
| `findings_summary.md` | Description of machine learning model that predicts fair market price of used cars |
| `requirements.txt` | Python library versions needed to reproduce this work |

## Dataset
**Wheels Bazaar**: a dataset of used cars, with their attributes (make, model, year, kilometers driven, fuel type, ownership history, engine specs, location, etc.). The goal is to determine, given a used-car with its attributes, what is the fair market price value?


## How to run
1. Clone this repository (has `car_details_v4.csv` in it).
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate    # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open `wheels_bazaar.ipynb` in Jupyter or VS Code.
4. Input the specific attributes for the used car
5. Run all cells from top to bottom (**Restart Kernel + Run All**) and the output will be the fair market price for that used car with its specific attributes 

## Summary of findings
*(See `findings_summary.md` for the full write-up.)*