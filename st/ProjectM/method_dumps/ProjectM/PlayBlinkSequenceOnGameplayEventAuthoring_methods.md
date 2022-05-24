Type: PlayBlinkSequenceOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayBlinkSequenceOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceEditorObject sequence = this.Sequence
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local7) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = conversionSystem.World

		    ProjectM.Sequencer.SequenceConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequenceConversionSystem>()
		    ulong local12 = 0

		    base.ConvertEventIds()
		    ProjectM.Sequencer.SequenceEditorObject sequence2 = this.Sequence
		    ulong local15 = 0

		    ProjectM.SequenceGUID sequenceGUID = existingSystem.AddSequence(this, sequence2, local15) //(Object creator, SequenceEditorObject sequenceAsset, SequenceNodeOverrideData overrideData)
		    ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		    System.Int32 int32 = conditional.Convert()

		    System.Boolean boolean2 = .HasComponent<ProjectM.PlayBlinkSequenceOnGameplayEvent>(entity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlayBlinkSequenceOnGameplayEvent> buffer = .GetBuffer<ProjectM.PlayBlinkSequenceOnGameplayEvent>()
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlayBlinkSequenceOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.PlayBlinkSequenceOnGameplayEvent>()
		    endif
            

		    System.Int32 int322 = .Add(local4) //(T elem)
		    return
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("Sequence is null on event in PlayBlinkSequenceOnHitComponent. GameObject: ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string, this) //(Object message, Object context)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayBlinkSequenceOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


