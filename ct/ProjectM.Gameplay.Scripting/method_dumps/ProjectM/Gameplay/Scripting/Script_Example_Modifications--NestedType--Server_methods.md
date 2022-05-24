Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_Modifications/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Example_Modifications_DataServer>()

		if (local2 != 0)

		    [instruction error - managed method being called is null]

		    if (local2 == 0)

		        System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		    else

		        System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		          = local2.
		    endif
            

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Example_Modifications_DataServer>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_Modifications/Server
	System.Void .ctor()

		base..ctor()
		return


