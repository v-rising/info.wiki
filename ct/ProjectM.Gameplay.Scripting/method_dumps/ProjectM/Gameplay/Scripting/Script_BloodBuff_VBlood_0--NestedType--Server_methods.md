Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_VBlood_0/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_VBlood_0/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 88 = 88

		ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		System.Single _Value = component2.LossPerSecond._Value
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_VBlood_0_DataShared>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_VBlood_0/Server
	System.Void .ctor()

		base..ctor()
		return


