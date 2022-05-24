Type: IndoorMusicAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.IndoorMusicAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequence = this.Sequence
		ulong local5 = 0

		sequence.Convert(this, conversionSystem, local5) //(Object creator, GameObjectConversionSystem conversionSystem, SequenceGUID& sequenceGUID)
		System.Single endDelay = this.EndDelay

		System.Boolean boolean = .AddComponentData<ProjectM.IndoorMusic>(entity, local5) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.IndoorMusicAuthoring
	System.Void .ctor()

		base..ctor()
		return


