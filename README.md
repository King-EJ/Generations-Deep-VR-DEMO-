UGVR patch for Generations Deep - Test [Godot Engine]

INSTALL (game folder = the folder with the game .exe)
 extract zip into game folder add --rendering-driver d3d12 to a shortcut if game lags or crashes

 [**Launch_VR_or_Flat.bat**
 It asks you to pick:
V: turns the VR mod on and starts the game in VR.
F: turns the VR mod off and starts the game normally on your monitor.
Q: quits without starting.]

Controls
-
A = Interact

B = Reload (?)

Y= Inventory

X= Heal

LT= Aim

RT = Fire

L3 = Sprint

R3 = Crouch

  [WEAPON_OPTIONS]
  aim_with_hand_when_armed=true  with a weapon out, aiming (and walking direction) follows the
                     right controller instead of your head
  weapon_follows_hand=true  the weapon/arms model is moved to the right controller
  weapon_grip_in_view=Vector3(0.13, -0.17, -0.3)  which point of the game's weapon view sits in
                     your hand: x = right, y = up, z = forward(-)/back(+). Tweak if the gun sits
                     too far forward/back/sideways in your hand.
  weapon_scale=1.0   size of the weapon/arms model (default for weapons not adjusted yet)
  weapon_offsets={}  per-weapon position/size, filled in by live adjust - each weapon
                     (Pipe, Revolver, Shotgun, ...) remembers its own
  reload_assist=true while reloading, the game's cursor is put on the bullets in your gun
                     hand automatically - just pull the trigger to load each bullet
  LIVE ADJUST (weapon out): press left Y + right B together -> adjust mode (buzz)
     left stick  = move gun left/right/forward/back
     right stick up/down = move gun up/down, right stick left/right = smaller/bigger
     press Y + B again -> saved to the options file (walking/turning are off while adjusting)
  gun_laser=true     red laser sight from the barrel to where the shot will hit
  gun_laser_beam=false  false = only the red dot, true = beam + dot
  hide_weapon_arms=true hide the game's arms on the weapons (gun and bullets stay)
  gun_laser_color=Color(1, 0.05, 0.05, 1)   red, green, blue, alpha (0-1)
  holsters=true      right hand + grip at a body spot pulls out a quick slot (buzz when in a zone):
                       right hip = slot 1, over right shoulder = slot 2,
                       left hip = slot 3, chest = slot 4
                       
  [CHEAT_OPTIONS]
  
  infinite_health=true  health is kept full
  infinite_ammo=true    the loaded magazine is kept full (no reloading needed)
  
  [COMBO_OPTIONS]  press both buttons together
  
  **combo_grip_x_action="journal"**
  
  hold right grip + press left X
  
  **combo_grip_y_action="map"**
  
  hold right grip + press left Y
  
 Recalibrate height any time: right controller above your head, press B.

Issues 
- weapons float and dont follow hand good,aim revolver to put i close by hand
- puzzle have to be done with out VR (save do puzzle flat then save and reload after puzzle done)
- alot of unassigned button on screen when game start but will dis-sapper
- and more
