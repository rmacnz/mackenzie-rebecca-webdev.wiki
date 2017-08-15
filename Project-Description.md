# Project Description:
I will be creating a web page where Runescape users can buy and sell items from the game. Runescape is an online MMORPG that I like to play where you can make a character and level up skills such as woodcutting and farming. There are two kinds of accounts: a regular user, and a member. Members have access to skills and items that non-members do not. As an anonymous user you can search through the current offers on the site as well as searching for items using the Runescape API. As a user you can additionally make your own offers and buy or sell from other people's offers. As a member you can also buy and sell member items and these items will show up for you when you search for items. You can also see your Runescape skill levels on the profile page. To determine who is a member we check the username when you register against the Runescape API. Runescape will return skill information only for members. One final role is an administrator who can manage information for any of the users on the website.

## Describe 3 potential domain objects:
a user, an offer, an item


## Describe 3 potential human users:
me, a Runescape user, a Runescape member


## Describe at least 3 goals each type of user could accomplish:
- Me: search for items, search for offers, manage users on the site

- A Runescape user: search for items, buy items, sell items

- A Runescape member: search for items, buy items, sell items, view skill statistics

## Describe at least 2 relations with other users for each type of user:
Users can buy/sell items from other users and an admin user can manage the users.

## Describe at least 2 relations with domain objects for each type of user:
Users can make an offer (either offer to buy or sell some item)
Users can take an offer (accept a buy/sell request from another user)

## Describe at least 2 relations with domain objects for each type of domain object:
An offer has to have an item attached to it. A user can buy/sell using an offer. An offer has 2 users (the one who initiated the offer and the one who accepted it).