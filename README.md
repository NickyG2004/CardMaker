
**Portfolio Page:** https://sites.google.com/view/nicholasgrossportfoliopage/developer-bio/card-maker

## Tools & Technologies
| Category | Technology |
| :--- | :--- |
| **Engine** | Unity 2021.3.3f1 |
| **Architecture** | Model-View-Controller (MVC) |
| **Data Management** | ScriptableObjects |
| **Spatial Logic** | Raycasting & Quaternion Math |

Sample\_01\_CardMaker   
Documentation

**Sample Purpose:** This sample was created to provide a comprehensive understanding of how the Unity editor works and the range of native functions available to programmers. It was also created to help developers use Data Objects to separate an object's logic/data from its visuals, enabling modular object development. 

**Sample Scope:**

* Learning how to use Scriptable Object to separate data (stats, card behaviors) from visuals (textures and particle effects).   
* Practicing defensive programming and custom inspector layouts to allow for non-programmer, designer-friendly data input and card creation.  
* Experimenting with the Unity resource folder, and OnValidate / OnChange Unity Methods to allow for Card visual re-rendering before entering playmode. 

**System Input:** 

* Creating CardData objects and filling out their respective data input fields.   
* Textures, particle effects, and sound effects are needed for assigning to CardData objects.

**System Output:** 

* 3D rendered card representation in the game view, created from the Card Prefab object and its assignment of a CardData object to it.

**Third Party Asset Sources:** 

* Back of Card Texture: Colorful Poker Card Back by Jeffshee from OpenGameArt.org  
* Front of Card Texture: Day Cards by Martins from OpenGameArt.org  
* Front of Card Texture: Night Cards by Martins from OpenGameArt.org

Sample\_01\_CardMaker   
User Guide

**Guide Content:** How to create a CardData object and assign it to a Card Prefab in the scene view.

**Step Guide:**

1. **Making the CardData Object:**  
   1. Right-click in the project asset folder and navigate to the CardData creation menu option.  
      1. (Create \-\> CardData \-\> DataObject)  
   2. Create the CardData object, assign a name, and migrate it to your desired asset subfolder.  
        
2. **Filling Out the CardData Object:**  
   1. View the CardData object in the Unity Inspector.  
   2. Fill out the CardData's non-changing fields:  
      1. Name, Front Texture, Back Texture, SFX/VFX  
   3. Select a Card Type to populate its required data fields:  
      1. Monster: Attack, Defense, and Level.  
      2. Modifier: isBuff/isDebuff, magnitude of the modifier.  
           
3. **Data Validation:**  
   1. Follow any prompts from HelpBoxes and review instructions shown in warning boxes for miss-entered data.  
        
4. **Putting the card in the Scene:**   
   1. Either duplicate an existing Card prefab in the scene or grab the prefab directly from the asset folder.   
   2. Assign the desired CardData Object in the Card Object’s \_data slot, and it should render in the editor in real time.
