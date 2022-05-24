Type: HideWeaponAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.HideWeaponAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceEditorObject sequence = this.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local7) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = conversionSystem.World

		    ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = this.Sequence
		    ulong local13 = 0

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequence(this, sequence2, local13) //(Object creator, SequenceEditorObject sequenceAsset, SequenceNodeOverrideData overrideData)
		    ulong local16 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.HideWeapon>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HideWeaponAuthoring
	System.Void .ctor()

		base..ctor()
		return


