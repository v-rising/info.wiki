Type: TravelBuffSequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.TravelBuffSequence>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TravelBuffSequence> dynamicBuffer = .AddBuffer<ProjectM.TravelBuffSequence>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.TravelBuffSequence> buffer = .GetBuffer<ProjectM.TravelBuffSequence>()
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField

		ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Int32 int32 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField

		base..ctor()
		return


