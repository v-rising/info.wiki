Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Rogue_AttackSpeedBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Int64 local8 = 3
		System.Single quality = component2.Quality
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		game. = quality
		System.Single quality2 = component2.Quality
		game.DependenciesInitialized = constant17
		System.Single _Value = component2.LossPerSecond._Value
		game. = quality2
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity
		game. = _Value
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid
		game. = debuffEntity
		ProjectM.PrefabGUID shareVBloodAbility = component2.ShareVBloodAbility
		  = component2.
		game. = lowBloodSequenceGuid
		game. = shareVBloodAbility
		game. = component2
		System.Single quality3 = component2.Quality
		game. = constant18
		  = component2.
		game. = quality3
		  = component2.
		game. = constant18
		  = component2.
		game. = quality3
		  = component2.
		game. = constant18
		  = component2.
		game. = quality3
		  = component2.
		game. = constant18
		game. = quality3
		  = component2.
		System.Single quality4 = component2.Quality
		game.DependenciesInitialized = constant19
		System.Single _Value2 = component2.LossPerSecond._Value
		game. = quality4
		Unity.Entities.Entity debuffEntity2 = component2.DebuffEntity
		game. = _Value2
		ProjectM.SequenceGUID lowBloodSequenceGuid2 = component2.LowBloodSequenceGuid
		game. = debuffEntity2
		ProjectM.PrefabGUID shareVBloodAbility2 = component2.ShareVBloodAbility
		game. = lowBloodSequenceGuid2
		game. = shareVBloodAbility2
		game. = local8

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = constant22
		game. = single
		game. = constant22
		game. = single
		game. = constant22
		game. = single
		game. = constant22
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = single
		//UNKNOWN CLASS OFFSET READ HERE
		game. = constant22
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = constant22
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = constant22
		game. = constant20
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Rogue_AttackSpeedBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		  = bloodMoonBuffBonus * .

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Rogue_AttackSpeedBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Rogue_AttackSpeedBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Rogue_AttackSpeedBonus/Server
	System.Void .ctor()

		base..ctor()
		return


