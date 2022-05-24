Type: PlayerMapZonesDiscoverySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local1[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant19

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._SpatialLookup = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PostUpdateBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._UpdateBarrier = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local5 = 0
		System.Int32 104 = 104
		System.Int32 104 = 104
		ProjectM.PostUpdateBarrier _UpdateBarrier = this._UpdateBarrier

		[instruction error - managed method being called is null]
		ProjectM.Tiles.TileModelSpatialLookupMap _SpatialLookup = this._SpatialLookup

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_SpatialLookup) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		Unity.Entities.LookupCache m_Cache = lookupParamsAndComplete.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		Unity.Entities.LookupCache m_Cache2 = lookupParamsAndComplete.DestroyType.m_Cache

		System.Int32 int32 = .CalculateEntityCount()
		System.Int32 4 = 4

		.UpdateEntityRange(int32, 4) //(Int32 totalEntityCount, Int32 entitiesToProcessEachFrame)
		ProjectM.EntityRange _EntityRange = this._EntityRange
		System.Boolean _WrapThisFrame = this._EntityRange._WrapThisFrame

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.User>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Translation>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArrayAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ProgressionMapper>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local52 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant54 != 0)
            goto INSN_1825B4566
        endif

		.WriteToDisplayClass()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_1825B4566:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	static System.Void DiscoverZoneAtPosition(Unity.Entities.EntityManager entityManager, ProjectM.Tiles.SpatialLookupParams spatialLookupMap, EntityCommandBufferSafe commandBuffer, System.Boolean showDiscoveredAnnouncement, Unity.Entities.Entity userEntity, ProjectM.Network.User user, Unity.Mathematics.float2 userPosition, Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredZones, System.Boolean forceDiscover)
		ulong local9 = 0

		System.Boolean boolean = ProjectM.PlayerMapZonesDiscoverySystem.TryGetMapZoneForWorldPos()

		if (boolean != False)
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.

		    ProjectM.PlayerMapZonesDiscoverySystem.DiscoverZone()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	static System.Void DiscoverZone(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, ProjectM.Terrain.MapZoneId mapZoneId, ProjectM.Terrain.MapZoneType mapZoneType, Unity.Entities.Entity mapZoneEntity, System.Boolean showDiscoveredAnnouncement, Unity.Entities.Entity userEntity, ProjectM.Network.User user, Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredZones, System.Boolean forceDiscover)
		ulong local10 = 0

		if (mapZoneType <= constant20)
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .
		        System.Byte zoneIndex = mapZoneId.ZoneIndex

		        [instruction error - managed method being called is null]

		        if (zoneIndex != constant27)
                    goto INSN_1825B3ED7
                endif
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    System.Byte zoneIndex2 = mapZoneId.ZoneIndex

		    System.Int32 int32 = .Add()

		    ProjectM.Network.DiscoveredMapZoneElement componentData = .GetComponentData<ProjectM.CurrentMapZone>()
		      = componentData.

		    System.Boolean boolean = .HasComponent<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()

		    if (boolean == False)
                goto INSN_1825B3E72
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement> buffer = .GetBuffer<ProjectM.Terrain.MapZonePolygonVertexElement>()

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_1825B3A36
            endif

		    ProjectM.Terrain.MapZonePolygonVertexElement item2 = .Item

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1825B399A
            endif

		    if (constant46 <= item2)
                goto INSN_1825B399E
            endif

		    INSN_1825B399A:

		    INSN_1825B399E:

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1825B39C0
            endif

		    if (constant48 <= constant49)
                goto INSN_1825B39C4
            endif

		    INSN_1825B39C0:

		    INSN_1825B39C4:

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1825B39EE
            endif

		    if (item2 <= constant51)
                goto INSN_1825B39F2
            endif

		    INSN_1825B39EE:

		    INSN_1825B39F2:

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1825B3A0B
            endif

		    if (constant49 <= constant53)
                goto INSN_1825B3A0E
            endif

		    INSN_1825B3A0B:

		    INSN_1825B3A0E:
		    local11 += 1

		    System.Int32 length4 = .Length

		    INSN_1825B3A36:

		    ProjectM.Terrain.MapZonePolygonVertexElement componentData2 = .GetComponentData<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		    System.Int64 local43 = 256

		    Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZonePackedRevealElement> buffer2 = .GetBuffer<ProjectM.UserMapZonePackedRevealElement>()

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse()

		    Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer2 = .Reinterpret<Unity.Mathematics.float2>()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		    if (local11 >= local43)
                goto INSN_1825B3E1B
            endif

		    if (local11 >= local43)
                goto INSN_1825B3DFF
            endif
		    local11 += local11

		    Unity.Mathematics.float4 float43 = Unity.Mathematics.math.mul()

		    System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		    if (isInPolygon == False)
                goto INSN_1825B3DE8
            endif
		    System.Int32 7 = 7

		    INSN_1825B3DE8:
		    local11 += 1
		    local11 += 256

		    INSN_1825B3DFF:
		    local11 += 1

		    INSN_1825B3E1B:

		    INSN_1825B3E72:
		    ulong local64 = 0
		    System.Byte zoneIndex3 = mapZoneId.ZoneIndex

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.MapZoneDiscoveredEvent>()

		    INSN_1825B3ED7:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	static System.Boolean TryGetMapZoneForWorldPos(Unity.Entities.EntityManager entityManager, ProjectM.Tiles.SpatialLookupParams spatialLookup, Unity.Mathematics.float2 worldPos, ProjectM.Terrain.MapZoneId& mapZoneId, ProjectM.Terrain.MapZoneType& mapZoneType, Unity.Entities.Entity& mapZoneEntity)
		ulong local6 = 0
		System.Int32 84 = 84
		ulong local8 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		int2 += 1
		ulong local11 = 0
		System.Int32 local12 = int2.x

		..ctor()

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    System.Boolean boolean = .HasComponent<ProjectM.Terrain.MapZoneData>(item) //(Entity entity)

		    if (boolean != False)

		        ProjectM.Terrain.MapZoneData componentData = .GetComponentData<ProjectM.Terrain.MapZoneData>(item) //(Entity entity)
		          = componentData.
		          = componentData.
		          = componentData.

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement> buffer = .GetBuffer<ProjectM.Terrain.MapZonePolygonVertexElement>(item) //(Entity entity)

		        Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		        if (isInPolygon != False)
                    goto INSN_1825B4816
                endif
		    endif
            
		    local11 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local31 = 0
		ulong local32 = 0
		mapZoneId.ChunkCoordinate = local31
		mapZoneId.ZoneIndex = local31
		local31.m_value = local32
		ulong local33 = 0
		return local33

		INSN_1825B4816:

		System.Int32 length3 = .get_Length()
		  = length3.
		mapZoneId.ZoneIndex = 0
		length3.m_value = spatialLookup
		Unity.Entities.World DefaultGameObjectInjectionWorld = Unity.Entities.World.<DefaultGameObjectInjectionWorld>k__BackingField
		return DefaultGameObjectInjectionWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant16 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant16' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001310$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


