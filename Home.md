Welcome to the KeyAbilityMapping wiki!

# How to  run example project .

 1.  Buy plugins "Key Ability Mapping", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "KeyAbilityMapping" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "KeyAbilityMapping" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/4212df5f-b7c0-4101-bc0c-34c93c91ed7a)

# How to add new key-Ability data.

1.Create new Input Action IA_AttackB, add it to "IMC_Default", set press key

![image](https://github.com/user-attachments/assets/7f0695b8-2cb4-412b-b872-98976f06b87f)
![image](https://github.com/user-attachments/assets/14e355d2-20ce-4096-9a93-025e730887e8)

2. add new ActGameplayAbility data, new montage data 

![image](https://github.com/user-attachments/assets/7b489cb5-a0e1-4916-9d57-6f7b10f2e22c)
![image](https://github.com/user-attachments/assets/a72ee412-57e8-44f4-b6d9-77a41fb0b1b4)

3. Open DT_CharacterPrototype , add default skill

![image](https://github.com/user-attachments/assets/5f0578e6-ef88-43fc-b90b-8637015754a1)

4.Find BP_Player, Add Key input map

![image](https://github.com/user-attachments/assets/110ecd74-ffda-4ed7-be88-16122ca6a1b0)

# Blueprint Description

* Assets: Character Skelemesh,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage
* Config: Key Ability Mapping Data
* Input : Input Actions
* Map: Test Map