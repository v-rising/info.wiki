Type: SpawnFluffEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._BatchesToSetup = local1
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ChunkFluffSegmentPrefab>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.SurfaceFluffBuffer>()
		local2[1] = componentType2

		[instruction error - managed method being called is null]
		this._FluffSegmentQuery = constant20
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ChunkFluffSegmentPrefab>()
		local6[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.SurfaceFluffBuffer>()
		local6[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer>()
		local6[2] = componentType5

		[instruction error - managed method being called is null]
		this._NonInitializedFluffSegmentQuery = constant31

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void OnDestroy()

		if (constant1 == 0)
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void OnUpdate()
		ulong local1 = 0

		base.CompleteDependency()

		.Clear()

		this.InstantiateFluffs()

		System.Int32 length = .Length

		if (length > 0)
		    Unity.Collections.NativeList`1<ProjectM.Terrain.SpawnFluffEntitiesSystem/BatchedFluffsToSetup> _BatchesToSetup = this._BatchesToSetup

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.ChunkFluffSegmentPrefab> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.ChunkFluffSegmentPrefab>()

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceFluffBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.SurfaceFluffBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BatchedFluffEntityData> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.BatchedFluffEntityData>()
		      = bufferFromEntity2.

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BatchedFluffVisibilities> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Terrain.BatchedFluffVisibilities>()
		      = bufferFromEntity3.

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()
		      = bufferFromEntity4.

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BatchedFluffTransform> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Terrain.BatchedFluffTransform>()
		      = bufferFromEntity5.

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BatchedFluffTiles> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Terrain.BatchedFluffTiles>()
		      = bufferFromEntity6.

		    if (length == 0)

		        Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.SpawnFluffEntitiesSystem/SetupBatchedFluffInstancesJob>()
		    endif
            

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _FluffSegmentQuery = this._FluffSegmentQuery

		    this.RemoveComponent<ProjectM.Terrain.SurfaceFluffBuffer>(_FluffSegmentQuery) //(EntityQuery entityQuery)

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .Complete()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void InstantiateFluffs()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		if ( > local2)

		    .Add()
		    local2 += 1
		    System.Int32 8 = 8
		endif
        

		System.Boolean boolean = base.HasSingleton<ProjectM.WorldTypeSingleton>()

		if (boolean == False)
            goto INSN_181111F51
        endif

		ProjectM.WorldTypeSingleton singleton = .GetSingleton<ProjectM.WorldTypeSingleton>()
		System.Boolean local9 = singleton == 8

		INSN_181111F51:

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1811121CE
        endif

		Unity.Entities.Entity item = .Item
		ulong local12 = 0
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Terrain.ChunkFluffSegmentPrefab componentData = this.GetComponentData<ProjectM.Terrain.ChunkFluffSegmentPrefab>(local13) //(Entity entity)
		ulong local16 = 0
		System.Nullable`1<ProjectM.Terrain.SurfaceBrushIndex> editorBrushIndex = componentData.EditorBrushIndex
		  = componentData.
		System.Byte byte0012 = componentData.PrefabName.bytes.offset0032.byte0012

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer> dynamicBuffer = this.AddBuffer<ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer>(local16) //(Entity entity)
		ulong local27 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceFluffBuffer> buffer = this.GetBuffer<ProjectM.Terrain.SurfaceFluffBuffer>(local27) //(Entity entity)

		System.Int32 length2 = .Length
		ulong local32 = 0

		[instruction error - managed method being called is null]
		ulong local33 = 0

		[instruction error - managed method being called is null]

		if (length2 != 0)
            goto INSN_1811121A3
        endif

		if (length2 == 0)
            goto INSN_1811121A3
        endif

		if (local9 == False)
            goto INSN_18111213A
        endif

		if (length2 == 0)
            goto INSN_1811121A3
        endif

		INSN_18111213A:

		this.SpawnFluff(item, local33, local9, length2) //(Entity segmentGroupEntity, ChunkFluffSegmentPrefab segmentGroup, Boolean isChunkEditor, Int32 fluffCount)

		INSN_1811121A3:
		local2 += 1

		System.Int32 length3 = .Length

		INSN_1811121CE:
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void InstantiateFluffs(Unity.Entities.Entity groupEntity, System.Boolean isChunkEditor)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Terrain.ChunkFluffSegmentPrefab componentData = this.GetComponentData<ProjectM.Terrain.ChunkFluffSegmentPrefab>(local4) //(Entity entity)
		ulong local7 = 0
		ProjectM.BoundsMinMax segmentExtendBounds = componentData.SegmentData.SegmentExtendBounds
		ProjectM.BoundsMinMax segmentRootBounds = componentData.SegmentData.SegmentRootBounds
		System.Nullable`1<ProjectM.Terrain.SurfaceBrushIndex> editorBrushIndex = componentData.EditorBrushIndex
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer> dynamicBuffer = this.AddBuffer<ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer>(local7) //(Entity entity)
		ulong local19 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceFluffBuffer> buffer = this.GetBuffer<ProjectM.Terrain.SurfaceFluffBuffer>(local19) //(Entity entity)

		System.Int32 length = .Length
		ulong local24 = 0

		[instruction error - managed method being called is null]
		ulong local25 = 0

		[instruction error - managed method being called is null]

		if (length == 0)

		    if (length != 0)

		        if (isChunkEditor != False)

		            if (length == 0)
                        goto INSN_181112447
                    endif
		        endif
                

		        this.SpawnFluff(groupEntity, local25, isChunkEditor, length) //(Entity segmentGroupEntity, ChunkFluffSegmentPrefab segmentGroup, Boolean isChunkEditor, Int32 fluffCount)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void SpawnFluff(Unity.Entities.Entity segmentGroupEntity, ProjectM.Terrain.ChunkFluffSegmentPrefab segmentGroup, System.Boolean isChunkEditor, System.Int32 fluffCount)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.BoundsMinMax segmentExtendBounds = segmentGroup.SegmentData.SegmentExtendBounds
		ProjectM.BoundsMinMax segmentRootBounds = segmentGroup.SegmentData.SegmentRootBounds
		ProjectM.BoundsMinMax instanceRootBounds = segmentGroup.SegmentData.InstanceRootBounds
		ProjectM.BoundsMinMax instanceExtendBounds = segmentGroup.SegmentData.InstanceExtendBounds

		System.Boolean boolean = .Exists()

		if (boolean == False)
		    System.Object[] local16 = new System.Object[4]
		    ProjectM.BoundsMinMax segmentExtendBounds2 = segmentGroup.SegmentData.SegmentExtendBounds
		    ProjectM.BoundsMinMax segmentRootBounds2 = segmentGroup.SegmentData.SegmentRootBounds
		    ProjectM.BoundsMinMax instanceRootBounds2 = segmentGroup.SegmentData.InstanceRootBounds
		    ProjectM.BoundsMinMax instanceExtendBounds2 = segmentGroup.SegmentData.InstanceExtendBounds

		    if (local16 != 0)

		        if (local16 == 0)
                    goto INSN_181113635
                endif
		    endif
            
		    local16[0] = local16
		    ProjectM.BoundsMinMax segmentExtendBounds3 = segmentGroup.SegmentData.SegmentExtendBounds
		    ProjectM.BoundsMinMax segmentRootBounds3 = segmentGroup.SegmentData.SegmentRootBounds
		    ProjectM.BoundsMinMax instanceRootBounds3 = segmentGroup.SegmentData.InstanceRootBounds
		    ProjectM.BoundsMinMax instanceExtendBounds3 = segmentGroup.SegmentData.InstanceExtendBounds

		    if (constant51 == 0)
                goto INSN_181112E85
            endif

		    if (constant51 == 0)
                goto INSN_181113655
            endif

		    INSN_181112E85:
		    local16[1] = constant51
		    ProjectM.BoundsMinMax segmentExtendBounds4 = segmentGroup.SegmentData.SegmentExtendBounds
		    ProjectM.BoundsMinMax segmentRootBounds4 = segmentGroup.SegmentData.SegmentRootBounds
		    ProjectM.BoundsMinMax instanceRootBounds4 = segmentGroup.SegmentData.InstanceRootBounds
		    ProjectM.BoundsMinMax instanceExtendBounds4 = segmentGroup.SegmentData.InstanceExtendBounds

		    if (constant51 == 0)
                goto INSN_181112EFF
            endif

		    if (constant51 == 0)
                goto INSN_181113675
            endif

		    INSN_181112EFF:
		    local16[2] = constant51
		    ProjectM.BoundsMinMax segmentExtendBounds5 = segmentGroup.SegmentData.SegmentExtendBounds
		    ProjectM.BoundsMinMax segmentRootBounds5 = segmentGroup.SegmentData.SegmentRootBounds
		    ProjectM.BoundsMinMax instanceRootBounds5 = segmentGroup.SegmentData.InstanceRootBounds
		    ProjectM.BoundsMinMax instanceExtendBounds5 = segmentGroup.SegmentData.InstanceExtendBounds

		    if (local31 == 0)
                goto INSN_181112F85
            endif

		    if (local31 == 0)
                goto INSN_181113695
            endif

		    INSN_181112F85:
		    local16[3] = local31

		    System.String string = System.String.Format("Potential Crash error detected for chunk {0},{1}. Expected fluff prefab was missing {2},{3}! Assuming it will crash now. Bye!", local16) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ProjectM.BoundsMinMax segmentExtendBounds6 = segmentGroup.SegmentData.SegmentExtendBounds
		ProjectM.BoundsMinMax segmentRootBounds6 = segmentGroup.SegmentData.SegmentRootBounds
		ProjectM.BoundsMinMax instanceRootBounds6 = segmentGroup.SegmentData.InstanceRootBounds
		ProjectM.BoundsMinMax instanceExtendBounds6 = segmentGroup.SegmentData.InstanceExtendBounds

		Unity.Entities.Entity entity = .Instantiate()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local49 = new Unity.Entities.ComponentType[8]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BatchedFluffTransform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local49[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'BatchedFluffTiles' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local49[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'BatchedFluffVisibilities' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local49[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'BatchedFluffEntityData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local49[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'BatchedRenderingData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local49[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BatchedFluffSegmentData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local49[5] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'BatchedFluffBatchData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local49[6] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'FluffRenderer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local49[7] = componentType8
		ulong local83 = 0

		typeFromHandle8..ctor(local49) //(ComponentType[] componentType)

		.AddComponents(entity, local83) //(Entity entity, ComponentTypes types)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = .RemoveComponent<Unity.Transforms.NonUniformScale>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Rendering.RenderBounds componentData2 = this.GetComponentData<Unity.Rendering.RenderBounds>()

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		.SetComponentData<Unity.Rendering.RenderBounds>()

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		.SetComponentData<ProjectM.Terrain.BatchedFluffBatchData>()

		System.Boolean boolean3 = base.HasSingleton<ProjectM.Terrain.DisableFluffSingleton>()

		if (boolean3 == False)
            goto INSN_181113412
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean4 = .AddComponent<Unity.Rendering.DisableRendering>(entity) //(Entity entity)

		INSN_181113412:
		ProjectM.BoundsMinMax segmentExtendBounds7 = segmentGroup.SegmentData.SegmentExtendBounds
		ProjectM.BoundsMinMax instanceExtendBounds7 = segmentGroup.SegmentData.InstanceExtendBounds
		ProjectM.BoundsMinMax segmentRootBounds7 = segmentGroup.SegmentData.SegmentRootBounds
		ProjectM.BoundsMinMax instanceRootBounds7 = segmentGroup.SegmentData.InstanceRootBounds

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		.SetComponentData<ProjectM.Terrain.BatchedFluffSegmentData>()

		if (isChunkEditor == False)
            goto INSN_181113577
        endif

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.Terrain.ParentTerrain>(segmentGroupEntity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181113577
        endif

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		ProjectM.Terrain.TerrainChunkShared sharedComponentData = .GetSharedComponentData<ProjectM.Terrain.TerrainChunkShared>(segmentGroupEntity) //(Entity entity)

		System.Boolean boolean6 = .AddSharedComponentData<ProjectM.Terrain.TerrainChunkShared>(entity, sharedComponentData) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		Unity.Entities.EntityManager entityManager16 = base.EntityManager

		ProjectM.Terrain.ParentTerrain componentData3 = .GetComponentData<ProjectM.Terrain.ParentTerrain>(segmentGroupEntity) //(Entity entity)

		System.Boolean boolean7 = .AddComponentData<ProjectM.Terrain.ParentTerrain>(entity, componentData3) //(Entity entity, T componentData)

		INSN_181113577:

		if ( == 0)
            goto INSN_1811135EB
        endif

		Unity.Entities.EntityManager entityManager17 = base.EntityManager

		System.Boolean boolean8 = .AddComponent<Unity.Rendering.DisableRendering>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager18 = base.EntityManager

		System.Boolean boolean9 = .AddComponent<ProjectM.Terrain.EditorFluffRenderer>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager19 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> dynamicBuffer = this.AddBuffer<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()

		INSN_1811135EB:

		.Add()
		return
		throw new System.NullReferenceException()

		INSN_181113635:

		INSN_181113655:

		INSN_181113675:

		INSN_181113695:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldTypeSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldTypeSingleton_3 = constant12
		return
		throw new System.NullReferenceException()


