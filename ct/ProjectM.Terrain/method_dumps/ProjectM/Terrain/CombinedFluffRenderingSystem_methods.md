Type: CombinedFluffRenderingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Int32 CalculateInstancesInOneMesh(System.Int32 meshVertexCount)
		System.Int32 64 = 64

		System.Int32 int32 = UnityEngine.Mathf.Min(0x2710, 64) //(Int32 a, Int32 b)
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void GetUploadCounts(System.Int32& maxUploadBatches, System.Int32& maxUploadInstances)

		Unity.Entities.World world = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world) //(World world)

		if (isEditorWorld == False)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void OnCreate()

		UnityEngine.ComputeShader computeShader = UnityEngine.Resources.Load<UnityEngine.ComputeShader>("CombinedFluffUploadShader") //(String path)
		this._UploadShader = computeShader

		Unity.Entities.World world = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world) //(World world)

		if (isEditorWorld == False)
		else
		endif
        
		ulong local6 = 0

		..ctor(0x10000, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local8 = 0
		this._PayloadNativeArray = local6

		..ctor(1024, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local10 = 0
		this._PayloadAllocationNativeArray = local8

		..ctor(0x80000, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local12 = 0
		this._FluffVisibilityData = local10
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._FreeIndexes = local12
		System.Collections.Generic.List`1<System.ValueTuple`2<Unity.Entities.ArchetypeChunk,Unity.Rendering.RenderMesh>> list = new System.Collections.Generic.List`1<System.ValueTuple`2<Unity.Entities.ArchetypeChunk,Unity.Rendering.RenderMesh>>()

		list..ctor()
		this._CombinedRenderMeshesForUpload = list
		System.Collections.Generic.Dictionary`2<UnityEngine.Mesh,UnityEngine.Mesh> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Mesh,UnityEngine.Mesh>()

		dictionary..ctor()
		this._InstancedMeshToCombinedMesh = dictionary
		System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material> dictionary2 = new System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material>()

		dictionary2..ctor()
		this._InstancedMaterialToCombinedMaterial = dictionary2

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Terrain.FluffInstanceData>()
		UnityEngine.ComputeBuffer computeBuffer = new UnityEngine.ComputeBuffer()

		computeBuffer..ctor(0x10000, int32) //(Int32 count, Int32 stride)
		this._PayloadComputeBuffer = computeBuffer

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Terrain.FluffUploadData>()
		UnityEngine.ComputeBuffer computeBuffer2 = new UnityEngine.ComputeBuffer()
		int32 = int322

		computeBuffer2..ctor(0x10000, int32) //(Int32 count, Int32 stride)
		this._PayloadAllocationComputeBuffer = computeBuffer2
		UnityEngine.ComputeBuffer computeBuffer3 = new UnityEngine.ComputeBuffer()

		computeBuffer3..ctor(0x80000, int32) //(Int32 count, Int32 stride)
		this._FullTransformBuffer = computeBuffer3

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Int32>()
		UnityEngine.ComputeBuffer computeBuffer4 = new UnityEngine.ComputeBuffer()
		int32 = int323

		computeBuffer4..ctor(0x80000, int32) //(Int32 count, Int32 stride)
		this._FullVisibilityComputeBuffer = computeBuffer4
		UnityEngine.ComputeBuffer _FullVisibilityComputeBuffer = this._FullVisibilityComputeBuffer
		System.Int32 fluffVisibilityBuffer = ProjectM.Terrain.CombinedFluffRenderingSystem.FluffVisibilityBuffer

		UnityEngine.Shader.SetGlobalBufferImpl(fluffVisibilityBuffer, _FullVisibilityComputeBuffer) //(Int32 name, ComputeBuffer value)
		UnityEngine.ComputeBuffer _FullTransformBuffer = this._FullTransformBuffer
		System.Int32 fluffTransformBuffer = ProjectM.Terrain.CombinedFluffRenderingSystem.FluffTransformBuffer

		UnityEngine.Shader.SetGlobalBufferImpl(fluffTransformBuffer, _FullTransformBuffer) //(Int32 name, ComputeBuffer value)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldTypeAccessor = constant76
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		UnityEngine.ComputeBuffer _PayloadAllocationComputeBuffer = this._PayloadAllocationComputeBuffer

		_PayloadAllocationComputeBuffer.Dispose()
		UnityEngine.ComputeBuffer _PayloadComputeBuffer = this._PayloadComputeBuffer

		_PayloadComputeBuffer.Dispose()
		UnityEngine.ComputeBuffer _FullTransformBuffer = this._FullTransformBuffer

		_FullTransformBuffer.Dispose()
		UnityEngine.ComputeBuffer _FullVisibilityComputeBuffer = this._FullVisibilityComputeBuffer

		_FullVisibilityComputeBuffer.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local4 = 0
		System.Int32 88 = 88
		System.Int32 88 = 88
		ulong local7 = 0
		System.Int32 80 = 80
		ulong local11 = 0
		ulong local12 = 0

		Unity.Entities.World world = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world) //(World world)
		System.Int64 local18 = 128
		Unity.Collections.NativeQueue`1<System.Int32> _FreeIndexes = this._FreeIndexes

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local24 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local28 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0>(local24, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local34 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (constant83 != 0)
            goto INSN_1832DD3B8
        endif

		if (local34 == 0)
            goto INSN_1832DC000
        endif
		System.UInt32 local36 = local34 - 1

		INSN_1832DC000:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		.RemoveComponent<ProjectM.Terrain.BatchedFluffUploaded>()

		ProjectM.WorldTypeSingleton singleton = .GetSingleton()

		if (singleton != 8)
            goto INSN_1832DC412
        endif

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local46 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1832DC0D1
        endif
		 += 8

		INSN_1832DC0D1:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant105 != 0)
            goto INSN_1832DD3C3
        endif

		if (local36 == 0)
            goto INSN_1832DC166
        endif
		System.UInt32 local52 = local36 - 1
		local36 = local52
		if ( == 464) local36 = local52

		INSN_1832DC166:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BatchedFluffUploaded' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ReuploadBatchedFluffEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local64 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.RemoveComponent(<>OnUpdate_LambdaJob0_entityQuery, local64) //(EntityQuery entityQuery, ComponentTypes types)

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local71 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_1832DC326
        endif
		 += 8

		INSN_1832DC326:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant133 != 0)
            goto INSN_1832DD3CE
        endif

		if (local36 == 0)
            goto INSN_1832DC3C3
        endif
		System.UInt32 local77 = local36 - 1
		local36 = local77
		if ( == 677) local36 = local77

		INSN_1832DC3C3:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		.RemoveComponent<ProjectM.Terrain.BatchedFluffUploaded>(local64) //(EntityQuery entityQuery)

		INSN_1832DC412:

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_1832DD25A
        endif

		[instruction error - managed method being called is null]
		ulong local86 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local89 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_1832DC4C2
        endif
		 += 8

		INSN_1832DC4C2:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3>(local86, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local86) //(IntPtr markerPtr)

		if (constant153 != 0)
            goto INSN_1832DD3D9
        endif

		if (local36 == 0)
            goto INSN_1832DC55F
        endif
		System.UInt32 local95 = local36 - 1
		local36 = local95
		if ( == 886) local36 = local95

		INSN_1832DC55F:

		.WriteToDisplayClass()

		System.Int32 count = .Count
		count -= s_RunWithoutJobSystemDelegateFieldNoBurst4
		count += 8192

		Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()
		System.Int32 local100 = entityTypeHandle.m_Length

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedCombinedFluffTag> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.BatchedCombinedFluffTag>()

		..ctor()
		ulong local105 = 0
		System.Int32 3 = 3

		..ctor()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArray(3) //(Allocator allocator)
		ulong local109 = 0

		if (local109 < )

		    System.Int32 length = .Length

		    System.Int32 count2 = .Count
		    count2 += length

		    System.Int32 length2 = .Length
		    length = length2

		    System.Int32 count3 = .Count
		    count3 += length

		    .Add()

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .GetNativeArray()

		    .AddRange()
		    local109 += 1
		endwhile
        
		goto INSN_1832DC78D
        
		local36 += 1
		local36 += 1
		else
		local36 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local105 != 0)
        goto INSN_1832DD3E4
    endif

		if (local36 == 0)
        goto INSN_1832DC7FD
    endif
		System.UInt32 local124 = local36 - 1
		if ( == 0x4BF) local36 = local124

		INSN_1832DC7FD:

		System.Int32 length3 = .Length
		ulong local128 = 0

		..ctor()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTransform> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffTransform>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.RenderBounds> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Rendering.RenderBounds>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedRenderingData> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Terrain.BatchedRenderingData>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffBatchData>()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local148 = 0

		System.Boolean jobCompilerEnabled5 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled5 == False)
        goto INSN_1832DC990
    endif
		 += 8

		INSN_1832DC990:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads>()
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local128 != 0)
        goto INSN_1832DD3EF
    endif

		if (local36 == 0)
        goto INSN_1832DCA26
    endif
		System.UInt32 local154 = local36 - 1
		local36 = local154
		if ( == 0x606) local36 = local154

		INSN_1832DCA26:

		.WriteToDisplayClass(local105) //(<>c__DisplayClass34_1& displayClass)

		.Clear()

		System.Int32 length4 = .Length

		if (length4 <= 0)
        goto INSN_1832DCE72
    endif

		T item = .Item
		  = .

		System.Boolean boolean = .Has<ProjectM.Terrain.BatchedCombinedFluffTag>()

		if (boolean != False)
        goto INSN_1832DCE52
    endif

		T item2 = .Item
		  = .
		System.Int32 local164 = entityTypeHandle.m_Length

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .GetNativeArray()
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		System.Int32 subMesh = sharedComponentData.subMesh
		System.Int32 subMesh2 = sharedComponentData.subMesh

		System.Boolean boolean2 = .TryGetValue()

		if (boolean2 != False)
        goto INSN_1832DCC5B
    endif

		System.Int32 vertexCount = local169.vertexCount
		System.Int64 local176 = 0x2710
		System.Int32 64 = 64

		System.Int32 int32 = UnityEngine.Mathf.Min(local176, 64) //(Int32 a, Int32 b)

		ProjectM.Terrain.CombinedFluffRenderingSystem.CombineMesh()
		throw new System.NullReferenceException()

		INSN_1832DCC5B:

		System.Boolean boolean3 = local169.TryGetValue(local4, local4) //(TKey key, TValue& value)

		if (boolean3 != False)
        goto INSN_1832DCD14
    endif
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(local4) //(Material source)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void CombineMesh(UnityEngine.Mesh mesh, System.Int32 count, UnityEngine.Mesh& combinedMesh)

		UnityEngine.Vector3[] vertices = mesh.vertices

		UnityEngine.Vector3[] normals = mesh.normals

		UnityEngine.Vector4[] tangents = mesh.tangents

		UnityEngine.Vector2[] uv = mesh.uv

		System.Int32[] triangles = mesh.triangles
		System.Int32 length = vertices.Length
		System.Int32 local14 = length * count
		UnityEngine.Vector3[] local15 = new UnityEngine.Vector3[local14]
		UnityEngine.Vector3[] local16 = new UnityEngine.Vector3[local14]
		UnityEngine.Vector4[] local17 = new UnityEngine.Vector4[local14]
		UnityEngine.Vector2[] local18 = new UnityEngine.Vector2[local14]
		UnityEngine.Vector2[] local19 = new UnityEngine.Vector2[local14]
		System.Int32 length2 = triangles.Length
		System.Int32[] local21 = new System.Int32[length2]
		ulong local22 = 0

		if (constant18 > 0)
		    System.Int32 length3 = vertices.Length
		    System.Int32 local24 = length3 * local22
		    ulong local25 = 0
		    System.Int32 length4 = vertices.Length

		    if (local25 < length4)
		        System.Int32 0 = 0
		        System.Int32 0 = 0
		        local15[1] = vertices
		        local16[1] = normals
		        System.Int32 2 = 2
		         += 2
		        normals += normals
		        local17.x = 
		        UnityEngine.Vector2 vector2 = uv[local25]
		        local18[0] = vector2
		        local18[0] = 
		        local25 += 1
		        local19[0] = 
		        local19[0] = 0
		    endif
            
		    System.Int32 length5 = triangles.Length
		    ulong local29 = 0

		    while (local29 < triangles.Length)
		        System.Int32 0 = 0
		        System.Int32 int32 = triangles[local29]
		        int32 += local24
		        local29 += 1
		        local21[0] = int32
		    endwhile
            
		    local22 += 1
		endif
        
		UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		mesh..ctor()

		.vertices = local15

		.normals = local16

		.tangents = local17

		.uv = local18

		.uv2 = local19

		.triangles = local21

		System.String name = .name

		System.Int32 instanceID = .GetInstanceID()

		System.String string = System.String.Format("Combined_{0}_{1}", name, instanceID) //(String format, Object arg0, Object arg1)

		mesh.name = string
		System.Int64 local47 = 1

		mesh.UploadMeshData(local47) //(Boolean markNoLongerReadable)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_PayloadBuffer") //(String name)
		ProjectM.Terrain.CombinedFluffRenderingSystem.PayloadBuffer = int32

		System.Int32 int322 = UnityEngine.Shader.PropertyToID("_PayloadAllocationBuffer") //(String name)
		ProjectM.Terrain.CombinedFluffRenderingSystem.PayloadAllocationBuffer = int322

		System.Int32 int323 = UnityEngine.Shader.PropertyToID("_FluffTransformBuffer") //(String name)
		ProjectM.Terrain.CombinedFluffRenderingSystem.FluffTransformBuffer = int323

		System.Int32 int324 = UnityEngine.Shader.PropertyToID("_FluffVisibilityBuffer") //(String name)
		ProjectM.Terrain.CombinedFluffRenderingSystem.FluffVisibilityBuffer = int324
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		System.Int64 local9 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.FluffRenderer>()
		local10[0] = componentType2
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant54
		this._RemoveQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local19 = 0
		ulong local20 = 0
		ulong local21 = 0
		System.Int32 constant65 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant65' (constant value of type System.UInt16)}, local19, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local23 = 1
		Unity.Entities.EntityQueryDesc[] local24 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local24[0] = entityQueryDesc2
		System.Int64 local27 = 3
		Unity.Entities.ComponentType[] local28 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ReuploadBatchedFluffEvent>()
		local28[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local28[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local28[2] = componentType5
		entityQueryDesc2.All = local28

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant87
		this._ReUploadQuery = constant88
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local35 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local35, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local39 = 0
		ulong local40 = 0
		System.Int32 constant98 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant98' (constant value of type System.UInt16)}, local39, local40) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local42 = 1
		Unity.Entities.EntityQueryDesc[] local43 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local43[0] = entityQueryDesc3
		System.Int64 local46 = 3
		Unity.Entities.ComponentType[] local47 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.DisableRendering>()
		local47[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local47[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local47[2] = componentType8
		entityQueryDesc3.All = local47

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant120
		this._DisabledQuery = constant121
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local54 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local54, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local58 = 0
		ulong local59 = 0
		System.Int32 constant131 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant131' (constant value of type System.UInt16)}, local58, local59) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery = ProjectM.Terrain.CombinedFluffRenderingSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob3_From()
		this.<>OnUpdate_LambdaJob3_entityQuery = constant133
		this._AddQuery = constant134
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local65 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local65, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local69 = 0
		ulong local70 = 0
		System.Int32 constant144 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant144' (constant value of type System.UInt16)}, local69, local70) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local74 = 0

		jobRunWithoutJobSystemDelegate..ctor(local74, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local78 = 0
		ulong local79 = 0
		System.Int32 constant154 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetDataOnUploads", {'constant154' (constant value of type System.UInt16)}, local78, local79) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetDataOnUploads_profilerMarker = intPtr5

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Terrain.CombinedFluffRenderingSystem.<>GetEntityQuery_ForUpdateVisibility_From()
		this.<>UpdateVisibility_entityQuery = constant156
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local85 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local85, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local89 = 0
		ulong local90 = 0
		System.Int32 constant166 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateVisibility", {'constant166' (constant value of type System.UInt16)}, local89, local90) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateVisibility_profilerMarker = intPtr6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.FluffRenderer>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ReuploadBatchedFluffEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.DisableRendering>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.RenderMesh>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.DisableRendering>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffUploaded>()
		local8[1] = componentType5
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateVisibility_From(Unity.Entities.ComponentSystemBase componentSystem)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedFluffUploaded>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffVisibilities>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffBatchData>()
		local5[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BatchedRenderingData>()
		local5[3] = componentType4
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffBatchData>()
		local12[0] = componentType5

		.SetChangedVersionFilter(local12) //(ComponentType[] componentType)
		componentSystem. = local11
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000031C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000325$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_0000032E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_00000337$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_SetDataOnUploads_RunWithoutJobSystem_0000033F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateVisibility_RunWithoutJobSystem_00000346$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


