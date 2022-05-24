Type: PlaySequenceOnTargetOnDamageTakenComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnTargetOnDamageTakenComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceEditorObject newSequence = this.NewSequence
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(newSequence, local12) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1825B0B24
            endif

		    System.Boolean boolean3 = .HasComponent<ProjectM.PlaySequenceOnTargetOnDamageTaken>(entity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnTargetOnDamageTaken> dynamicBuffer = .AddBuffer<ProjectM.PlaySequenceOnTargetOnDamageTaken>()
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnTargetOnDamageTaken> buffer = .GetBuffer<ProjectM.PlaySequenceOnTargetOnDamageTaken>()
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Single damageThreshold = this.DamageThreshold

		    System.Int32 int32 = .Add(sequenceGUID) //(T elem)
		endif
        
		return

		INSN_1825B0B24:

		UnityEngine.GameObject gameObject = base.gameObject

		System.String string = System.String.Format("{0} have an outdated sequence, set the new sequence and remove the outdated.", gameObject) //(String format, Object arg0)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnTargetOnDamageTakenComponent
	System.Void .ctor()

		base..ctor()
		return


