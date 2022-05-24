Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.RingAoE_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.RingAoE_DataShared>()
		System.Int32 eventId = component.GameplayEventId.EventId
		System.Single timeBetweenHits = component.TimeBetweenHits

		ProjectM.Age component2 = game.GetComponent<ProjectM.Age>()
		ulong local8 = 0

		game.PlaySequence()

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RingAoE_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE/Client
	System.Void .ctor()

		base..ctor()
		return


