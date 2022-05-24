Type: Script_MountedAbilityCastSequence


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountedAbilityCastSequence
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequence = this.Sequence

		ProjectM.SequenceGUID sequenceGUID = sequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Int32 local7 = sequenceGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.MountedAbilityCastSequence_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountedAbilityCastSequence
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.Sequence = sequenceField

		base..ctor()
		return


