Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		System.Single proximityActivationTime = component.ProximityActivationTime
		System.Single proximityActivationTime2 = component.ProximityActivationTime

		if ( != 0)
		    System.Single proximityActivationTime3 = component.ProximityActivationTime
		    ulong local9 = 0

		    game.PlaySequence()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Client
	System.Void .ctor()

		base..ctor()
		return


