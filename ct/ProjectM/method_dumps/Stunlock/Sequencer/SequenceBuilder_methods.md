Type: SequenceBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceBuilder
	System.Void .ctor(System.String sequenceAssetGuid, Stunlock.Sequencer.FlowEventBuilder rootNode, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, System.Boolean playInFlyMode, System.Boolean playOnStealthedUnits)

		base..ctor()
		this.SequenceAssetGuid = sequenceAssetGuid
		this.RootNode = rootNode
		this.BlackboardBuilder = blackboardBuilder
		this.PlayInFlyMode = 0
		this.PlayOnStealthedUnits = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceBuilder
	Stunlock.Sequencer.SequencerEventBuilder[] BuildSequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, System.String sequenceName, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 96 = 96
		ulong local10 = 0
		System.Int32 104 = 104
		ulong local12 = 0
		System.Int32 92 = 92
		ulong local14 = 0
		ulong local17 = 0
		System.Int32 100 = 100
		ulong local19 = 0
		ulong local22 = 0
		System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> list = new System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder>()

		list..ctor()
		Stunlock.Sequencer.FlowEventBuilder rootNode = this.RootNode

		list.Add(rootNode) //(T item)
		Stunlock.Sequencer.FlowEventBuilder rootNode2 = this.RootNode
		System.Int32 1 = 1
		rootNode2.NodeIndex = local8
		Stunlock.Sequencer.FlowEventBuilder rootNode3 = this.RootNode

		rootNode3.ConvertNodeIndexes(local26, list) //(Int32& nodeIndex, List`1 events)
		Stunlock.Sequencer.FlowEventBuilder rootNode4 = this.RootNode

		rootNode4.Convert()
		System.Int32 2 = 2
		System.Int64 local34 = 0x10000

		..ctor(2, local34) //(Allocator allocator, Int32 chunkSize)

		Stunlock.Sequencer.SequenceBlob sequenceBlob = .ConstructRoot<Stunlock.Sequencer.SequenceBlob>()
		System.Boolean playInFlyMode = this.PlayInFlyMode
		sequenceBlob.PlayInFlyMode = playInFlyMode

		Unity.Entities.BlobBuilderArray`1<Stunlock.Sequencer.NodeMetaData> blobBuilderArray = .Allocate<Stunlock.Sequencer.NodeMetaData>()

		System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> eventsOfType = Stunlock.Sequencer.SequenceBuilder.GetEventsOfType<Stunlock.Sequencer.FlowEventBuilder>(list) //(List`1 sequencerEvents)

		Unity.Entities.BlobBuilderArray`1<Stunlock.Sequencer.FlowEventBlob> blobBuilderArray2 = .Allocate<Stunlock.Sequencer.FlowEventBlob>()
		System.Int32 32 = 32
		System.Int32 _size = eventsOfType._size

		if (local8 < _size)
		    ulong local47 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = eventsOfType._items
		     local49 = _items[]
		    local49. = local8
		    ulong local50 = 0
		      = .
		      = .
		      = .
		      = .

		    System.Int32 hashCode = local47.GetHashCode()
		      = .

		    System.Int32 hashCode2 = local47.GetHashCode()
		      = .
		      = .

		    Stunlock.Sequencer.FlowEventBlob item = .Item
		    item.SpeedParameter = hashCode2
		    item.Conditions.m_Length = local7

		    Stunlock.Sequencer.FlowEventBlob item2 = .Item
		      = .

		    Unity.Entities.BlobBuilderArray`1<Stunlock.Sequencer.ConditionNew> blobBuilderArray3 = .Allocate<Stunlock.Sequencer.ConditionNew>()
		      = .

		    if (local8 < blobBuilderArray3)
		        System.Int64 local60 = local8 * 56

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        Stunlock.Sequencer.ConditionNew item3 = .Item
		        item3.ValueType = local7
		        local8 += 1
		    endif
            
		    local8 += 1
		     += 8
		endif
        

		System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> eventsOfType2 = Stunlock.Sequencer.SequenceBuilder.GetEventsOfType<ProjectM.Sequencer.ParticleEventBuilder>(list) //(List`1 sequencerEvents)

		Unity.Entities.BlobBuilderArray`1<ProjectM.Sequencer.ParticleEvent> blobBuilderArray4 = .Allocate<ProjectM.Sequencer.ParticleEvent>()
		System.Int64 local73 = 32
		System.Int32 _size2 = eventsOfType2._size

		if (local8 >= _size2)
            goto INSN_182E6099B
        endif
		ulong local75 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = eventsOfType2._items
		 local77 = _items2[local73]
		local77. = local8
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
            goto INSN_182E605E3
        endif
		  = .

		System.Boolean boolean2 = local73.TryGetComponent<ProjectM.ParticleSettings>(local8) //(T& component)

		if (boolean2 == False)
            goto INSN_182E605E3
        endif

		if ( == local8)
            goto INSN_182E605D8
        endif
		  = local8.

		INSN_182E605D8:

		if ( == local8)
            goto INSN_182E605E3
        endif
		  = local8.

		INSN_182E605E3:
		  = .
		  = .

		System.Int32 int32 = local77.AddAssetReference()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local87 = 0

		ProjectM.Sequencer.ParticleEvent item4 = .Item
		item4.NodeIndex = constant178
		item4.PositionParameter = int32
		item4.LineRenderers = local87

		ProjectM.Sequencer.ParticleEvent item5 = .Item
		  = .

		Unity.Entities.BlobBuilderArray`1<ProjectM.Sequencer.LineRendererBlob> blobBuilderArray5 = .Allocate<ProjectM.Sequencer.LineRendererBlob>()
		  = .
		  = local73.

		if (local8 >= blobBuilderArray5)
            goto INSN_182E607CD
        endif
		ulong local94 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local73.

		[instruction error - managed method being called is null]

		ProjectM.Sequencer.LineRendererBlob item6 = .Item
		item6.PositionIndex = local73
		local8 += 1
		local8 += 32

		INSN_182E607CD:

		ProjectM.Sequencer.ParticleEvent item7 = .Item
		  = .

		Unity.Entities.BlobBuilderArray`1<ProjectM.Sequencer.VisualEffectBlob> blobBuilderArray6 = .Allocate<ProjectM.Sequencer.VisualEffectBlob>()
		  = .
		  = blobBuilderArray6.
		  = blobBuilderArray6.
		  = blobBuilderArray6.
		  = blobBuilderArray6.
		  = blobBuilderArray6.

		[instruction error - managed method being called is null]

		ProjectM.Sequencer.VisualEffectBlob item8 = .Item
		item8.Parameter = blobBuilderArray6
		item8. = local10
		item8.ParameterName.bytes.offset0016.byte0002 = local10
		item8.ParameterName.bytes.offset0032.byte0002 = local10
		local8 += 1
		local8 += 1
		local73 += 8

		INSN_182E6099B:

		System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> eventsOfType3 = Stunlock.Sequencer.SequenceBuilder.GetEventsOfType<ProjectM.Sequencer.AdditionalMaterialEventBuilder>(list) //(List`1 sequencerEvents)



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceBuilder
	static System.Collections.Generic.List`1<T> GetEventsOfType(System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> sequencerEvents)
		. = 18446744073709551614
		ulong local1 = 0
		  = new ()
		  = local1.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = boolean.
		      = boolean.

		    if ( == 1)
		    endif
            

		    if (boolean != False)

		        if (boolean == False)
                    goto INSN_181941A6C
                endif
		          = boolean.
		    endif
            
		    ulong local7 = 0

		    if (local7 >= MoveNext)
                goto INSN_181941A06
            endif
		    local7 += local7
		    local7 += 1

		    INSN_181941A06:
		      = local7.

		    if (local6 != 0)
                goto INSN_181941A78
            endif
		     += constant28
		    local7 += 312
		    local7 += Enumerator
		    return local1
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181941A6C:

		    INSN_181941A78:


