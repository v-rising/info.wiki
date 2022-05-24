Type: DetachSystemBase


	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.AttachParentIdSystem existingSystem = world.GetExistingSystem<ProjectM.AttachParentIdSystem>()
		this._AttachParentIdSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant12 == 0)

		    if (local13 != 0)
		        System.UInt32 local15 = local13 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local17 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DetachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DetachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(local17, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local13 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local17) //(IntPtr markerPtr)

		    if (constant23 != 0)
                goto INSN_1849CEE4E
            endif

		    if (local13 == 0)
                goto INSN_1849CED9A
            endif
		    System.UInt32 local24 = local13 - 1

		    INSN_1849CED9A:
		    ulong local25 = 0

		    System.Boolean isEmpty = local24.IsEmpty

		    if (isEmpty != False)
                goto INSN_1849CEE27
            endif
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray(local25) //(Allocator allocator)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .RemoveComponent<ProjectM.AttachParentId>()
		    throw new System.MissingMethodException()

		    if (constant34 != 0)
                goto INSN_1849CEE59
            endif

		    INSN_1849CEE27:
		    return
		endif
        

		INSN_1849CEE4E:

		INSN_1849CEE59:



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	static System.Boolean TryFindIndex(Unity.Collections.NativeArray`1<ProjectM.AttachedBuffer> linkedEntities, Unity.Entities.Entity entity, System.Int32& index)
		System.Int32 m_Length = linkedEntities.m_Length
		ulong local4 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (m_Length != 0)
                goto INSN_1849CEEF5
            endif
		    local4 += 1
		    local4 += 1
		     += 12
		endif
        
		ulong local6 = 0
		return local6

		INSN_1849CEEF5:
		index.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, ProjectM.Attached& attached)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>(local8) //(Entity entity)

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    if ( > 0)
		          = .

		        [instruction error - managed method being called is null]

		        if (nativeArray != 0)
                    goto INSN_1849CF118
                endif
		        local4 += 1
		    endif
            

		    System.String string = System.String.Format("Tried to detach {0} but couldn't find it in the attached parent's AttachedBuffer", nativeArray) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1849CF118:

		    string.RemoveAt(local4) //(Int32 index)

		    System.Boolean isEmpty = string.IsEmpty

		    if (isEmpty == False)
                goto INSN_1849CF25A
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.AttachParentId componentData = this.GetComponentData<ProjectM.AttachParentId>()
		    ProjectM.AttachParentIdSystem _AttachParentIdSystem = this._AttachParentIdSystem
		    System.Int32 local23 = componentData.Index

		    _AttachParentIdSystem.ReturnId(local23) //(Int32 index)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AttachedBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'AttachParentId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    ulong local34 = 0

		    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		    .RemoveComponent()
		endif
        

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.AttachedDepth>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_1849CF2DD
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Attached' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		System.Boolean boolean3 = typeFromHandle3.RemoveComponent(entity, componentType3) //(Entity entity, ComponentType componentType)

		INSN_1849CF2DD:

		Unity.Entities.EntityManager entityManager7 = typeFromHandle3.EntityManager

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Attached' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'AttachedDepth' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		ulong local57 = 0

		..ctor(componentType4, componentType5) //(ComponentType a, ComponentType b)

		.RemoveComponent()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void <OnUpdate>b__3_1(ProjectM.AttachParentId& attachParentId)
		ProjectM.AttachParentIdSystem _AttachParentIdSystem = this._AttachParentIdSystem

		_AttachParentIdSystem.ReturnId()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Attached>()
		local5[0] = componentType
		entityQueryDesc.All = local5
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Attach>()
		local7[0] = componentType2
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant37 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant36

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local13[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AttachParentId>()
		local16[0] = componentType3
		entityQueryDesc2.All = local16
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AttachedBuffer>()
		local18[0] = componentType4
		entityQueryDesc2.None = local18

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant66
		this._ReturnIdQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DetachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 constant73 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant73' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Attached>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Attach>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetachSystemBase
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AttachParentId>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AttachedBuffer>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()


