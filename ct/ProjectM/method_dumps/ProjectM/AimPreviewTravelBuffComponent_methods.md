Type: AimPreviewTravelBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewTravelBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField arcSequence = this.ArcSequence
		ProjectM.Sequencer.SequenceEditorObject sequence = arcSequence.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceField circleSequence = this.CircleSequence
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = circleSequence.Sequence
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(sequence2, local12) //(Object x, Object y)

		    if (boolean2 == False)

		        System.Boolean boolean3 = .AddComponent<ProjectM.EntityOwner>(entity) //(Entity entity)
		        ulong local15 = 0

		        System.Boolean boolean4 = .AddComponentData<ProjectM.AimPreview>(entity, local15) //(Entity entity, T componentData)
		        ProjectM.Sequencer.SequenceField arcSequence2 = this.ArcSequence
		        ulong local18 = 0
		        System.Boolean showArc = this.ShowArc

		        ProjectM.SequenceGUID sequenceGUID = arcSequence2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		        ProjectM.Sequencer.SequenceField circleSequence2 = this.CircleSequence

		        ProjectM.SequenceGUID sequenceGUID2 = circleSequence2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		        System.Boolean boolean5 = .AddComponentData<ProjectM.AimPreviewTravelBuff>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewTravelBuffComponent
	System.Void .ctor()

		base..ctor()
		return


