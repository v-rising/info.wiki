Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_MaxManaBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		ProjectM.Energy component3 = game.GetComponent<ProjectM.Energy>()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_MaxManaBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.Energy component3 = .GetComponent<ProjectM.Energy>()
		ProjectM.ModifiableFloat gainPerSecond = component3.GainPerSecond

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_MaxManaBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Energy component2 = .GetComponent<ProjectM.Energy>()
		ProjectM.ModifiableFloat gainPerSecond = component2.GainPerSecond

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_MaxManaBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_MaxManaBonus/Server
	System.Void .ctor()

		base..ctor()
		return


