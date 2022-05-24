Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_100/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate genericEventDelegate = new ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate()
		ulong local4 = 0

		genericEventDelegate..ctor(local4, {'BiteFinishedEvent' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddEventListener<ProjectM.Gameplay.Scripting.BiteFinishedEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_100/Server
	static System.Void BiteFinishedEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity)

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Gameplay.Scripting.BiteFinishedEvent component = game.GetComponent<ProjectM.Gameplay.Scripting.BiteFinishedEvent>(eventEntity) //(Entity entity)

		[instruction error - managed method being called is null]

		if (component != 0)

		    ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		    ProjectM.Health component3 = .GetComponent<ProjectM.Health>()

		    ProjectM.Gameplay.Scripting.BloodBuff_Brute_100_DataShared component4 = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_100_DataShared>()

		    System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		    local8 = bloodMoonBuffBonus

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    game.DealHealing()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_100/Server
	System.Void .ctor()

		base..ctor()
		return


