Type: CombatMusicSourceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CombatMusicSourceAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequence = this.Sequence
		ulong local5 = 0

		sequence.Convert(this, conversionSystem, local5) //(Object creator, GameObjectConversionSystem conversionSystem, SequenceGUID& sequenceGUID)

		System.Boolean boolean = .AddComponentData<ProjectM.CombatMusicSource_Client>(entity, local5) //(Entity entity, T componentData)

		System.Boolean boolean2 = .AddComponent<ProjectM.CombatMusicSource_Server>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatMusicSourceAuthoring
	System.Void .ctor()

		base..ctor()
		return


