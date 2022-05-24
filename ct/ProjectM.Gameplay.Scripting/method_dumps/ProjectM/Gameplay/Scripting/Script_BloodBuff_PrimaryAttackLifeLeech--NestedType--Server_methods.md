Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryAttackLifeLeech/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()
		System.Single local10 = lerpedValue * 1.3

		ProjectM.LifeLeech component3 = game.GetComponent<ProjectM.LifeLeech>()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared>()

		game.SetComponentImmediate<ProjectM.LifeLeech>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryAttackLifeLeech/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.LifeLeech component3 = .GetComponent<ProjectM.LifeLeech>()
		System.Single _Value = component3.PhysicalLifeLeechFactor._Value

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.LifeLeech>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryAttackLifeLeech/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.LifeLeech component2 = .GetComponent<ProjectM.LifeLeech>()
		System.Single _Value = component2.PhysicalLifeLeechFactor._Value

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryAttackLifeLeech_DataShared>()

		game.SetComponentImmediate<ProjectM.LifeLeech>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryAttackLifeLeech/Server
	System.Void .ctor()

		base..ctor()
		return


