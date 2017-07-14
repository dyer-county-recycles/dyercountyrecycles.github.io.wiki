To add a new Center:
 * Go into the `_centers` directory and Create a new file.
 * Name it in a computer friendly format
   * All lowercase
   * No special characters (anything that is not 0-9 or a-z)
   * Convert all whitespaces to hyphens
   * Add `.md` as the file extension

For example, "Acme's Recycling Inc." would become `acmes-recycling-inc.md`.

*****

The format for file creation is this: [Example](https://raw.githubusercontent.com/dyer-county-recycles/dyercountyrecycles.github.io/master/_centers/jet-core-metal.md)
    
```
---  
layout: center  
title: Jet Core Metal  
phone: 731-288-0882  
address: 840 Samaria Bend Road  
city: Dyersburg  
state: TN  
zip: 38024  
primary: metal  
categories:  
  metal  
---  
Monday to Friday 8:00am - 4:00pm
```

It is very important that the `---` dashes stay where they are.  They tell the system where data ends and where the content body begins. Data can only exist between the two rows of dashes. Below is a description of what each datum is for:
 * layout - Should always be `center`, don't change this or things will break.
 * title - The human readable title to be output on the page.
 * phone - The phone number for the center. Use xxx-xxx-xxxx format to ensure mobile devices translate the links into usable numbers.
 * address - The address for the center. Please be as accurate as possible so that Google can geolocate the place correctly.
 * city - The city the center resides in.
 * state - Will most likely be TN, but can be any valid state abbreviation.
 * zip - For completeness, we include the zip.
 * primary - Very important! This tells the system which page to categorize the center under. `metal` will add a center under the [Metal](https://dyercountyrecycles.org/metal/) page.
 * categories - List all of the categories of recycleables that a center will accept, and they will be rendered onto the page.

Any text entered below the bottom `---` line will be inserted as extra content. Add whatever may be relevant here, including operating hours, special instructions, or requirements to accept items.