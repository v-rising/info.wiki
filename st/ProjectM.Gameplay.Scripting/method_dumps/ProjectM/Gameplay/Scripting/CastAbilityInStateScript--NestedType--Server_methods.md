Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.CastAbilityInStateScript/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Dead component = game.GetComponent<ProjectM.Gameplay.Scripting.CastAbilityInStateScript_DataServer>()

		if (component == 0)

		    ProjectM.Gameplay.Scripting.CastAbilityInStateScript_DataServer component2 = game.GetComponent<ProjectM.Gameplay.Scripting.CastAbilityInStateScript_DataServer>()

		    ProjectM.Behaviours.BehaviourTreeState component3 = game.GetComponent<ProjectM.Behaviours.BehaviourTreeState>()

		    if (component3 == component2)
		        System.Int32 local6 = component2.AbilityIndex

		        game.ForceCastAbilityGroup()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.CastAbilityInStateScript/Server
	System.Void .ctor()
		ulong local1 = 0

		base..ctor(local1) //(Boolean junk)
		return


