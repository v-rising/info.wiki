Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RelicBuff_NoBloodDrain/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		ulong local12 = 0

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RelicBuff_NoBloodDrain/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 88 = 88

		ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared>()
		ProjectM.ModificationId local5 = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		System.Int32 local8 = local5.Id
		System.Single quality = component2.Quality
		System.Single _Value = component2.LossPerSecond._Value
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()
		System.Int32 local16 = local5.Id

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.RelicBuff_NoBloodDrain_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RelicBuff_NoBloodDrain/Server
	System.Void .ctor()

		base..ctor()
		return


