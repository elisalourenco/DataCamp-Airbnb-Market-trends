# Import necessary packages
import pandas as pd
import numpy as np

# Begin coding here ...
# Use as many cells as you like

"""Extract data - Create data frames"""
airbnb_price_path = "Airbnb Market trends/data/airbnb_price.csv"
airbnb_room_type_path = "Airbnb Market trends/data/airbnb_room_type.xlsx"
airbnb_last_review_path = "Airbnb Market trends/data/airbnb_last_review.tsv"

airbnb_price = pd.read_csv(airbnb_price_path)
airbnb_room_type = pd.read_excel(airbnb_room_type_path)
airbnb_last_review = pd.read_csv(airbnb_last_review_path, sep="\t")




# What are the dates of the earliest and most recent reviews? Store these values as two separate variables with your preferred names.
airbnb_last_review['last_review'] = pd.to_datetime(airbnb_last_review['last_review'], format="%B %d %Y")
#print(airbnb_last_review.head())
#print(airbnb_last_review.sort_values("last_review", ascending=False).iloc[0]['last_review'])
first_reviewed = airbnb_last_review.sort_values("last_review", ascending=True).iloc[0]['last_review']
last_reviewed = airbnb_last_review.sort_values("last_review", ascending=False).iloc[0]['last_review']


#How many of the listings are private rooms? Save this into any variable.
#print(airbnb_room_type.head())
#print(airbnb_room_type.count())
#print(airbnb_room_type.loc[airbnb_room_type['room_type'] =='private room'].shape[0])
#print(airbnb_room_type["room_type"].unique())
nb_private_rooms = airbnb_room_type[airbnb_room_type["room_type"].str.lower() == "private room"].shape[0]

#What is the average listing price? Round to the nearest two decimal places and save into a variable.

airbnb_price['price'] = airbnb_price['price'].str.extract(r"(\d+)").astype(int)
#print(airbnb_price.head())
#print(round(airbnb_price['price'].mean(),2))
avg_price=round(airbnb_price['price'].mean(),2)

"""Combine the new variables into one DataFrame called review_dates with four columns in the following order: 
first_reviewed, last_reviewed, nb_private_rooms, and avg_price. The DataFrame should only contain one row of values. """

review_dates = pd.DataFrame([
    {
        "first_reviewed": first_reviewed,
        "last_reviewed": last_reviewed,
        "nb_private_rooms": nb_private_rooms,
        "avg_price": avg_price
    }
])

print(review_dates)