# MRT Note Importer

MRT Note Importer is a feature to mass import your MRT notes from a JSON object or a base64 string.
Method Raid Tools addon must indeed be loaded for this features to work.

## Prepare your input
Your input must be a JSON object in the following format:
`{
  "NoteTitle1": "NoteContent",
  "NoteTitle2": "NoteContent",
  ...
}`

This JSON can be base64 encoded using tools such as [Base64 Encode](https://www.base64encode.org/)
## How to use

First, type _`/sp mrt`_ in chat, to display the importer:

<img width="359" alt="image" src="https://github.com/user-attachments/assets/42c89886-4beb-48d0-8e18-196b13dc326d" />

Then paste your previously built input, and click button **Import Notes**

<img width="368" alt="image" src="https://github.com/user-attachments/assets/e4572e95-a51c-4384-89d0-2e9f4456bd02" />

If everything goes right, a message appears at bottom of the popup with the number of overwritten/added notes

<img width="359" alt="image" src="https://github.com/user-attachments/assets/3113552f-8c1c-4441-b59e-4e1ce861175b" />

You can then check in MRT the correct import of notes

<img width="582" alt="image" src="https://github.com/user-attachments/assets/66e08297-3410-47e9-a3df-0f2d3b6c7328" />
