Type: SerializePersistentChunksJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/SerializePersistentChunksJob
	System.Void Execute()
		ulong local1 = 0
		  = this.
		 += constant28

		if (constant28 < "We should not have reached here. Type: {0}, Category: {1}")

		    T item = .Item

		    System.Int32 value = .Value
		    ProjectM.DynamicNetBufferData netBufferData = this.NetBufferData

		    ..ctor()

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        .Clear()
		    else
		        System.Int32 16 = 16
		        System.Int32 2 = 2

		        ..ctor(16, 2) //(Int32 initialCapacity, Allocator allocator)
		        this.ComponentsInArchetypeReused = netBufferData
		    endif
            

		    System.Boolean isCreated2 = .IsCreated

		    if (isCreated2 == False)
                goto INSN_181BEBC92
            endif

		    .Clear()

		    INSN_181BEBC92:
		    System.Int32 16 = 16
		    System.Int32 2 = 2

		    ..ctor(16, 2) //(Int32 initialCapacity, Allocator allocator)
		    this.PersistentComponentsInArchetype = netBufferData

		    UnsafeChunkUtility.GetComponentsInArchetype()
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_181BEBD40
            endif

		    Unity.Entities.ComponentType item2 = .Item
		    System.Int32 local14 = item2.TypeIndex

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_181BEBD2B
            endif

		    .RemoveAt(local11) //(Int32 index)

		    INSN_181BEBD2B:
		    local11 += 1

		    System.Int32 length2 = .Length

		    INSN_181BEBD40:

		    System.Int32 length3 = .Length

		    [instruction error - managed method being called is null]
		    ulong local19 = 0

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_181BEBF1F
            endif

		    Unity.Entities.ComponentType item3 = .Item
		    System.Int32 local23 = item3.TypeIndex

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local23) //(Int32 typeIndex)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (typeInfo != 0)
                goto INSN_181BEBEDC
            endif

		    System.Int32 indexInTypeArray = UnsafeChunkUtility.GetIndexInTypeArray()
		    System.Int32 typeSize = typeInfo.TypeSize
		    Unity.Entities.TypeManager/TypeCategory category = typeInfo.Category

		    if (category == 1)
                goto INSN_181BEBEB7
            endif

		    if (category == 0)
                goto INSN_181BEBEAD
            endif

		    if (category == 2)
                goto INSN_181BEBEA3
            endif

		    System.String string = System.String.Format("We should not have reached here. Type: {0}, Category: {1}", item3, item3) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_181BEBEA3:

		    INSN_181BEBEAD:

		    INSN_181BEBEB7:

		    .Add()

		    INSN_181BEBEDC:

		    [instruction error - managed method being called is null]

		    if (string == 0)
                goto INSN_181BEBF04
            endif

		    .Add()

		    INSN_181BEBF04:
		    local19 += 1

		    System.Int32 length5 = .Length

		    INSN_181BEBF1F:

		    category.OptimizeArchetypeComponents(local1) //(NetBufferOut& netBuffer)

		    [instruction error - managed method being called is null]

		    if ( >= length5)
                goto INSN_181BEC202
            endif

		    T item4 = .Item
		      = .

		    System.Int32 count = .Count

		    [instruction error - managed method being called is null]
		      = category.

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		    System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<Unity.Entities.Entity>(local1) //(NativeArray`1 nativeArray)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		    System.Int32 local48 = int32 * count

		    .WriteBytes(unsafeReadOnlyPtr, local48) //(Void* data, Int32 bytesToWrite)
		    ulong local50 = 0

		    System.Int32 length6 = .Length

		    if (length6 <= 0)
                goto INSN_181BEC1E7
            endif

		    T item5 = .Item
		      = .

		    if (constant32 == 0)
                goto INSN_181BEC112
            endif

		    if (constant32 == 1)
                goto INSN_181BEC0E6
            endif

		    if (constant32 != 2)
                goto INSN_181BEC1A4
            endif

		    System.Int32 sharedComponentIndex = UnsafeChunkUtility.GetSharedComponentIndex()

		    .Enqueue()

		    INSN_181BEC0E6:

		    System.Void* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype()

		    .WriteBytes()

		    INSN_181BEC112:

		    SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		    ulong local62 = 0

		    if (count <= 0)
                goto INSN_181BEC1A4
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    .WriteBytes()
		    local62 += 1

		    INSN_181BEC1A4:
		      = untypedBufferAccessor.
		    local50 += 1

		    System.Int32 length7 = .Length

		    INSN_181BEC1E7:
		     += 1

		    INSN_181BEC202:
		      = untypedBufferAccessor.
		    unsafeReadOnlyPtr. = constant115

		    .set_Value()
		     += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/SerializePersistentChunksJob
	System.Void OptimizeArchetypeComponents(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformIndex>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GuaranteedStaticTransform>()

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.CompositeScale>()

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Parent>()
		ulong local10 = 0

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.ComponentType item = .Item

		    if (item != componentType4)

		        Unity.Entities.ComponentType item2 = .Item

		        if (item2 != componentType7)
                    goto INSN_181BEC41F
                endif
		    endif
            

		    INSN_181BEC41F:
		    local10 += 1

		    System.Int32 length2 = .Length
		endif
        

		if (local2 == 0)
            goto INSN_181BEC4B4
        endif
		 += 192

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181BEC4B4
        endif

		T item3 = .Item
		  = .

		if (item3 != componentType3)
            goto INSN_181BEC49F
        endif

		.RemoveAt(local10) //(Int32 index)
		System.Int64 local19 = 1

		INSN_181BEC49F:
		local10 += 1

		System.Int32 length4 = .Length

		INSN_181BEC4B4:

		netBuffer.Write(local19) //(Boolean value)
		ulong local23 = 0

		netBuffer.Write(local23) //(Boolean value)
		return


