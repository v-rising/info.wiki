Type: PlaySequenceOnDestroyComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDestroyComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField
		ProjectM.Sequencer.SequenceEditorObject sequence = sequenceField.Sequence
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequence, local8) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.PlaySequenceOnDestroy>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDestroy> dynamicBuffer = .AddBuffer<ProjectM.PlaySequenceOnDestroy>()
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDestroy> buffer = .GetBuffer<ProjectM.PlaySequenceOnDestroy>()
		    ProjectM.Sequencer.SequenceField sequenceField2 = this.SequenceField

		    ProjectM.SequenceGUID sequenceGUID = sequenceField2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    System.Int32 local17 = sequenceGUID.GuidHash

		    System.Int32 int32 = .Add(local17) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDestroyComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (this.SkipTranslationNetworking == False)

		    syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		    syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		endif
        

		ProjectM.Tiles.TileModelComponent component = base.GetComponent<ProjectM.Tiles.TileModelComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1825B06F1
        endif

		syncedCollection.Include<ProjectM.PlacementDestroyData>(this) //(StunlockBehaviour componentSource)

		INSN_1825B06F1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaySequenceOnDestroyComponent
	System.Void .ctor()

		base..ctor()
		return


