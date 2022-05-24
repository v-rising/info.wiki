Type: RuntimeSequenceConversionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.RuntimeSequenceConversionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.World world = conversionSystem.World

		ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		ProjectM.Sequencer.SequenceConversionSystem/CreateData[] sequences = this.Sequences
		ulong local7 = 0
		System.Int32 length = sequences.Length

		if (local7 < length)
		    local7 += 1
		    ProjectM.Sequencer.SequenceConversionSystem/CreateData local9 = sequences[local7]
		    ProjectM.Sequencer.SequenceConversionSystem/CreateData local11 = sequences[local7]

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequenceWithCreatData(local9) //(CreateData createData)
		    local7 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.RuntimeSequenceConversionAsset
	System.Void .ctor()
		this.Sequences = Empty

		base..ctor()
		return


