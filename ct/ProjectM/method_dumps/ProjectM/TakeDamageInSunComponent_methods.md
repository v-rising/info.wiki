Type: TakeDamageInSunComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 96 = 96
		ProjectM.PrefabGuidComponent debuffPrefab = this.DebuffPrefab

		System.Int32 guidHash = debuffPrefab.GuidHash

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		ProjectM.Sequencer.SequenceField sunChargeUpSequence = this.SunChargeUpSequence

		ProjectM.SequenceGUID sequenceGUID = sunChargeUpSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sunChargeUpSunbeamSequence = this.SunChargeUpSunbeamSequence

		ProjectM.SequenceGUID sequenceGUID2 = sunChargeUpSunbeamSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sunCooldownSequence = this.SunCooldownSequence

		ProjectM.SequenceGUID sequenceGUID3 = sunCooldownSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local25 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = entity.AddComponentData<ProjectM.TakeDamageInSun>(entity, local25) //(Entity entity, T componentData)
		ulong local29 = 0

		System.Boolean boolean2 = entity.AddComponentData<ProjectM.TakeDamageInSunDebuffState>(entity, local29) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TakeDamageInSun>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunComponent
	System.Void .ctor()
		this.SunChargeUpTime = 5
		this.SunCooldownTime = 1

		base..ctor()
		return


