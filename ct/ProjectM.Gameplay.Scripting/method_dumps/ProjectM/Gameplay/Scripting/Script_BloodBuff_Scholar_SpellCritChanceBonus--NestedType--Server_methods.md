Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellCritChanceBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()
		System.Int64 local10 = 3
		System.Single quality = component2.Quality
		game. = constant18
		  = component2.
		game. = quality
		  = component2.
		game. = constant18
		  = component2.
		game. = quality
		  = component2.
		game. = constant18
		  = component2.
		game. = quality
		  = component2.
		game. = constant18
		game. = quality
		System.Single quality2 = component2.Quality
		game.DependenciesInitialized = constant19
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
		game. = constant20
		  = component2.
		game. = quality3
		  = component2.
		game. = constant20
		  = component2.
		game. = quality3
		  = component2.
		game. = constant20
		  = component2.
		game. = quality3
		  = component2.
		game. = constant20
		game. = quality3
		  = component2.
		System.Single quality4 = component2.Quality
		game.DependenciesInitialized = constant21
		System.Single _Value2 = component2.LossPerSecond._Value
		game. = quality4
		Unity.Entities.Entity debuffEntity2 = component2.DebuffEntity
		game. = _Value2
		ProjectM.SequenceGUID lowBloodSequenceGuid2 = component2.LowBloodSequenceGuid
		game. = debuffEntity2
		ProjectM.PrefabGUID shareVBloodAbility2 = component2.ShareVBloodAbility
		game. = lowBloodSequenceGuid2
		game. = shareVBloodAbility2
		game. = local10

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = shareVBloodAbility2
		game. = local4
		game. = shareVBloodAbility2
		game. = local4
		game. = shareVBloodAbility2
		game. = local4
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = shareVBloodAbility2
		game. = constant24
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellCritChanceBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		System.Int64 local8 = 3
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellCritChanceBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared>()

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

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Scholar_SpellCritChanceBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellCritChanceBonus/Server
	System.Void .ctor()

		base..ctor()
		return


