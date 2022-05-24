Type: AimPreviewProjectileCursorNoLineComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileCursorNoLineComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.EntityOwner>(entity) //(Entity entity)
		ulong local5 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.AimPreview>(entity, local5) //(Entity entity, T componentData)
		ProjectM.Sequencer.SequenceField circleSequence = this.CircleSequence
		System.Single customCircleRadius = this.CustomCircleRadius

		ProjectM.SequenceGUID sequenceGUID = circleSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean3 = .AddComponentData<ProjectM.AimPreviewProjectileCursorNoLine>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileCursorNoLineComponent
	System.Void .ctor()

		base..ctor()
		return


