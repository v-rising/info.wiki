Type: <>c__DisplayClass_CreateDropItemThrowsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DropItemAroundPosition& dropItem)
		ulong local3 = 0
		ulong local4 = 0

		if (constant26 == local3)

		    if (dropItem.Amount != local3)

		        if ( != local3)

		            System.Single value = .Value
		        endif
                

		        if ( == local4)
                    goto INSN_181C2BB1D
                endif

		        System.Single value2 = .Value

		        INSN_181C2BB1D:
		        Unity.Entities.Entity dropItemPrefab = this.dropItemPrefab

		        System.Boolean boolean = .TryGetValue()

		        if (boolean == False)
                    goto INSN_181C2BB70
                endif

		        System.Boolean boolean2 = .TryGetValue()

		        INSN_181C2BB70:
		        System.Single single = dropItem.Position.z

		        System.Boolean boolean3 = .OverlapSphere()

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_181C2BE9E
                endif

		        T item = .Item
		          = .
		          = .

		        System.Boolean boolean4 = .HasComponent(local4) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181C2BDF0
                endif

		        T item2 = .Item
		          = this.
		          = .

		        System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		        if (boolean5 == False)
                    goto INSN_181C2BE79
                endif

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_181C2BDF0
                endif

		        T item3 = .Item
		        ulong local23 = 0

		        [instruction error - managed method being called is null]

		        if (item3 == 0)
                    goto INSN_181C2BD5D
                endif

		        if ( >= item3)
                    goto INSN_181C2BD77
                endif

		        INSN_181C2BD5D:
		        local4 += 1

		        System.Int32 length3 = .Length

		        INSN_181C2BD77:
		         += get_Length

		        .set_Item(local4, local23) //(Int32 index, T value)

		        T item4 = .Item
		          = .
		          = .

		        INSN_181C2BDF0:

		        System.Boolean boolean6 = .HasComponent(local4) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_181C2BE60
                endif

		        T item5 = .Item

		        [instruction error - managed method being called is null]

		        if (item5 == 0)
                    goto INSN_181C2BE60
                endif
		        System.Int32 amount = dropItem.Amount
		        single += amount

		        if ( >= single)
                    goto INSN_181C2BF06
                endif

		        INSN_181C2BE60:

		        [instruction error - managed method being called is null]

		        if (single != 0)
                    goto INSN_181C2BE9E
                endif

		        INSN_181C2BE79:
		        local4 += 1

		        System.Int32 length4 = .Length

		        INSN_181C2BE9E:
		        ulong local34 = 0

		        [instruction error - managed method being called is null]

		        if (local34 != 0)
                    goto INSN_181C2BF35
                endif

		        T item6 = .Item
		          = .

		        INSN_181C2BF06:

		        .set_Item()

		        INSN_181C2BF35:

		        if ( == local4)
                    goto INSN_181C2BF4F
                endif

		        Unity.Mathematics.float2 value3 = .Value

		        INSN_181C2BF4F:

		        Unity.Mathematics.float2 float2 = .NextFloat2Direction()
		        Unity.Mathematics.Random random = this.random
		        System.UInt32 local41 = random.state
		        this.random = local41
		        System.Single single2 = dropItem.Position.z
		        ulong local45 = 0

		        Unity.Mathematics.float2 float22 = ProjectM.TravelBuffHelpers.FindTravelEndPosition<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()

		        System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		        Unity.Entities.Entity entity = .Instantiate(dropItemPrefab) //(Entity e)

		        T item7 = .Item
		          = .
		          = .
		          = .
		          = .
		        System.Single single3 = dropItem.Position.z

		        this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (single3 == 0)
                    goto INSN_181C2C20D
                endif
		        Unity.Entities.Entity itemEntity = dropItem.ItemEntity
		        System.Int32 amount2 = dropItem.Amount

		        this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_181C2C20D:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void ReadFromDisplayClass(ProjectM.DropItemThrowSystem/<>c__DisplayClass11_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = displayClass.itemLookupMap
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.dropsDisabled = constant1
		Unity.Entities.Entity dropItemPrefab = displayClass.dropItemPrefab
		this.itemLookupMap = itemLookupMap
		this.dropItemPrefab = dropItemPrefab
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		displayClass. = collisionWorld
		  = dropItemPrefab.
		displayClass.dropsDisabled = constant2
		  = dropItemPrefab.
		displayClass.itemLookupMap = collisionWorld
		  = dropItemPrefab.
		displayClass.prefabLookupMap = constant2
		  = dropItemPrefab.
		displayClass.collisionWorld = collisionWorld
		  = dropItemPrefab.
		displayClass.collisionWorld.Broadphase = constant2
		  = dropItemPrefab.
		System.Int32 groupIndex = displayClass.collisionFilter.GroupIndex
		displayClass. = collisionWorld
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits = displayClass.hits
		displayClass. = constant2
		  = displayClass.
		this.hits = hits
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventory = displayClass.getInventory
		this.collisionFilter.GroupIndex = groupIndex
		Unity.Mathematics.Random random = displayClass.random
		this.getInventory = getInventory
		this.random = random
		this. = constant2
		this.mapData = getInventory
		this.mapData = constant2
		this.mapData = getInventory
		this.mapData = constant2
		this.mapData = getInventory
		this.mapData = constant2
		this.mapData = getInventory
		this.mapData = constant2
		this.mapData = getInventory
		this.mapData = constant2
		this.mapData = getInventory
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void WriteToDisplayClass(ProjectM.DropItemThrowSystem/<>c__DisplayClass11_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = this.itemLookupMap
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.dropsDisabled = constant1
		Unity.Entities.Entity dropItemPrefab = this.dropItemPrefab
		displayClass.itemLookupMap = itemLookupMap
		displayClass.dropItemPrefab = dropItemPrefab
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		displayClass. = collisionWorld
		  = this.
		displayClass. = collisionWorld
		  = dropItemPrefab.
		displayClass.dropsDisabled = constant2
		  = dropItemPrefab.
		displayClass.itemLookupMap = collisionWorld
		  = dropItemPrefab.
		displayClass.prefabLookupMap = constant2
		  = dropItemPrefab.
		displayClass.collisionWorld = collisionWorld
		  = dropItemPrefab.
		displayClass.collisionWorld.Broadphase = constant2
		  = dropItemPrefab.
		System.Int32 groupIndex = this.collisionFilter.GroupIndex
		displayClass. = collisionWorld
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits = this.hits
		displayClass. = constant2
		  = this.
		displayClass.hits = hits
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventory = this.getInventory
		displayClass.collisionFilter.GroupIndex = groupIndex
		Unity.Mathematics.Random random = this.random
		displayClass.getInventory = getInventory
		displayClass.random = random
		displayClass. = constant2
		displayClass.mapData = getInventory
		displayClass.mapData = constant2
		displayClass.mapData = getInventory
		displayClass.mapData = constant2
		displayClass.mapData = getInventory
		displayClass.mapData = constant2
		displayClass.mapData = getInventory
		displayClass.mapData = constant2
		displayClass.mapData = getInventory
		displayClass.mapData = constant2
		displayClass.mapData = getInventory
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DropItemAroundPosition dropItemAroundPosition = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	System.Void ScheduleTimeInitialize(ProjectM.DropItemThrowSystem componentSystem, ProjectM.DropItemThrowSystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DropItemThrowSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemPickup> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ItemPickup>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ItemPickup_0 = constant16
		this._ComponentDataFromEntity_ItemPickup_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.InventoryOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_InventoryOwner_1 = constant19
		this._ComponentDataFromEntity_InventoryOwner_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DropItemThrowSystem/DropItem> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.DropItemThrowSystem/DropItem>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_DropItem_2 = constant23
		this._ComponentDataFromEntity_DropItem_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_3 = constant27
		this._ComponentDataFromEntity_Translation_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellMovement> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.SpellMovement>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_SpellMovement_4 = constant29
		this._ComponentDataFromEntity_SpellMovement_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob/ProjectM.RunWithoutJobSystem_00000BEA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob <>c__DisplayClass_CreateDropItemThrowsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob>()
		return


