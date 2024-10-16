**In this section I will describe the code layout and thought process when developing this project**

# User Interface
The user interface for this application is developed using SwiftUI. So most of the Views in the project are written declaratively. 

## SwiftUI Views that Contain UIKit Views
One issue we ran into in this project was that the RTCVideoRenderer (The render that actually renders the video chat) is only in UIKit views. Our project uses SwftUI. In order to maintain consistency in the project, we wrapped this View in a SwiftUI View.

One view however is a SwiftUI view containing a wrapper of a UIKit view. This is our RTCVideoView (the view that we use to display the video chat). You can see in the image of the RTCVideoView class that the videoView is using UIViewRepresentable. UIViewRepresentable allows us to wrap UIKits and display them in a SwiftUI view. We will use this RTCVideoView to make our SwiftUI view for RTCVideoWrapper. 

<img width="556" alt="image" src="https://github.com/user-attachments/assets/0f46214f-3217-400e-869d-5693c46fbcd4">

And you can see the RTCVideoWrapper class we created to hold our RTCVideoRenderer. This is what really uses our Renderer that was only available in SwiftUI. 

<img width="558" alt="image" src="https://github.com/user-attachments/assets/c9af103c-738c-4e4c-b46d-8279048278a0">




