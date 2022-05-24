Type: TileHeightsConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabCollectionAuthoring>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._PrefabCollectionAuthoringQuery = constant11

		base.OnCreate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local5 = 0
		ulong local8 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    System.Boolean boolean = UnsafeEntityManagerUtility.ComponentExistsInWorld<Unity.Physics.PhysicsCollider>(dstEntityManager) //(EntityManager entityManager)

		    if (boolean != False)

		        Unity.Entities.World world = base.World

		        ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()

		        Unity.Entities.EntityQueryBuilder entities = world.Entities
		        System.Int32 112 = 112
		        world. = constant33
		        Unity.Collections.FixedListInt64 m_Any = entities.m_Any
		        world. = m_Any
		          = entities.
		        world. = constant33
		        System.Byte byte0014 = entities.m_Any.buffer.offset0016.byte0014
		        world. = byte0014
		        System.Byte byte00142 = entities.m_Any.buffer.offset0032.byte0014
		        world. = byte00142
		        Unity.Collections.FixedListInt64 m_None = entities.m_None
		        world. = m_None
		          = entities.
		        world. = byte00142
		        System.Byte byte00143 = entities.m_None.buffer.offset0016.byte0014
		        world. = byte00143
		        world. = constant34
		        Unity.Collections.FixedListInt64 m_Any2 = entities.m_Any
		        world.m_SystemLookup = m_Any2
		          = entities.
		        world.<Systems>k__BackingField = constant34
		        System.Byte byte00144 = entities.m_Any.buffer.offset0016.byte0014
		        world.m_Unmanaged.m_EntityManager = byte00144
		        System.Byte byte00145 = entities.m_Any.buffer.offset0032.byte0014
		        world.m_TimeSingletonQuery = byte00145
		        Unity.Collections.FixedListInt64 m_None2 = entities.m_None
		        world.<QuitUpdate>k__BackingField = m_None2
		          = entities.
		        world. = entities

		        world..ctor(this, {'<OnUpdate>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        world.ForEach<ProjectM.Network.NetworkedComponent, ProjectM.Tiles.TileModelComponent>()

		        Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		        System.Int32 4 = 4
		        Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[0]

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.Networked>()
		        local31[0] = componentType

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		        local31[1] = componentType2

		        Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		        local31[2] = componentType3

		        Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.Exclude<Unity.Transforms.Parent>()
		        local31[3] = componentType4

		        Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray(4) //(Allocator allocator)
		        System.Int32 3 = 3

		        ..ctor(4, 3) //(Int32 capacity, Allocator allocator)

		        Unity.Collections.HashSetExtensions.UnionWith<Unity.Entities.Entity>()

		        Unity.Physics.CollisionWorld collisionWorld = .SetupPhysicsWorld()
		        System.Int32 3 = 3
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.
		          = collisionWorld.

		        ..ctor(3) //(Allocator allocator)

		        Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> staticBodies = .StaticBodies

		        Unity.Collections.NativeQueue`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()
		        System.Int32 64 = 64
		        ulong local47 = 0

		        Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Tiles.TileHeightsConversionSystem/CalculateRelevantAabbs>()

		        .Complete()

		        System.Boolean isEmpty = .IsEmpty()

		        if (isEmpty == False)
		            System.Int32 3 = 3

		            System.Boolean boolean2 = ProjectM.Tiles.TileHeightsConversionSystem.ProcessAabbs()

		            Unity.Mathematics.int2 size = .GetSize()

		            Unity.Jobs.IJobExtensions.Run<ProjectM.Tiles.TileHeightsConversionSystem/BuildTargetTilesJob>(local8) //(T jobData)

		            Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager
		              = this.
		            System.Int32 128 = 128
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		              = this.
		            System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>> calculatedGameplayHeights = this.CalculatedGameplayHeights

		            ProjectM.Tiles.TileHeightsConversionSystem.CalculateHeights()
		            throw new System.MissingMethodException()
		            throw new System.MissingMethodException()
		        endif
                

		        this.ShutdownPhysicsWorld()

		        this.Dispose()

		        .Dispose()
		        throw new System.MissingMethodException()

		        .Dispose()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	static System.Boolean ProcessAabbs(Unity.Collections.NativeQueue`1<ProjectM.Tiles.TileHeightsConversionSystem/RelevantAABB> relevantAabbs, Unity.Collections.Allocator allocator, ProjectM.BoundsMinMax& totalHalfTileBounds, Unity.Collections.NativeArray`1<System.Boolean>& halfTilesToRaycast, Unity.Collections.NativeArray`1<ProjectM.Tiles.TileHeightsConversionSystem/RelevantAABB>& aabbs)
		System.Int32 local5 = allocator.value__

		Unity.Collections.NativeArray`1<T> nativeArray = .ToArray()
		ulong local7 = 0

		if ( > local7)

		    [instruction error - managed method being called is null]

		    if (nativeArray == 0)

		        if ( > constant7)
		        endif
                
		    endif
            

		    [instruction error - managed method being called is null]

		    if (nativeArray != 0)
                goto INSN_184BC2205
            endif

		    if (constant7 <= constant7)
                goto INSN_184BC2209
            endif

		    INSN_184BC2205:

		    INSN_184BC2209:

		    [instruction error - managed method being called is null]

		    if (nativeArray != 0)
                goto INSN_184BC2242
            endif

		    if (constant7 <= )
                goto INSN_184BC2246
            endif

		    INSN_184BC2242:

		    INSN_184BC2246:

		    [instruction error - managed method being called is null]

		    if (nativeArray != 0)
                goto INSN_184BC225F
            endif

		    if (constant6 <= constant7)
                goto INSN_184BC2263
            endif

		    INSN_184BC225F:

		    INSN_184BC2263:
		    local7 += 1
		    local7 += 24

		    if (local7 >= )
                goto INSN_184BC22A3
            endif
		endif
        

		INSN_184BC22A3:

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.LocalToTile()
		int2 += int2

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.LocalToTile()
		int22 += int22

		[instruction error - managed method being called is null]
		totalHalfTileBounds.Min = constant6

		System.Int32 totalTiles = totalHalfTileBounds.GetTotalTiles()

		..ctor()
		System.Int64 local23 = 1
		halfTilesToRaycast.m_Buffer = constant6
		return local23



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	static ProjectM.BoundsMinMax AabbToHalfTileBounds(Unity.Mathematics.float2 minAabb, Unity.Mathematics.float2 maxAabb)
		ulong local2 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.LocalToTile(minAabb) //(float2 pos)
		int2 += int2

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.LocalToTile(minAabb) //(float2 pos)
		int22 += int22
		ulong local7 = 0
		minAabb.x = local7
		minAabb. = local7

		[instruction error - managed method being called is null]
		return minAabb



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	static System.Void CalculateHeights(ProjectM.GameObjectLookupConversionSystem gameObjectLookup, Unity.Entities.EntityManager dstEntityManager, Unity.Physics.CollisionWorld collisionWorld, Unity.Collections.NativeArray`1<System.Boolean> halfTilesToRaycast, ProjectM.BoundsMinMax halfTileBounds, System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>> calculatedResultHeights, ProjectM.Physics.CollisionFilterFlags collisionFilter)
		ulong local7 = 0

		.Clear()

		..ctor()

		..ctor()

		..ctor()

		..ctor()

		Unity.Mathematics.int2 size = .GetSize()

		Unity.Collections.NativeHashSet`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()
		Unity.Physics.Broadphase broadphase = collisionWorld.Broadphase
		parallelWriter. = constant48
		  = collisionWorld.
		parallelWriter. = broadphase
		  = collisionWorld.
		parallelWriter. = constant48
		  = collisionWorld.
		parallelWriter. = broadphase
		  = collisionWorld.
		parallelWriter. = constant48
		  = collisionWorld.
		parallelWriter. = broadphase
		parallelWriter. = constant48
		  = collisionWorld.
		parallelWriter. = constant48
		Unity.Physics.Broadphase broadphase2 = collisionWorld.Broadphase
		parallelWriter.m_Data = constant49
		  = collisionWorld.
		parallelWriter. = broadphase2
		  = collisionWorld.
		parallelWriter. = constant49
		  = collisionWorld.
		parallelWriter. = broadphase2
		  = collisionWorld.
		parallelWriter. = constant49
		  = collisionWorld.
		parallelWriter. = broadphase2
		parallelWriter. = constant49

		Unity.Collections.NativeMultiHashMap`2/ParallelWriter<TKey,TValue> parallelWriter2 = .AsParallelWriter()
		ulong local25 = 0
		  = local25.
		System.Int32 128 = 128

		if ( == 0)

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Tiles.TileHeightsConversionSystem/HeightPickingJob>()

		    .Complete()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local7) //(Allocator allocator)

		    Unity.Collections.NativeList`1<ProjectM.Tiles.TileHeightsConversionSystem/EntityData> nativeList = ProjectM.Tiles.TileHeightsConversionSystem.BuildEntityData()

		    Unity.Collections.NativeHashSet`1/ParallelWriter<T> parallelWriter3 = .AsParallelWriter()

		    Unity.Collections.NativeMultiHashMap`2/ParallelWriter<TKey,TValue> parallelWriter4 = .AsParallelWriter()

		    System.Int32 length = .Length
		    ulong local43 = 0

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Tiles.TileHeightsConversionSystem/GroupHeightsJob>()
		    ulong local48 = 0

		    .Complete()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .ToNativeArray(local48) //(Allocator allocator)
		    ulong local52 = 0

		    if (nativeArray2 <= 0)
                goto INSN_184BC17A1
            endif
		    ulong local53 = 0
		    Unity.Entities.EntityDataAccess* local56 = dstEntityManager.m_EntityDataAccess

		    MultiHashMapToValueArrayJob`2<ProjectM.PrefabGUID,ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>> valueListForKeyJob = NativeMultiHashMapExtensions.GetValueListForKeyJob<ProjectM.PrefabGUID, ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>()

		    Unity.Jobs.IJobExtensions.Run<MultiHashMapToValueArrayJob`2<ProjectM.PrefabGUID,ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>()

		    System.Int32 length2 = .Length
		    System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>> list = new System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>()

		    list..ctor(length2) //(Int32 capacity)
		    ulong local63 = 0

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_184BC176B
            endif

		    T item = .Item
		      = .

		    list.Add(local7) //(T item)
		    local63 += 1

		    System.Int32 length4 = .Length

		    INSN_184BC176B:
		    Unity.Entities.EntityDataAccess* local67 = dstEntityManager.m_EntityDataAccess
		    throw new System.NullReferenceException()

		    .Dispose()
		    local52 += 1
		    local53 += 4

		    INSN_184BC17A1:
		    throw new System.MissingMethodException()

		    .Dispose()

		    .Dispose()
		    throw new System.MissingMethodException()

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	Unity.Physics.CollisionWorld SetupPhysicsWorld()
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase> hashSet = new System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase>()

		hashSet..ctor()
		il2cppMethodInfo. = hashSet

		Unity.Entities.EntityManager dstEntityManager = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Int32 count = .Count

		Unity.Entities.EntityManager dstEntityManager2 = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world2 = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems2 = world2.<Systems>k__BackingField

		Unity.Entities.ComponentSystemBase item = .Item

		System.Boolean boolean = local2.Add(item) //(T item)
		local2 += 1

		Unity.Entities.EntityManager dstEntityManager3 = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world3 = .World

		Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		Unity.Entities.World world4 = .World

		Unity.Physics.Systems.BuildPhysicsWorld orCreateSystem = world4.GetOrCreateSystem<Unity.Physics.Systems.BuildPhysicsWorld>()

		orCreateSystem.Update()
		Unity.Jobs.JobHandle m_OutputDependency = orCreateSystem.m_OutputDependency

		.Complete()
		Unity.Physics.PhysicsWorld physicsWorld = orCreateSystem.PhysicsWorld
		  = orCreateSystem.
		this. = physicsWorld
		  = orCreateSystem.
		this.m_StatePtr = 
		  = orCreateSystem.
		this.m_DeferredEntities.SystemID = physicsWorld
		  = orCreateSystem.
		this.m_MappingSystem = 
		  = orCreateSystem.
		this.CalculatedGameplayHeights = physicsWorld
		  = orCreateSystem.
		this._PrefabCollectionAuthoringQuery = 
		this. = physicsWorld
		  = orCreateSystem.
		  = orCreateSystem.
		  = orCreateSystem.
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void ShutdownPhysicsWorld()
		ulong local1 = 0
		System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase>()

		list..ctor()

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Int32 count = .Count

		if (local1 < count)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    Unity.Entities.World world2 = .World
		    Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems2 = world2.<Systems>k__BackingField

		    Unity.Entities.ComponentSystemBase item = .Item

		    list.Add(item) //(T item)
		    local1 += 1

		    Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		    Unity.Entities.World world3 = .World
		endif
        
		System.Int64 local19 = 32
		System.Int32 _size = list._size

		if (local1 >= _size)
            goto INSN_184BC2845
        endif
		System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase> _SystemsBeforeCollision = this._SystemsBeforeCollision
		ulong local22 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		 local24 = _items[local19]

		System.Boolean boolean = _SystemsBeforeCollision.Contains()

		if (boolean != False)
            goto INSN_184BC2838
        endif

		Unity.Entities.EntityManager dstEntityManager4 = base.DstEntityManager

		Unity.Entities.World world4 = .World

		world4.DestroySystem()

		INSN_184BC2838:
		local1 += 1
		local19 += 8

		INSN_184BC2845:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	static Unity.Collections.NativeList`1<ProjectM.Tiles.TileHeightsConversionSystem/EntityData> BuildEntityData(ProjectM.GameObjectLookupConversionSystem gameObjectLookup, Unity.Entities.EntityManager dstEntityManager, Unity.Collections.NativeArray`1<Unity.Entities.Entity> hitEntities, Unity.Collections.Allocator allocator)
		ulong local4 = 0
		ulong local5 = 0

		..ctor()
		  = allocator.

		if (local4 > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = .HasComponent<ProjectM.PrefabGUID>(local5) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.Tiles.TileModel>(local5) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_184BC0EF1
                endif
		    endif
            

		    System.Boolean boolean3 = .HasComponent<Unity.Transforms.Parent>(local5) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_184BC0FC8
            endif

		    Unity.Transforms.Parent componentData = .GetComponentData<Unity.Transforms.Parent>(local5) //(Entity entity)

		    INSN_184BC0EF1:
		      = dstEntityManager.

		    System.Boolean boolean4 = .TryGetValue()

		    if (boolean4 == False)
                goto INSN_184BC0F7C
            endif

		    System.Boolean boolean5 = ProjectM.PrefabPlacementUtility.TryGetSettingsFor()

		    ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>()

		    .Add()

		    INSN_184BC0F7C:

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("Failed to find source GameObject for DstEntity ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_184BC0FC8:
		    local5 += 1
		     += 8
		endif
        
		gameObjectLookup. = 
		return gameObjectLookup
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>()

		dictionary..ctor()
		this.CalculatedGameplayHeights = dictionary
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>()

		dictionary2..ctor()
		this.CalculatedTerrainHeights = dictionary2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void <OnUpdate>b__6_0(Unity.Entities.Entity entity, ProjectM.Network.NetworkedComponent networkedComponent, ProjectM.Tiles.TileModelComponent tileModel)

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(networkedComponent) //(Component component)

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Boolean boolean = this.HasComponent<Unity.Transforms.Parent>(primaryEntity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    System.Boolean boolean2 = this.HasComponent<Unity.Transforms.Translation>(primaryEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		        this.SetComponentData<Unity.Transforms.Translation>()
		    endif
            

		    Unity.Entities.EntityManager dstEntityManager4 = base.DstEntityManager

		    System.Boolean boolean3 = this.HasComponent<Unity.Transforms.Rotation>(primaryEntity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_184BC2A47
            endif

		    Unity.Entities.EntityManager dstEntityManager5 = base.DstEntityManager
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    .SetComponentData<Unity.Transforms.Rotation>()

		    INSN_184BC2A47:

		    Unity.Entities.EntityManager dstEntityManager6 = base.DstEntityManager

		    System.Boolean boolean4 = this.HasComponent<Unity.Transforms.LocalToWorld>(primaryEntity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_184BC2CE8
            endif

		    Unity.Entities.EntityManager dstEntityManager7 = base.DstEntityManager

		    System.Boolean boolean5 = this.HasComponent<Unity.Transforms.NonUniformScale>(primaryEntity) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_184BC2AF9
            endif
		    ulong local28 = 0

		    Unity.Entities.EntityManager dstEntityManager8 = base.DstEntityManager

		    Unity.Transforms.NonUniformScale componentData = .GetComponentData<Unity.Transforms.NonUniformScale>(local28) //(Entity entity)
		      = componentData.

		    INSN_184BC2AF9:
		    Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity
		    ulong local33 = 0

		    ..ctor(local28) //(quaternion q)

		    Unity.Entities.EntityManager dstEntityManager9 = base.DstEntityManager

		    this.SetComponentData<Unity.Transforms.LocalToWorld>(primaryEntity, local33) //(Entity entity, T componentData)

		    INSN_184BC2CE8:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


