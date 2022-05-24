Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplodeCloseBarrelOnCast/Server
	static System.Void AbilityCastEnded(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)

		if (data.WasInterrupted == False)

		    Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		      = component.

		    ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrelOnCast_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrelOnCast_DataShared>()

		    Unity.Entities.Entity entity = game.CreateEvent<ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrel_Event>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplodeCloseBarrelOnCast/Server
	System.Void .ctor()

		base..ctor()
		return


