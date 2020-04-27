# User Guide

## Creating an account
While on the homepage, navigate to the Sign Up page at the top left.
A page with forms to fill out should appear. Fill the forms out with your information
and click submit. 
Currently, there is no redirect after signing in. You will have to login with the information you have submitted

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/Signup.png" height="350" style="float:left"/>

## Signing In
While on the homepage, there should be a login option at the upper left of the page.
Sign in with your user credentials and you should be brought to the Calculator page.
<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/SignIn.png" height="350" style="float:left"/>

## Weight Inventory Page
Add or remove weights from your inventory on this page by clicking the - or + below each weight
You have an inventory for both kilogram and pound plates.

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/WeightInventory.jpg" height="350" style="float:left"/>

The bar-type can also be changed from either a Men or Women bar-type by clicking at the Bar Type dropdown

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/BarTypeChange.png" height="350" style="float:left"/>

After you have configured your inventory set, save the inventory by pressing the blue save button at the bottom of the inventory page.

## Barbell Calculator
Calculate and visually show how many plates of each type to put on each side of the bar with this page.
Enter a weight, within your inventory capabilities and click calculate to display the weights you need.

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/AddedWeight.png" height="350" style="float:left"/>

You can also change the mode of measurement by using the Unit dropdown menu. The mode of measurement can be switched between kilograms and pounds.

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/CalculatorMetricChange.png" height="350" style="float:left"/>

## Unit Conversion
To convert units, enter a number on either side. The units should automatically convert as you type.

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/ConvertedWeight.png" height="350" style="float:left"/>

# Security Caveats
* The main page ('/') is unprotected (aka you don't need to login to get to it)
* The other pages (/calculator, /inventory, /converter) are protected. Aka you need to login first to get to them. 
* Accessing the protected routes while not being authenticated, you get sent to the "Unauthorized page"

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/Unauthorized.png" height="350" style="float:left"/>


* Accessing a non-existing route, you get sent to the "Not Found page"

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/Error404.png" height="350" style="float:left"/>


* In the Calculator page, if you try to calculate weight that exceeds the weight you have in your inventory you get a warning to re-enter a new input

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/CalcError.png" height="350" style="float:left"/>

* In the Calculator page, if you try to calculate weight that is equal to or less than the bar type you have in your inventory (15kg/35lbs for women, 20kg/45 lbs for men), it gives you a warning to re-enter a new input

<img src="https://github.com/ICS427JFam/BarbellBuddy/blob/master/BarbellBuddyWikiImages/LessBar.png" height="350" style="float:left"/>