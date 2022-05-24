Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Satiated/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared>()
		ProjectM.ModificationId modificationId = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.Blood component3 = .GetComponent<ProjectM.Blood>()
		System.Single local16 = local14 / 100

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Satiated/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 88 = 88

		ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared>()
		ProjectM.ModificationId modificationId = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Int32 local8 = modificationId.Id

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Satiated_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Satiated/Server
	System.Void .ctor()

		base..ctor()
		return


