Type: AreaSequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.AreaSequence>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AreaSequence> dynamicBuffer = .AddBuffer<ProjectM.AreaSequence>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.AreaSequence> buffer = .GetBuffer<ProjectM.AreaSequence>()
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField

		ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Int32 int32 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField

		base..ctor()
		return


