**In this section I will describe the code layout and thought process when developing this project**

# User Interface
The user interface for this application is developed using SwiftUI. So most of the Views in the project are written declaratively. 

# SwiftUI Views that Contain UIKit Views
One issue we ran into in this project was that the RTCVideoRenderer (The render that actually renders the video chat) is only in UIKit views. Our project uses SwftUI. In order to maintain consistency in the project, we wrapped this View in a SwiftUI View.

One view however is a SwiftUI view containing a wrapper of a UIKit view. This is our RTCVideoView (the view that we use to display the video chat). You can see in the image of the RTCVideoView class that the videoView is using UIViewRepresentable. UIViewRepresentable allows us to wrap UIKits and display them in a SwiftUI view. We will use this RTCVideoView to make our SwiftUI view for RTCVideoWrapper. 

<img width="556" alt="image" src="https://github.com/user-attachments/assets/0f46214f-3217-400e-869d-5693c46fbcd4">

And you can see the RTCVideoWrapper class we created to hold our RTCVideoRenderer. This is what really uses our Renderer that was only available in SwiftUI. 

<img width="558" alt="image" src="https://github.com/user-attachments/assets/c9af103c-738c-4e4c-b46d-8279048278a0">

# How does Calling Work?

In order to explain how calling works, we have to explain a little bit about how calling in WebRTC in general works. Suppose Client A and Client B are connected to a server, we want Client A to call Client B (us). How does this happen? 

From Client A's perspective, they will have to get the UUID of Client B from the server. Then Client A will send an OFFER message to the server, with the destination being the UUID of Client B. The structure of the message is as follows: 

<img width="372" alt="image" src="https://github.com/user-attachments/assets/458898a2-c165-4262-9b6d-21c2159eb71a">

Note that the message is in Json format. From here are the available options for Server Message Type. 

<img width="459" alt="image" src="https://github.com/user-attachments/assets/1113b135-4e23-485e-85d8-dc31fb302b46">

Suppose we are looking at Client A's perspective when they call. Their message sent to the server (in order to call client B) would look like this. (In this example, client B's UUID would be 1188-1343-3434-1433).
```swift
let message: [String: Any] = [
    "type": "OFFER",
    "src": self.ourPeerID,
    "dst": "1188-1343-3434-1433",
    "payload": [
        "sdp": ["type":"offer,
                "sdp":OfferSDP,
                "type" : "data",
                "connectionId" : "38324randomnumber",
                "browser": "firefox",
                "label": "38324randomnumber", //must be same as connectionId
                "reliable" : "false",
                "serialization" : "binary"
        ]
    ]
]
```
A special note, when you are the caller (client A in this case) you must generate the unique address for the connectionId. To do this in Swift you can copy this code 
<img width="886" alt="image" src="https://github.com/user-attachments/assets/3cb39509-fc8b-4e1c-81c0-6fe8c13681f9">
And afterwards, get the string by accessing datachannel.label.

If you are the person being called (Client B in this case). You must first handle the Offer Message BEFORE you append any candidates to your connection!
