Type: SequencerEventBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequencerEventBuilder
	static System.Void ConvertParameter(Stunlock.Sequencer.BlackboardParameterBuilder& parameter, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String guid = parameter.Guid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(guid) //(String guid)
		parameter.Index = registerIndex
		parameter.HasConverted = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequencerEventBuilder
	System.Int32 AddAssetReference(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, UnityEngine.Object asset)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(asset, local5) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<Stunlock.Sequencer.SequenceAssetReferences>(entity) //(Entity entity)

		    if (boolean2 == False)
		        Stunlock.Sequencer.SequenceAssetReferences sequenceAssetReferences = new Stunlock.Sequencer.SequenceAssetReferences()

		        sequenceAssetReferences..ctor()
		        System.Collections.Generic.List`1<UnityEngine.Object> list = new System.Collections.Generic.List`1<UnityEngine.Object>()

		        list..ctor()
		        sequenceAssetReferences.Objects = list

		        Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<Stunlock.Sequencer.SequenceAssetReferences>()
		    else

		        Stunlock.Sequencer.SequenceAssetReferences componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>()
		    endif
            
		    System.Collections.Generic.List`1<UnityEngine.Object> objects = componentData.Objects

		    objects.Add(asset) //(T item)
		    System.Collections.Generic.List`1<UnityEngine.Object> objects2 = componentData.Objects
		    System.Int32 _size = objects2._size
		    return _size
		endif
        
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequencerEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequencerEventBuilder
	System.Void .ctor()

		this.Convert()
		return


