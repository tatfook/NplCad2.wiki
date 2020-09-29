#### Coordinate System
- CAD uses a **right-handed** coordinate system
- Paracraft uses a **left-handed** coordinate system 
<img width="638" src="https://user-images.githubusercontent.com/5885941/94533007-304f5e80-0271-11eb-91ae-49e55afba70e.png">
- Crreate shapes in nplcad
```lua
createNode("object0","#ffc658",true)
cylinder("union",0.5,1,"#ffc658")
move(0,0,3)
cube("union",1,"#ffc658")
move(3,0,0)
sphere("union",0.2,"#ffc658")
```
