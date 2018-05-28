# Project Creation

We recommend holding off on creating new projects until 0.2 is merged into master.

As of version 0.2 Usagi will include a template for a new project.  
This rakefile is in Usagi/Templates.  

1. Create a directory where you wish to create your new project  

1. Either check-out Usagi to this directory or add it as a submodule to a repository created in that directory
  The engine should always be placed in a folder named 'Usagi' (case sensitive)

1. In a command terminal go the following:
```
cd Usagi\Templates
rake project=<<NameOfProject>>
```
The project name should not include any spaces.  

You will now have a blank project which includes all of the necessary files to create a game. It even has an empty mode called ModeGame which you can use to start development.   

To build the game first right-click and build on the ProjectGenerator solution.  
Then set the solution which matches <<NameOfProject>> as the default startup project and run.  

ModeGame inherits from usg::SystemsMode which handles set-up of the ECS systems. Modes which do not use the systems (such as menus and title screens) should inherit directly from usg::Mode instead.  
Modes using 2D rendering will also likely only need a single RenderTarget rather than having an instance of usg::PostFX.    

Components which you want your scene root to include are merged in with Data\Entities\Root.yml (the default assumes a ModelMgrComponent and PhysicsScene).  
