How We Determine What a Main Input is

A Short Hike uses the same button for reading signs, climbing walls, jumping and climbing, so when the player presses the main input button (A on a Xbox Controller, X on a Playstation Controller, and Space on Keyboard), we first determine what input the player is trying to accomplish.

We begin by having a bool called "main input" which is turned on when the player press the main input button. This then triggers a function called "CheckMainInput". Each possible outcome of the input, interacting, climbing, jumping and gliding has its own bool associated with it which will be turned on in CheckMainInput depending on the context of the button push.

First we check if the player is in the trigger of an interactable. If so, the Input is an interact input, so we turn on the bool for the InteractInput.

Next we check if the player is standing in front of a wall and if they have enough golden feathers to climb. If they are, we turn the climbinput on. 

Then, we check if the input is a jump input. This can only be true if you havn't jumped too recently (approximately 6 frames prior) and that you are either on the ground or have at least one golden feather. If the input meets all these conditions, we set the jump input bool to true. We also run a few other checks. If you arn't on the ground when you jump, we take away a golden feather from the player and play the wing flap sound, else if you are on the ground we play the jump sound. If you have zero golden feathers less, then we set Claire's cape to blue. These checks are all only run on the first frame of the jump to ensure we don't take away too many golden feathers, or repeat the sounds. 

Finally, we check if its a glide input. We have a timer running in the function that measures how long the player has been holding the Main input button. If they've been holding it for approximately 15 frames, we set glide input to true. 

Each check is set up so it can only set its bool to true if the prior checks failed (i.e ClimbInput can only be true if you cant interact, and GlideInput can only be true if you cant interact, climb or jump. 

These Inputs are then used later in the script for determining the physics on the player as well as the types of movements they are allowed to make. Each different input can lead to radically different calculations, but it all starts in the CheckMainInput function so that we can be sure we understand what the players is trying to accomplsh.
