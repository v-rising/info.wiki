Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		ProjectM.ResistanceData component3 = .GetComponent<ProjectM.ResistanceData>()
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.
		  = component3.

		ProjectM.Dead component4 = game.GetComponent<ProjectM.UnitStats>()

		if (component4 == 0)

		    if (constant25 <= constant24)

		        System.Single garlicExposureTimeModifier = ProjectM.ResistanceHelper.GetGarlicExposureTimeModifier()

		        if (constant28 != 0)

		            if (GetComponent > 0)

		                game.CreateStacksIncreaseEvent()

		                game.SetComponentImmediate<ProjectM.Buff>()
		            else

		                game.Destroy()
		            endif
                    
		            ulong local21 = 0

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer>()
		        else

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff_DataServer>()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaLeaveZoneDebuff/Server
	System.Void .ctor()

		base..ctor()
		return


