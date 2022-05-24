Type: ServantCoffinstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 120 = 120
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.ServantCoffinstation>()
		ProjectM.PrefabGuidComponent spawnTravelBuff = this.SpawnTravelBuff
		System.Single single = this.SpawnExitOffset.z

		System.Int32 guidHash = spawnTravelBuff.GuidHash
		ProjectM.Sequencer.SequenceField spawnAnimationSequence = this.SpawnAnimationSequence

		ProjectM.SequenceGUID sequenceGUID = spawnAnimationSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeConversionSequence = this.ActiveConversionSequence

		ProjectM.SequenceGUID sequenceGUID2 = activeConversionSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeServantSequence = this.ActiveServantSequence
		ulong local20 = 0

		ProjectM.SequenceGUID sequenceGUID3 = activeServantSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField wakeUpReadySequence = this.WakeUpReadySequence
		ulong local24 = 0

		ProjectM.SequenceGUID sequenceGUID4 = wakeUpReadySequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local27 = 0

		System.Boolean boolean2 = wakeUpReadySequence.AddComponentData<ProjectM.ServantCoffinEffects>()

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer = wakeUpReadySequence.AddBuffer<ProjectM.StationBonusBuffer>(entity) //(Entity entity)
		ProjectM.ServantCoffinstationAuthoring/StationBonusArray bonuses = this.Bonuses

		System.Int32 length = bonuses.Length

		if (local6 < length)
		    ProjectM.ServantCoffinstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		    ProjectM.StationBonusDataComponent item = bonuses2.Item
		    ulong local36 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(item, local36) //(Object x, Object y)

		    if (boolean3 == False)

		        ProjectM.PrefabGuidComponent component = item.GetComponent<ProjectM.PrefabGuidComponent>()

		        System.Int32 guidHash2 = component.GuidHash

		        System.Int32 int32 = .Add(guidHash2) //(T elem)
		    endif
            
		    ProjectM.ServantCoffinstationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		    local6 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> dynamicBuffer2 = bonuses.AddBuffer<ProjectM.InventoryBuffer>()

		System.Boolean boolean4 = bonuses.AddComponent<ProjectM.InventoryOwner>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServantCoffinstation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationAuthoring
	System.Void .ctor()

		base..ctor()
		return


