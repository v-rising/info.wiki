Type: CritterAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CritterAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField escapeSequence = this.EscapeSequence

		ProjectM.SequenceGUID sequenceGUID = escapeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField steppedOnSequence = this.SteppedOnSequence

		if (steppedOnSequence == 0)

		    [instruction error - managed method being called is null]
		else

		    ProjectM.SequenceGUID sequenceGUID2 = steppedOnSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		endif
        

		System.Boolean boolean = steppedOnSequence.AddComponentData<ProjectM.CritterData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterAuthoring
	System.Void .ctor()
		this.Lifetime = 4.5
		this.EscapeSpeed = 4
		this.RotationSpeed = 5
		this.TurnToEscapeDuration = 0.3
		this.FadeOutTime = 4
		this.IdleAnimationSpeed = 1
		this.OnAggroAnimationSpeed = 1
		this.EscapeAnimationSpeed = 1
		this.StepCollisionSphereRadius = 0.5
		this.SteppedOnSequenceDuration = 4

		base..ctor()
		return


