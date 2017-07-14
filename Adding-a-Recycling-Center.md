To add a new Center:
 * Go into the `_centers` directory and Create a new file.
 * Name it in a computer friendly format
   * All lowercase
   * No special characters (anything that is not 0-9 or a-z)
   * Convert all whitespaces to hyphens
   * Add `.md` as the file extension

For example, "Acme's Recycling Inc." would become `acmes-recycling-inc.md`.

The format for file creation is this:
    ```---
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
    Monday to Friday 8:00am - 4:00pm```