Type: TargetAOESequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.TargetAOESequence>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence> dynamicBuffer = .AddBuffer<ProjectM.TargetAOESequence>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence> buffer = .GetBuffer<ProjectM.TargetAOESequence>()
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField

		ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField impactSequenceField = this.ImpactSequenceField

		ProjectM.SequenceGUID sequenceGUID2 = impactSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.CurveReference timeEvaluateCurve = this.TimeEvaluateCurve

		System.Int32 int32 = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField
		ProjectM.Sequencer.SequenceField sequenceField2 = new ProjectM.Sequencer.SequenceField()

		sequenceField2..ctor()
		this.ImpactSequenceField = sequenceField2

		base..ctor()
		return


