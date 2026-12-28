# power-apps-data-request-intake

# Data Request Intake (Power Apps prototype)

A small Power Apps canvas app for logging internal data requests (for example, a dashboard access request) and seeing them in one list.

![App preview](app-preview.png)

## What it does
- Captures a request title, requester name, priority (Low / Medium / High) and due date
- Adds each request to a list with a default status of "New"
- Shows all submitted requests in a table on the same screen
- Clears the form after each submission

## How it works
- Built as a tablet canvas app with these controls: text inputs, a priority dropdown, a date picker, a Submit button and a data table
- The Submit button adds a row to an in-app collection (`colRequests`) and resets the form
- The table reads from that collection

![Submit button formula](onselect-formula.png)

## Limitations
- This is a prototype. Requests are stored in an in-app collection, so they are cleared when the app is closed.
- All data shown is made-up test data.

## Possible next steps (not built)
- Store requests in a persistent data source such as SharePoint or Dataverse
- Add a Power Automate flow to notify the data team of new requests
- Add a status update screen (New, In progress, Done)

## Tools
Microsoft Power Apps (canvas app, Power Fx)
