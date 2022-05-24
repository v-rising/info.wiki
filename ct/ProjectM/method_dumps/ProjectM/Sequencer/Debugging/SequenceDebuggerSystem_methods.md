Type: SequenceDebuggerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Sequencer.Debugging.DebugSequencesSingleton>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void OnStopRunning()
		ulong local1 = 0
		System.Int32 5 = 5
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SequencerStateMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SequencerParameterMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local2[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SequencerStateHistory' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local2[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'SequencerBlackboardHistory' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local2[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'SequencerDebugHistoryInfo' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local2[4] = componentType5

		[instruction error - managed method being called is null]

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    System.Int32 int32 = .CalculateEntityCount()

		    System.String string = System.String.Format("Cleanup! {0}", local29) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerStateMetadata>()

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerParameterMetadata>()

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerStateHistory>()

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>()

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo>()
		    ulong local40 = 0

		    ..ctor(componentType6, componentType7, componentType8, componentType9, componentType10) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d, ComponentType e)

		    .RemoveComponent()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 120 = 120
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant12 == 0)

		    if (local15 != 0)
		        System.UInt32 local17 = local15 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    System.Int32 120 = 120

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant25 != 0)
                goto INSN_183658A83
            endif
		    return
		endif
        

		INSN_183658A83:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void AddStatesRecursive(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateMetadata> stateMetadatas, Stunlock.Sequencer.SequenceBlob& sequenceBlob, System.Int32 nodeIndex, System.Int32 indentation)

		Stunlock.Sequencer.NodeMetaData item = .Item

		System.String string = item.ToString()
		local11 = item

		if (local11 != 0)

		    if (local11 == 5)

		        ProjectM.Sequencer.ParticleEvent item2 = local11.Item

		        Stunlock.Sequencer.SequenceAssetReferences componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>(entityManager, entity) //(EntityManager manager, Entity entity)
		        System.Int32 prefabAssetIndex = item2.PrefabAssetIndex
		        System.Collections.Generic.List`1<UnityEngine.Object> objects = componentData.Objects
		        ulong local16 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = objects._items
		        T t = _items[prefabAssetIndex]

		        System.String name = t.name

		        System.String string2 = name.ToString()
		        local23 = name

		        System.String string3 = System.String.Concat(string2, " (", "Null", "))") //(String str0, String str1, String str2, String str3)
		    else

		        Stunlock.Sequencer.NodeMetaData item3 = local11.Item
		        System.Int32 index = item3.Index

		        Stunlock.Sequencer.FlowEventBlob item4 = local11.Item

		        System.String string4 = item4.ToString()
		        local29 = item4
		        System.UInt16 childCount = item4.ChildCount

		        System.String string5 = System.String.Format()
		    else
		    endif
            

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString128.

		    System.Int32 int32 = stateMetadatas.Add()

		    if ( != 0)
                goto INSN_1836582EB
            endif

		    Stunlock.Sequencer.NodeMetaData item5 = stateMetadatas.Item
		    System.Int32 index2 = item5.Index

		    Stunlock.Sequencer.FlowEventBlob item6 = stateMetadatas.Item
		    ulong local47 = 0
		     += 1

		    if (local47 >= item6.ChildCount)
                goto INSN_1836582EB
            endif
		    System.UInt16 childStartIndex = item6.ChildStartIndex
		    childStartIndex += local47

		    local47.AddStatesRecursive()
		    System.UInt16 childCount2 = item6.ChildCount
		    local47 += 1

		    INSN_1836582EB:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceAsset& sequenceAsset, Stunlock.Sequencer.SequenceInput& sequenceInput)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerStateMetadata>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerParameterMetadata>()

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerStateHistory>()

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>()
		ulong local11 = 0

		local11..ctor(componentType, componentType2, componentType3, componentType4) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d)

		local11.AddComponents()

		Stunlock.Sequencer.SequenceBlob value = local11.Value
		ulong local14 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateMetadata> buffer = .GetBuffer<ProjectM.Sequencer.Debugging.SequencerStateMetadata>(local14) //(Entity entity)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ulong local19 = 0

		this.AddStatesRecursive()

		Stunlock.Sequencer.SequenceInputBlob value2 = this.Value
		ulong local22 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerParameterMetadata> buffer2 = .GetBuffer<ProjectM.Sequencer.Debugging.SequencerParameterMetadata>(local22) //(Entity entity)

		if ( > local19)

		    Stunlock.Sequencer.SequenceInputElement item = value2.Item
		      = item.
		      = item.
		      = item.

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString128.

		    System.Int32 int32 = value2.Add(local19) //(T elem)
		    local19 += 1
		endif
        
		ulong local36 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer3 = .GetBuffer<Stunlock.Sequencer.BlackboardElement>(local36) //(Entity entity)

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Sequencer.Debugging.SequencerStateData>()

		System.Int32 length = .Length
		System.Int32 local42 = length * int322

		System.Int32 length2 = .Length

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean = this.AddComponentData<ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo>()
		ulong local47 = 0

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateHistory> buffer4 = .GetBuffer<ProjectM.Sequencer.Debugging.SequencerStateHistory>(local47) //(Entity entity)
		System.Int64 local50 = local42 * 300

		.ResizeUninitialized(local50) //(Int32 length)
		ulong local52 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory> buffer5 = .GetBuffer<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>(local52) //(Entity entity)
		System.Int64 local55 = local42 * 300

		.ResizeUninitialized(local55) //(Int32 length)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void <OnUpdate>b__3_1(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Stunlock.Sequencer.SequenceAsset& sequenceAsset, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateHistory>& historyBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>& blackboardHistoryBuffer, ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo& historyInfo)
		ulong local9 = 0
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer = .GetBuffer<Stunlock.Sequencer.BlackboardElement>(local10) //(Entity entity)

		..ctor()

		Stunlock.Sequencer.SequenceBlob value = sequenceAsset.Value
		System.Int32 1 = 1
		System.Int32 2 = 2
		System.Int32 m_Length = value.EventMetaData.m_Length

		sequenceAsset..ctor(m_Length, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		Stunlock.Sequencer.SequenceBlob value2 = sequenceAsset.Value

		if ( > local9)

		    T item = sequenceAsset.Item
		      = .

		    System.Single scaledDuration = sequenceAsset.GetScaledDuration()
		    local9 += 1
		    local9.m_value = constant18
		    local9. = sequenceAsset
		    local9 += 20

		    Stunlock.Sequencer.SequenceBlob value3 = sequenceAsset.Value
		endif
        
		  = sequenceAsset.

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Sequencer.Debugging.SequencerStateData>()

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		System.UInt64 local29 = (System.UInt64) local9 / 300
		local29 += local29
		System.Int64 local30 = local29 * 300
		local9 -= local30
		ulong local31 = 0
		local9 += elementPointer

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		  = sequenceAsset.

		System.Int32 length = local9.Length
		System.Boolean local33 = unsafePtr == length

		Unity.Assertions.Assert.IsTrue(local33) //(Boolean condition)
		  = sequenceAsset.

		System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		System.Byte* elementPointer3 = Unity.Entities.BufferHeader.GetElementPointer()
		  = sequenceAsset.
		System.UInt64 local40 = (System.UInt64) local9 / 300
		local40 += local40
		System.Int64 local41 = local40 * 300
		local9 -= local41
		System.Int32 local42 = local9 * local31
		local42 += elementPointer3

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.Debugging.SequenceDebuggerSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant10 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant9

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant10' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Sequencer.Debugging.SequenceDebuggerSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant13
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant19 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant19' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceInput>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.SequenceInstance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.SequenceAsset>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.Debugging.SequencerStateHistory>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()


