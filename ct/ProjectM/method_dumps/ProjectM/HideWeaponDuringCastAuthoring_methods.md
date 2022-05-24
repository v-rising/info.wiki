Type: HideWeaponDuringCastAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.HideWeaponDuringCastAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceEditorObject sequence = this.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local7) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = conversionSystem.World

		    ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		    ProjectM.HideWeaponDuringCastType type = this.Type
		    System.Single customDuration = this.CustomDuration

		    System.Boolean boolean2 = .AddComponentData<ProjectM.HideWeaponDuringCast>()
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = this.Sequence
		    ulong local17 = 0

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequence(this, sequence2, local17) //(Object creator, SequenceEditorObject sequenceAsset, SequenceNodeOverrideData overrideData)
		    ulong local19 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.HideWeapon>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HideWeaponDuringCastAuthoring
	System.Void .ctor()
		this.CustomDuration = 1

		base..ctor()
		return


