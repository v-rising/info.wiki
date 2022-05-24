Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		ProjectM.SequenceGUID failSummonCastleSequence = component.FailSummonCastleSequence
		  = component.
		System.Int32 int32 = component.CastleAlreadyClaimedKey._d
		System.Int32 int322 = component.NotCloseEnoughKey._d
		  = component.

		Unity.Entities.Entity owner = game.GetOwner()
		ulong local13 = 0

		game.PlaySequence()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Client
	System.Void .ctor()

		base..ctor()
		return


