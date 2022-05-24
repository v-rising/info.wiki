Type: ChunkWaypointSequenceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointSequenceAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField lockedSequence = this.LockedSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = lockedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField unlockedSequence = this.UnlockedSequence
		ulong local9 = 0

		ProjectM.SequenceGUID sequenceGUID2 = unlockedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local12 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.ChunkWaypointSequence>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointSequenceAuthoring
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.LockedSequence = sequenceField
		ProjectM.Sequencer.SequenceField sequenceField2 = new ProjectM.Sequencer.SequenceField()

		sequenceField2..ctor()
		this.UnlockedSequence = sequenceField2

		base..ctor()
		return


