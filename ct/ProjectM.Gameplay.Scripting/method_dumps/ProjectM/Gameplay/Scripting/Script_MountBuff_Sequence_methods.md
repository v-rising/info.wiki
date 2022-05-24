Type: Script_MountBuff_Sequence


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountBuff_Sequence
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequence = this.Sequence

		ProjectM.SequenceGUID sequenceGUID = sequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.MountBuff_Sequence_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountBuff_Sequence
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.Sequence = sequenceField

		base..ctor()
		return


