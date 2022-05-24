Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_ManaRegenBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Energy component2 = game.GetComponent<ProjectM.Energy>()

		[instruction error - managed method being called is null]

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_ManaRegenBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Energy component2 = .GetComponent<ProjectM.Energy>()
		ProjectM.ModifiableFloat gainPerSecond = component2.GainPerSecond

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_ManaRegenBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_ManaRegenBonus/Server
	System.Void .ctor()

		base..ctor()
		return


