Type: AimPreviewProjectileComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileComponent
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

		    ProjectM.SequenceGUID sequenceGUID = lineSequence2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    System.Boolean boolean4 = .AddComponentData<ProjectM.AimPreviewProjectile>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewProjectileComponent
	System.Void .ctor()

		base..ctor()
		return


