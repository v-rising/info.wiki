Type: PlaySequenceOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    base.ConvertEventIds()
		    ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		    System.Int32 int32 = conditional.Convert()

		    System.Boolean boolean2 = conditional.HasComponent<ProjectM.PlaySequenceOnGameplayEvent>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.PlaySequenceOnGameplayEvent>(entity) //(Entity entity)
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.PlaySequenceOnGameplayEvent>(entity) //(Entity entity)
		    endif
            

		    System.Int32 int322 = conditional.Add(entity) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


