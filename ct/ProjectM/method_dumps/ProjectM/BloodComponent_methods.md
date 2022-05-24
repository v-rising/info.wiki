Type: BloodComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat._Identifier

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()
		ProjectM.UI.UnitBloodType defaultBloodType = this.DefaultBloodType
		System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		ulong local13 = 0
		System.Boolean stopDrainOnDisconnect = this.StopDrainOnDisconnect

		System.Int32 guidHash = defaultBloodType.GuidHash
		ProjectM.UI.UnitBloodType defaultBloodType2 = this.DefaultBloodType

		System.Int32 guidHash2 = defaultBloodType2.GuidHash
		ProjectM.PrefabGuidComponent debuff = this.Debuff

		System.Int32 guidHash3 = debuff.GuidHash
		ProjectM.UI.SCT_Type bloodSCT = this.BloodSCT
		ulong local24 = 0
		ulong local25 = 0

		System.Int32 guidHash4 = bloodSCT.GuidHash
		ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent> shareVBloodAbility = this.ShareVBloodAbility

		if (shareVBloodAbility != 0)

		    ProjectM.PrefabGUID prefabGUID = shareVBloodAbility.GetPrefabGUID()
		    System.Int32 local30 = prefabGUID.GuidHash
		endif
        
		ulong local32 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create(entity, local25, local32) //(Entity entity, EntityManager entityManager, Boolean value)
		ProjectM.Sequencer.SequenceField lowBloodSequence = this.LowBloodSequence

		ProjectM.SequenceGUID sequenceGUID = lowBloodSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local39 = 0
		ulong local40 = 0

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = entity.AddComponentData<ProjectM.Blood>(entity, local39) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.BloodQualityBuff> dynamicBuffer = entity.AddBuffer<ProjectM.BloodQualityBuff>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Blood>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodComponent
	System.Void .ctor()
		this.LossPerSecond = 1
		this.StopDrainOnDisconnect = True
		this.LowBloodSequenceStartFactor = 0.4

		base..ctor()
		return


