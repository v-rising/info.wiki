Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_ResourceDamageBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()
		System.Int64 local9 = 3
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
		game. = local9

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single2 = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single3 = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single3
		game. = shareVBloodAbility2
		game. = single3
		game. = shareVBloodAbility2
		game. = single3
		game. = shareVBloodAbility2
		game. = single3
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = single3
		//UNKNOWN CLASS OFFSET READ HERE
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single3
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single3
		game. = shareVBloodAbility2
		game. = constant32
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_ResourceDamageBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		System.Int64 local8 = 3
		game. = constant14
		  = component2.
		game. = quality
		  = component2.
		game. = constant14
		  = component2.
		game. = quality
		  = component2.
		game. = constant14
		  = component2.
		game. = quality
		  = component2.
		game. = constant14
		  = component2.
		game. = quality
		game.DependenciesInitialized = constant15
		System.Single quality2 = component2.Quality
		game. = quality2
		System.Single _Value = component2.LossPerSecond._Value
		game. = _Value
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity
		game. = debuffEntity
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid
		game. = lowBloodSequenceGuid
		ProjectM.PrefabGUID shareVBloodAbility = component2.ShareVBloodAbility
		game. = shareVBloodAbility
		  = component2.
		game. = component2

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		System.Boolean boolean3 = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		  = boolean3.
		game. = constant26
		  = boolean3.
		game. = 0
		  = boolean3.
		game. = constant26
		  = boolean3.
		game. = 0
		  = boolean3.
		game. = constant26
		  = boolean3.
		game. = 0
		  = boolean3.
		game. = constant26
		game. = 0
		  = boolean3.
		game.DependenciesInitialized = constant27
		  = boolean3.
		game. = 0
		  = boolean3.
		game. = constant27
		  = boolean3.
		game. = 0
		  = boolean3.
		  = boolean3.
		game. = constant27
		game. = 0
		game. = boolean3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_ResourceDamageBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared>()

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

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Worker_ResourceDamageBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_ResourceDamageBonus/Server
	System.Void .ctor()

		base..ctor()
		return


