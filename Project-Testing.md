For User-user relations see (4) to create an offer and then accept another user's offer

For searching domain objects see (3) to search for an item in the Runescape API

For viewing details of a domain object see (3) to search for an item (then click it to view details)

For viewing all domain objects related to a user see (5) the profile page

For a user viewing all other users see (7) to manage users.

For a user related to a domain object see (4D) to create an offer

For a domain object related to a domain object see (4D) to create an offer (which has an item)

For administrative user management (list all users, update/delete other users) see (7) to manage users.


TESTING INSTRUCTIONS

1. LOGIN

  There are several accounts already on the system. Their usernames/passwords/roles are listed below. Due to the nature of the site I had to change some of the requested usernames/passwords since the username is used to determine if you are a member.

  USERNAME     PASSWORD     ROLES

  admin        admin        USER, ADMIN

  alice        alice        USER, MEMBER

  bob          bob          USER


2. REGISTER

  You should be able to register any username/password as a user. However you cannot create admin accounts and you can only create member accounts with the username of a real runescape member. For example I happen to know that b0aty and abc are the usernames of members so you can try registering that to make sure it shows up as a member. Anyone who registers is awarded 1000 gold to start.


3. SEARCH FOR ITEMS

  You should be able to search for items as any user (anonymous, user, member, admin). From the home page (https://mackenzie-rebecca-webdev.herokuapp.com/project/#!/) click Items. This will bring you to the item search page. You will need to select a category and enter a name to search for. For example try searching "ch" in the "Cooking ingredients" category. Some combinations won't bring up anything so keep that in mind. However if there are no results it should display an error message that says so. When you click on an item it will bring you to the item detail page (and it will put that item in the database for the site as opposed to continuing to pull it from the Runescape API).

3A. SEARCH FOR ITEMS AS A MEMBER

  As a member you can see items that other non-member users can't see. Log in as alice/alice. Go to the home page. Click Items. Try searching "can" in the "Ammo" category. You should see a cannonball which is not an item that non-members can see. To verify this you can log out and repeat the search process and the site will tell you there are no results.


4. SEARCH FOR OFFERS

  You should be able to search for offers as any user (anonymous, user, member, admin). From the home page click Offers. This will bring you to the offer search page. You will need to select whether you want to search for buy or sell offers and you will need to choose an item that you want the offer to feature. You may also select whether or not to show completed offers.

  4A. SELECTING AN ITEM DURING OFFER SEARCH

      While on the offer search page click the "Search for an item" button to search for an item for the offer. Remember that members can see more items than regular users. Proceed with item search as in (3). When you click on an item it will bring you to the item detail page which should now have a "Select item and return to offer search" button. Click this button and you should return to the offer search page. Any information you entered before searching for an item should persist.

  4B. EXAMPLE OFFERS

      There are a couple of offers already on the site. One is a members only offer for a Cannonball (in the Ammo category). It is not complete. And one is an offer for a Baked Potato (in the Food and drink category) and is already complete.

  4C. OFFER DETAIL PAGE AND RESPONDING TO AN OFFER

      Clicking on an offer in the offer search brings you to the offer detail page. If you are logged in you may be able to respond to the offer. If it is a BUY offer you should see an option to sell and if it is a SELL offer you should see an option to buy.

      To respond to a buy offer you must: be logged in, be able to view the item (if you are a non-member you cannot buy a members only item), and have the item in the requested quantity in your inventory. An admin can respond to any open buy offer even it is for a members item or they don't have the item.

      To respond to a sell offer you must: be logged in, be able to view the item, and have enough money to purchase the items in the offer. An admin can respond to any open sell offer even if it is for a members item or they don't have the money.

      After you respond to a buy offer: the items requested will be removed from your inventory, you will gain the amount of gold the buyer offered, and you should see this offer in your profile under the "Sells" section since you were the seller. In addition whoever created the offer will have the items added to their inventory and they will see the offer in the "Buys" section of their profile. If you are an admin user you will see the offer on your profile but no other updates will occur.

      After you respond to a sell offer: the gold requested will be removed from your account, your inventory will be updated to include the items in the offer, and you should see this offer in your profile under the "Buys" section since you were the buyer. In addition whoever created the offer will have the gold added to their account and the items removed and they will see the offer in the "Sells" section of their profile. If you are an admin user you will see the offer on your profile but no other updates will occur.

  4D. CREATING AN OFFER

     If you are logged in you can create an offer whether you are a member, admin, or just a regular user. However, as an admin you can create an offer without having the means to do so (e.g. sell items you don't actually own) and as a member you can create offers with member objects that non-members can't see. As a reminder a "Cannonball" (from the Ammo category) is a members only object.

     To create an offer first log in as the user you want to create the offer. Then go to the home page and click "Offers". This takes you to the offer search page. When you are logged in you will see a "Create Offer" button at the top of this page. Click this to go to the offer creation page. Provide the type of offer (buy or sell), the item to buy/sell, how many to buy/sell, and the price per item. Click "Create" and if it is a valid offer it will be created.

    To create a buy offer you must have enough gold to buy what you are requesting and you must be able to view the item (no buying members items as a non-member). After you create the offer this gold will be removed from your account and the offer will show up in the "In Progress" section of your profile. If you are an admin user you will see the offer on your profile but no other updates will occur.

    To create a sell offer you must have the items you are trying to sell in the quantity specified (at least). These items will not be removed from your inventory until the offer is accepted by another user. After you create the offer it will show up in the "In Progress" section of your profile. If you are an admin user you will see the offer on your profile but no other updates will occur.

   See (4A) for more information about selecting an item during offer creation (it is the same process as offer search except the button will say "return to offer creation").

   You can also create an offer from the item detail page by clicking the "Create an offer with this item" button


5. PROFILE PAGE

  To navigate to the profile page, log in as any user and go to the home page then click the "Profile" button. Or you can click the little person icon at the top right on any page. On the profile you should see:
  - Information you provided at registration: username
  - Information you provided on the user information page (see 6): first name, last name, email address
  - Any offers you are involved in: buys, sells, and in progress offers


5A. PROFILE PAGE AS A MEMBER

  As a member you will see additional information on the profile page. You will see a list of your skills and your levels in those skills. You should also see your total level, XP, and combat level. This information is pulled from the Runescape API.


6. EDIT USER INFORMATION

  To edit the information for your account go to the profile page (see 5) and click the "Edit my information" button at the bottom of the page. You can then change your email address, first name, and last name. You cannot change your username or password. You can also delete your account using the big red button at the bottom of the page. A user cannot edit the information for another user or delete their account unless they are an admin.


7. MANAGE USERS

  As an administrator you can manage the users by going to the home page and clicking the "Manage Users" button. This will take you to a list of all the currently registered users. Click a user to edit their information. This will take you to the user information page (6) and as an administrator you can edit their information even though it is not your account.





