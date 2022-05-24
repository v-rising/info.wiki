Type: AbilityTargetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityTargetAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.AbilityTarget/Type type = this.Type
		ProjectM.PrefabGuidComponent buffType = this.BuffType
		ulong local6 = 0
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(buffType, local9) //(Object x, Object y)

		if (boolean == False)
		else
		    ProjectM.PrefabGuidComponent buffType2 = this.BuffType

		    System.Int32 guidHash = buffType2.GuidHash
		endif
        
		ProjectM.BuffCategoryFlag buffCategory = this.BuffCategory

		System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityTarget>(entity, local6) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityTargetAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.AbilityTarget>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityTargetAuthoring
	System.Void .ctor()

		base..ctor()
		return


