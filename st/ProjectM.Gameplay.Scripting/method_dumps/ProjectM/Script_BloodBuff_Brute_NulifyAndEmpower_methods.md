Type: Script_BloodBuff_Brute_NulifyAndEmpower


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_NulifyAndEmpower
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> empowerBuff = this.EmpowerBuff

		ProjectM.PrefabGUID prefabGUID = empowerBuff.GetPrefabGUID()
		System.Single nulifyChance = this.NulifyChance
		nulifyChance = local8
		nulifyChance = local9

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_Brute_NulifyAndEmpower>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_NulifyAndEmpower
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_NulifyAndEmpower
	System.Void .ctor()

		base..ctor()
		return


