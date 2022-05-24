Type: Script_BloodBuff_Innocent_80


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Innocent_80
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent rollPrefabGUID = this.RollPrefabGUID
		System.Single minChanceToRestAbilityCooldown = this.MinChanceToRestAbilityCooldown
		System.Single maxChanceToRestAbilityCooldown = this.MaxChanceToRestAbilityCooldown

		System.Int32 guidHash = rollPrefabGUID.GuidHash
		System.Single requiredBloodPercentage = this.RequiredBloodPercentage
		StunLocalization.LocalizationKey localizationKey = this.SCT

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_Innocent_80>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Innocent_80
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Innocent_80
	System.Void .ctor()

		base..ctor()
		return


