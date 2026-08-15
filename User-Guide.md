# Introduction

Life Admin Dashboard is a PWA designed to help users organise everyday tasks in one place.

The application allows users to manage:

* Bills
* Subscriptions
* Appointments
* Meetings
* Renewals
* Important documents
* Recurring payments
* Due dates
* Payment amounts
* Completion status

To run the app locally the following should be installed:

* Node.js
* npm
* Ionic CLI
* Git

The project uses Angular standalone components and Ionic.

The project must be run using --> ionic serve .

# FEATURES

Life Admin Dashboard provides the following features:

* **Dashboard** | _Shows an overview of upcoming life-admin items_
* **Admin Items** | _Stores bills, subscriptions, appointments, meetings, renewals and documents_
* **Amount Tracking** | _Records the cost of bills, subscriptions and relevant renewals_
* **Recurring Items** | _Supports weekly, monthly and yearly recurrence_
* **Completion** | _Allows items to be marked as complete_
* **Automatic Recurrence** | _Moves recurring items to their next due date_
* **Delete** | _Removes unwanted items_
* **Local Storage** | _Saves admin items using Ionic Storage_
* **Offline Support** | _Locally stored information remains available without relying entirely on an internet connection_
* **External Data** | _Retrieves Admin Item JSON data from an external GitHub repository_
* **Notifications** | _Uses Capacitor Local Notifications_
* **Navigation**| _Uses separate Dashboard, My Admin and Settings views_

# DASHBOARD
The Dashboard is the main screen of the application. It provides an overview of the user's upcoming life-admin tasks.

It contains:

* The number of outstanding items
* Upcoming items
* Item categories
* Due dates
* Amounts where applicable
* Recurring information where applicable

# MY ADMIN
My Admin page contains the user's complete list of tasks.

In here users can:

* Add new items
* Select an item type
* Enter a due date
* Add an amount
* Set an item as recurring
* Select a recurrence frequency
* Add notes
* Complete an item
* Delete an item

# Adding ne item
To add a new item:

* Open My Admin.
* Select Add Item.
* Enter the item title.
* Select the item type.
* Enter the due date.
* Enter an amount if applicable.
* Choose whether the item is recurring.
* Select the recurrence frequency if required.
* Add any relevant notes.
* Save the item.

# Deleting itemss
Items can be removed from the application using the **DELETE ** button. Deletion removes the item from the list and from persistent application storage. Users should only delete items that are no longer required.

# Item Categories
The PWA supports several categories so different types of administrative tasks can be organised accordingly.

## Bill

The Bill category is intended for payments such as:

* Electricity
* Gas
* Internet
* Phone
* Household bills

Bills can include a monetary amount.

## Subscription

The Subscription category is intended for regularly paid services such as:

* Streaming services
* Software
* Gym memberships
* Online services

Subscriptions can include both an amount and recurrence.

## Appointment

The Appointment category can be used for events such as:

* Dentist appointments
* Doctor appointments
* Car servicing
* Personal appointments

**An amount is not required for appointments.**

## Meeting

The Meeting category can be used to keep track of scheduled meetings and other important events.

## Renewal

The Renewal category is intended for items that must be renewed periodically.

* Car insurance
* Home insurance
* Passport
* Membership
* Licence

**Renewals can include an amount where appropriate.**

## Document

The Document category can be used to keep track of important documentation and associated dates.

* Passport
* Driving licence
* Insurance documentation
* Certificates

# Completing Items

Each admin item can be marked as complete.

For a one-off item, completing it changes its completion status so that it no longer appears as an outstanding upcoming item.

For a recurring item, completing the current occurrence causes the application to calculate the next due date instead.

This allows the same item to continue being tracked.

# Settings

The Settings page provides access to additional application functionality.

The page includes features such as notification controls and externally loaded Admin Item information.

