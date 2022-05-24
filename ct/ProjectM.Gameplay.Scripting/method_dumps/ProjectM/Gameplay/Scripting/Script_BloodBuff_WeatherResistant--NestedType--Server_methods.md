Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_WeatherResistant/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared>()
		ProjectM.ModificationId garlicModificationId = component.GarlicModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single local10 = local9 / 100
		System.Int64 local11 = 3
		System.Single quality = component2.Quality
		game. = constant15
		  = component2.
		game. = quality
		  = component2.
		game. = constant15
		  = component2.
		game. = quality
		  = component2.
		game. = constant15
		  = component2.
		game. = quality
		  = component2.
		game. = constant15
		game. = quality
		System.Single quality2 = component2.Quality
		game.DependenciesInitialized = constant16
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
		game. = constant17
		  = component2.
		game. = quality3
		  = component2.
		game. = constant17
		  = component2.
		game. = quality3
		  = component2.
		game. = constant17
		  = component2.
		game. = quality3
		  = component2.
		game. = constant17
		game. = quality3
		  = component2.
		System.Single quality4 = component2.Quality
		game.DependenciesInitialized = constant18
		System.Single _Value2 = component2.LossPerSecond._Value
		game. = quality4
		Unity.Entities.Entity debuffEntity2 = component2.DebuffEntity
		game. = _Value2
		ProjectM.SequenceGUID lowBloodSequenceGuid2 = component2.LowBloodSequenceGuid
		game. = debuffEntity2
		ProjectM.PrefabGUID shareVBloodAbility2 = component2.ShareVBloodAbility
		game. = lowBloodSequenceGuid2
		game. = shareVBloodAbility2
		game. = local11

		System.Int32 int32 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int32.

		System.Int32 int322 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int322.

		System.Int32 int323 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int323.

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared>()
		  = int323.
		game. = constant31
		  = int323.
		game. = shareVBloodAbility2
		  = int323.
		game. = constant31
		  = int323.
		game. = shareVBloodAbility2
		  = int323.
		game. = constant31
		  = int323.
		game. = shareVBloodAbility2
		  = int323.
		game. = constant31
		game. = shareVBloodAbility2
		  = int323.
		game.DependenciesInitialized = constant32
		  = int323.
		game. = shareVBloodAbility2
		  = int323.
		game. = constant32
		  = int323.
		game. = shareVBloodAbility2
		  = int323.
		  = int323.
		game. = constant32
		game. = shareVBloodAbility2
		game. = int323
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_WeatherResistant/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared>()
		ProjectM.ModificationId garlicModificationId = component.GarlicModificationId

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

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableInt>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableInt>()
		System.Int32 local15 = garlicModificationId.Id

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableInt>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_WeatherResistant_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_WeatherResistant/Server
	System.Void .ctor()

		base..ctor()
		return


