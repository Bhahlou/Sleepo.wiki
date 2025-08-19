# Raid Setup Importer

Raid Setup Importer is a feature to mass import the configuration of your raid from a JSON object (that you can set-up upfront in a Google Sheet for instance), with the objective of importing everything in one shot, without having to configure several addons/auras every time a new raid begins.
Method Raid Tools addon must indeed be loaded for this features to work.

## Prepare your input
Your input must be a JSON object in the following format:
`{
  "MRTNotes": {
    "NoteName1": "Note",
    "NoteName2": "Note",
  },
  "RaidGroups": [
    "Player1",
    "Player2",
    "etc",
  ],
  "StormlashRotation": [
    "Shaman1",
    "Shaman2",
    "etc",
  ],
  "BannerRotation": [
    "Warrior1",
    "Warrior2",
    "etc"
  ]
}`

## How to use

First, type _`/sp import`_ or _`/sleepo import`_ in chat, to display the importer:

<img width="371" height="412" alt="image" src="https://github.com/user-attachments/assets/85d35eb6-e462-4f73-8f22-940163112bec" />

Then paste your previously built input, and click button **Import raid setup**

<img width="368" height="408" alt="image" src="https://github.com/user-attachments/assets/06e87a8c-2d36-40cc-bdea-2bba42a7debc" />

If everything goes right, the following messages appear in your chat

<img width="349" height="57" alt="image" src="https://github.com/user-attachments/assets/0c8a8944-d3c9-47b2-a22e-0470ecca156b" />

## What does it do?

- It creates/overwrites in MRT Notes the corresponding notes from the MRTNotes section:
<img width="637" height="283" alt="image" src="https://github.com/user-attachments/assets/371f1fe7-56f4-4506-82e0-4120e7cfead0" />

- It creates/overwrites a raidgroup sleepo with your raid composition:
<img width="635" height="346" alt="image" src="https://github.com/user-attachments/assets/d29f28a2-d01a-4f6e-bf61-9252496cd594" />

You can automatically rearrange your raid group based on this by typing _`/mrt raidgroup sleepo`_ in your chat

- It saves the rotation in addon database, and pushes an event `WA_SLEEPO_NEW_SB_ROTATION`, allowing you trigger WeakAuras to get and handle those rotations during the raid. You can get the rotation using custom lua code `Sleepo.DB:get("StormlashBannerRotation")`. Here is how looks the rotation object:

`[1]={ 
  class="SHAMAN", 
  player={ 
    [1]="Bhahløu", 
    [2]="Epî", 
    [3]="Mouyouyou", 
    [4]="Arthurpanda" 
  }, 
  spell=120668 
}, 
[2]={ 
  class="WARRIOR", 
  player={ 
    [1]="Fearwar", 
    [2]="Nebbww", 
    [3]="Frigôcamelo" 
  }, 
  spell=114207 
}`