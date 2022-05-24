Type: EquipmentComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()
		ProjectM.PrefabGuidComponent unarmedBuff = this.UnarmedBuff
		ulong local21 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(unarmedBuff, local21) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent unarmedBuff2 = this.UnarmedBuff

		    System.Int32 guidHash = unarmedBuff2.GuidHash
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSetBuff> dynamicBuffer = .AddBuffer<ProjectM.EquipmentSetBuff>(local21) //(Entity entity)
		ulong local27 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)
		ProjectM.UnitLevelDamageSettingsAsset levelDamageSettings = this.LevelDamageSettings

		levelDamageSettings.Convert(entity, local27) //(Entity entity, EntityManager entityManager)
		ProjectM.Sequencer.SequenceField itemDestroyedSequence = this.ItemDestroyedSequence

		ProjectM.SequenceGUID sequenceGUID = itemDestroyedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence.Sequence = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 
		itemDestroyedSequence. = 0

		System.Boolean boolean2 = itemDestroyedSequence.AddComponentData<ProjectM.Equipment>()

		System.Boolean boolean3 = itemDestroyedSequence.AddComponentData<ProjectM.CustomizationFeatures>(entity, local6) //(Entity entity, T componentData)
		ulong local36 = 0

		System.Boolean boolean4 = itemDestroyedSequence.AddComponentData<ProjectM.CurrentGender>(entity, local36) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Equipment>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.CustomizationFeatures>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentComponent
	System.Void .ctor()

		base..ctor()
		return


