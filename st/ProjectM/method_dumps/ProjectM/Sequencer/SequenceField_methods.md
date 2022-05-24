Type: SequenceField


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceField
	ProjectM.SequenceGUID Convert(UnityEngine.Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceEditorObject sequence = this.Sequence
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local5) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = conversionSystem.World

		    ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		    ProjectM.Sequencer.SequenceNodeOverrideData overrideData = this.OverrideData
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = this.Sequence

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequence(creator, sequence2, overrideData) //(Object creator, SequenceEditorObject sequenceAsset, SequenceNodeOverrideData overrideData)
		else
		    ulong local14 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceField
	System.Void Convert(UnityEngine.Object creator, GameObjectConversionSystem conversionSystem, ProjectM.SequenceGUID& sequenceGUID)
		ProjectM.Sequencer.SequenceEditorObject sequence = this.Sequence
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local6) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = conversionSystem.World

		    ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		    ProjectM.Sequencer.SequenceNodeOverrideData overrideData = this.OverrideData
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = this.Sequence

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequence(creator, sequence2, overrideData) //(Object creator, SequenceEditorObject sequenceAsset, SequenceNodeOverrideData overrideData)
		else
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		endif
        
		sequenceGUID.GuidHash = boolean
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceField
	UnityEngine.GameObject[] GetGameObjectReferences()
		ProjectM.Sequencer.SequenceNodeOverrideData overrideData = this.OverrideData

		UnityEngine.GameObject[] gameObjectReferences = overrideData.GetGameObjectReferences()
		return gameObjectReferences
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceField
	System.Void .ctor()
		ProjectM.Sequencer.SequenceNodeOverrideData sequenceNodeOverrideData = new ProjectM.Sequencer.SequenceNodeOverrideData()

		sequenceNodeOverrideData..ctor()
		this.OverrideData = sequenceNodeOverrideData

		base..ctor()
		return


