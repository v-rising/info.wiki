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
		    ProjectM.Sequencer.SequenceConversionSystem/CreateData local10 = sequences[local7]
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData> _SequencesToConvert = existingSystem._SequencesToConvert

		    _SequencesToConvert.set_Item()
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


