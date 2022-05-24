Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Innocent_50/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Int64 local10 = 3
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

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Int32 int32 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int32.

		System.Int32 int322 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int322.

		System.Int32 int323 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int323.

		System.Int32 int324 = game.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		  = int324.

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared>()
		  = int324.
		game. = constant34
		  = int324.
		game. = constant19
		  = int324.
		game. = constant34
		  = int324.
		game. = constant19
		  = int324.
		game. = constant34
		  = int324.
		game. = constant19
		  = int324.
		game. = constant34
		game. = constant19
		  = int324.
		game.DependenciesInitialized = constant35
		  = int324.
		game. = constant19
		  = int324.
		game. = constant35
		  = int324.
		game. = constant19
		  = int324.
		  = int324.
		game. = constant35
		game. = constant19
		game. = int324
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Innocent_50/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared>()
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

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableInt>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableInt>()

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableInt>()

		System.Boolean boolean4 = game.RemoveModification<ProjectM.ModifiableInt>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Innocent_50_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Innocent_50/Server
	System.Void .ctor()

		base..ctor()
		return


