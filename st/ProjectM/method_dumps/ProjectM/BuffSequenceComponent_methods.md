Type: BuffSequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.BuffSequence>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BuffSequence> dynamicBuffer = .AddBuffer<ProjectM.BuffSequence>()
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.Sequencer.BuffSequenceSpawned>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_1847BD253
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.BuffSequenceSpawned> dynamicBuffer2 = .AddBuffer<ProjectM.Sequencer.BuffSequenceSpawned>()

		INSN_1847BD253:
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert()
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField

		ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.BuffSequence> buffer = .GetBuffer<ProjectM.BuffSequence>()

		System.Int32 int322 = .Add(sequenceGUID) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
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
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField

		base..ctor()
		return


