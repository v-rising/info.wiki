Type: DeserializeStaticTransformSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.EndDeserializeBarrier existingSystem = world.GetExistingSystem<ProjectM.EndDeserializeBarrier>()
		this._EndDeserializeBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.UpdateTilePositionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.UpdateTilePositionSystem>()
		this._UpdateLastTilePositionSystem = existingSystem3
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkLoadedEvent>()
		local10[0] = componentType

		[instruction error - managed method being called is null]
		this._LoadChunkEventQuery = constant35
		Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformCompatible>()
		local14[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local14[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local14[2] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileBounds>()
		local14[3] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local14[4] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local14[5] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local14[6] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForSync>()
		local14[7] = componentType9
		System.Int32 10 = 10

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(10, local14) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180F986F4
            endif
		endif
        
		local13[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._ModifiedQuery = constant64

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'StaticTransformCompatible' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		.SetChangedVersionFilter(componentType10) //(ComponentType componentType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local3 = 0

		base.CompleteDependency()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		ProjectM.EndDeserializeBarrier _EndDeserializeBarrier = this._EndDeserializeBarrier

		[instruction error - managed method being called is null]

		ProjectM.StaticTransformIndexLookup staticTransformIndexLookup = ProjectM.StaticTransformIndexLookup.Create()
		Unity.Entities.BufferFromEntity`1<ProjectM.StaticTransformElement> transformLookupFromChunk = staticTransformIndexLookup.TransformLookupFromChunk
		  = staticTransformIndexLookup.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.NonUniformScale> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.NonUniformScale>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Rotation>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticTransformCompatible> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.StaticTransformCompatible>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.NonUniformScale> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.NonUniformScale>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledWaitingForTransform> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.DisabledWaitingForTransform>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledDueToNoPlayersInRange> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.DisabledDueToNoPlayersInRange>()
		Unity.Entities.EntityQuery _ModifiedQuery = this._ModifiedQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Shared.Systems.DeserializeStaticTransformSystem/UpdateTransformsJob>()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkLoadedEvent> nativeArray = .ToComponentDataArray<ProjectM.Terrain.TerrainChunkLoadedEvent>()

		    if (local3 < )
		        ulong local53 = 0
		        System.Int32 0 = 0

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = .HasComponent<ProjectM.StaticTransformElement>()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.StaticTransformElement> buffer = .GetBuffer<ProjectM.StaticTransformElement>()

		            Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		            .ScheduleTimeInitialize()

		            base.CompleteDependency()
		            Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		            ulong local69 = 0

		            System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		            if (jobCompilerEnabled != False)
		                 += 8
		            endif
                    
		            Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		            Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		            Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		            local3 += 1

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		            if (<>OnUpdate_LambdaJob0_entityQuery != 0)
                        goto INSN_180F98E89
                    endif

		            if (local3 == 0)
                        goto INSN_180F98D88
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_180F98D88:

		            .WriteToDisplayClass()
		            local3 += 1
		        endif
                

		        UnityEngine.Debug.LogError("Terrain Chunk didn't have a StaticTransformElement buffer?") //(Object message)
		        local3 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (_ModifiedQuery != 0)
                goto INSN_180F98E94
            endif
		endif
        
		ProjectM.UpdateTilePositionSystem _UpdateLastTilePositionSystem = this._UpdateLastTilePositionSystem

		Unity.Jobs.JobHandle dependency = .Dependency
		Unity.Jobs.JobHandle _ReaderHandle = _UpdateLastTilePositionSystem._ReaderHandle

		[instruction error - managed method being called is null]
		_UpdateLastTilePositionSystem._ReaderHandle = constant111
		return
		throw new System.NullReferenceException()

		INSN_180F98E89:

		INSN_180F98E94:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Shared.Systems.DeserializeStaticTransformSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformCompatible>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 10

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001BF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


