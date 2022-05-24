Type: EntitySequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EntitySequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.SpawnEntitySequence>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.SpawnEntitySequence> dynamicBuffer = .AddBuffer<ProjectM.SpawnEntitySequence>()
		    endif
            

		    System.Boolean boolean3 = .HasComponent<ProjectM.EntitySequence>(entity) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_18250257D
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.EntitySequence> dynamicBuffer2 = .AddBuffer<ProjectM.EntitySequence>()

		    INSN_18250257D:
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Int32 local17 = sequenceGUID.GuidHash

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnEntitySequence> buffer = .GetBuffer<ProjectM.SpawnEntitySequence>()

		    System.Int32 int32 = .Add(local17) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntitySequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sequence, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = sequenceField2.Sequence

		    System.Boolean boolean2 = sequence2.BlackboardParameterWithNameExists("Owner") //(String name)

		    if (boolean2 != False)

		        syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		    endif
            

		    syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntitySequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField

		base..ctor()
		return


