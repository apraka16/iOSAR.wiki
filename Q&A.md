Q&A:
Q1: 
What is the purpose of `var inStateOfPlayForGestureControl`?
A1: 
Twofold:
1. To make sure tap gesture is active when user is in play mode and never else.
2. When new planes are added or earlier planes are updated, there is a possibility that playMode gets reactivated, since the logic of when the playMode is activated is thin currently, being based on plane detection which itself happens real-time and tad violently as well. Hence, once a user is in the playMode, application should not restart the game in the middle of playMode when planes are being updated. `inStateOfPlayForGestureControl` obviates this possibility

