Type: AbilityCastSequenceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastSequenceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilityCastSequenceData>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.AbilityCastSequenceData> dynamicBuffer = .AddBuffer<ProjectM.AbilityCastSequenceData>()
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityCastSequenceData> buffer = .GetBuffer<ProjectM.AbilityCastSequenceData>()
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Int32 local17 = sequenceGUID.GuidHash

		    System.Int32 int32 = .Add(local17) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastSequenceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastSequenceComponent
	System.Void .ctor()
		ProjectM.Sequencer.SequenceField sequenceField = new ProjectM.Sequencer.SequenceField()

		sequenceField..ctor()
		this.SequenceField = sequenceField

		base..ctor()
		return


