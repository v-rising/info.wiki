Type: DeadSequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField deathSequence = this.DeathSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = deathSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField additionalDeathSequence = this.AdditionalDeathSequence
		ulong local9 = 0

		if (additionalDeathSequence != 0)

		    ProjectM.SequenceGUID sequenceGUID2 = additionalDeathSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		endif
        
		ulong local12 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.DeadSequence>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceComponent
	System.Void .ctor()

		base..ctor()
		return


