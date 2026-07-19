1.
Create a Python dictionary called playlist_prices with at least 5 key-value pairs where the key is a Spotify playlist name (as a string) and the value is the playlist's price (as an integer). Print the dictionary.

***answer***
# Dictionary of Spotify playlist prices
playlist_prices = {
    "Chill Vibes": 199,
    "Workout Hits": 299,
    "Party Mix": 249,
    "Morning Motivation": 179,
    "Relaxing Tunes": 159
}

# Print the dictionary
print("Playlist Prices:")
print(playlist_prices)

2.
Write a function update_playlist_price(playlist, new_price) that updates the price of a given playlist in the playlist_prices dictionary. Test it by updating the price of any one playlist and printing the updated dictionary.

***answer***
# Dictionary of Spotify playlist prices
playlist_prices = {
    "Chill Vibes": 199,
    "Workout Hits": 299,
    "Party Mix": 249,
    "Morning Motivation": 179,
    "Relaxing Tunes": 159
}

# Function to update playlist price
def update_playlist_price(playlist, new_price):
    if playlist in playlist_prices:
        playlist_prices[playlist] = new_price
    else:
        print("Playlist not found.")

# Test the function
update_playlist_price("Workout Hits", 349)

# Print updated dictionary
print("Updated Playlist Prices:")
print(playlist_prices)

3.
Remove a playlist from the playlist_prices dictionary using the del statement. Print the dictionary after deletion to confirm the change.

***answer***
# Remove a playlist
del playlist_prices["Party Mix"]

# Print dictionary after deletion
print("After Deletion:")
print(playlist_prices)


4.
Given two sets: set1 contains the names of restaurants you have ordered from on Zomato, and set2 contains the names of restaurants you have ordered from on Swiggy, find and print the union and intersection of these sets.<br><br><em><strong>Hint:</strong> Use the union() and intersection() methods of Python sets.</em>


***answer***
# Restaurants ordered from on Zomato
set1 = {"Domino's", "KFC", "Subway", "McDonald's"}

# Restaurants ordered from on Swiggy
set2 = {"KFC", "Burger King", "Subway", "Pizza Hut"}

# Union of the sets
print("Union:", set1.union(set2))

# Intersection of the sets
print("Intersection:", set1.intersection(set2))

