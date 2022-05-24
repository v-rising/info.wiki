Type: PlaySequenceOnDeathComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDeathComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.PlaySequenceOnDeath>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDeath> dynamicBuffer = .AddBuffer<ProjectM.PlaySequenceOnDeath>()
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDeath> buffer = .GetBuffer<ProjectM.PlaySequenceOnDeath>()
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Int32 local17 = sequenceGUID.GuidHash

		    System.Int32 int32 = .Add(local17) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDeathComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDeathComponent
	System.Void .ctor()

		base..ctor()
		return


