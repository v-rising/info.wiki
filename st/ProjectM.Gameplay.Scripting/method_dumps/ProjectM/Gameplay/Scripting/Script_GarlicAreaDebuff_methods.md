Type: Script_GarlicAreaDebuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent garlicFever = this.GarlicFever
		ulong local5 = 0
		System.Single timerInterval = this.TimerInterval
		System.Single dynamicStacksPerTick = this.DynamicStacksPerTick

		System.Int32 guidHash = garlicFever.GuidHash
		System.Single damagePerTick = this.DamagePerTick
		damagePerTick = local11
		damagePerTick = local12

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer>()
		ulong local14 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>(entity, local14) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff
	System.Void .ctor()

		base..ctor()
		return


