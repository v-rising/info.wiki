Type: AimPreviewProjectileCursorComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileCursorComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField lineSequence = this.LineSequence
		ProjectM.Sequencer.SequenceEditorObject sequence = lineSequence.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local7) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.EntityOwner>(entity) //(Entity entity)
		    ulong local10 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.AimPreview>(entity, local10) //(Entity entity, T componentData)
		    ProjectM.Sequencer.SequenceField lineSequence2 = this.LineSequence
		    ulong local13 = 0
		    System.Single customCircleRadius = this.CustomCircleRadius
		    System.Boolean showCircle = this.ShowCircle

		    ProjectM.SequenceGUID sequenceGUID = lineSequence2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    ProjectM.Sequencer.SequenceField circleSequence = this.CircleSequence

		    ProjectM.SequenceGUID sequenceGUID2 = circleSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    System.Boolean boolean4 = .AddComponentData<ProjectM.AimPreviewProjectileCursor>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileCursorComponent
	System.Void .ctor()

		base..ctor()
		return


