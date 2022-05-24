Type: InteractValidator


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	static ProjectM.InteractValidator Create(Unity.Entities.SystemBase systemBase, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Physics.CollisionWorld collisionWorld, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> balanceSettings, SingletonAccessor`1<ProjectM.DayNightCycle> dayNightCycle, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, SingletonAccessor`1<ProjectM.ServerTime> serverTime, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local9 = 0
		ulong local10 = 0

		Unity.Entities.EntityManager local11 = terrainChunks.EntityManager

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> local12 = terrainChunks.GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		  = local12.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local13 = terrainChunks.GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		ulong local16 = 0
		  = local13.
		ulong local17 = 0
		  = serverDebugSettings.
		terrainChunks. = constant16
		  = serverDebugSettings.
		terrainChunks. = constant15
		  = serverDebugSettings.
		terrainChunks. = constant16
		  = serverDebugSettings.
		terrainChunks. = constant15
		  = serverDebugSettings.
		terrainChunks. = constant16
		  = serverDebugSettings.
		terrainChunks. = constant15
		terrainChunks. = constant16
		  = serverDebugSettings.
		terrainChunks. = constant16
		  = local13.
		terrainChunks.LoadedTerrainChunksEntities = constant17



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	Unity.Entities.Entity GetClosestInteractable(Unity.Entities.Entity interactorEntity, ProjectM.EntityAimData& aimData, ProjectM.Interactor& interactor)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CanFly>()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit(local4) //(ModifiableBool e)

		    if (boolean2 != False)
                goto INSN_182966D6D
            endif
		endif
        

		..ctor(3) //(Allocator allocator)

		this.GetNearbyInteractables(interactorEntity, local4) //(Entity interactor, NativeList`1& interactables)

		Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>()
		System.Single mouseAimRadius = interactor.MouseAimRadius
		ulong local12 = 0
		  = componentData.

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182966D30
        endif

		Unity.Entities.Entity item = .Item

		System.Boolean boolean3 = this.HasComponent<ProjectM.Interactable>(item) //(Entity entity)

		if (boolean3 == False)
            goto INSN_182966CD7
        endif

		Unity.Entities.Entity item2 = .Item

		System.Boolean boolean4 = this.ValidateCanInteractWith(interactorEntity, item2, local4, local18) //(Entity owner, Entity target, float3& targetPosition, Boolean skipCollisionCheck)

		if (boolean4 == False)
            goto INSN_182966CD7
        endif
		  = aimData.

		if (mouseAimRadius <= local4)
            goto INSN_182966B8D
        endif

		INSN_182966B8D:
		ulong local20 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> buffer = this.GetBuffer<ProjectM.InteractAbilityBuffer>()
		ulong local22 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_182966C84
        endif

		T item3 = .Item

		System.Boolean boolean5 = .CheckConditionGroup()

		if (boolean5 == False)
            goto INSN_182966C60
        endif

		T item4 = .Item

		if (item4 <= local20)
            goto INSN_182966C60
        endif

		T item5 = .Item

		INSN_182966C60:
		local22 += 1

		System.Int32 length3 = .Length

		INSN_182966C84:

		if (local4 >= local4)
            goto INSN_182966CD0
        endif

		INSN_182966CD0:

		INSN_182966CD7:
		local12 += 1

		System.Int32 length4 = .Length

		INSN_182966D30:

		.Dispose()

		INSN_182966D6D:
		return item2



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	System.Void GetNearbyInteractables(Unity.Entities.Entity interactor, Unity.Collections.NativeList`1<Unity.Entities.Entity>& interactables)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		System.Int32 3 = 3
		  = componentData.

		..ctor(3) //(Allocator allocator)

		ProjectM.Interactor componentData2 = .GetComponentData<ProjectM.Interactor>()
		System.Int32 groupIndex = this.CollisionFilter.GroupIndex
		  = componentData2.

		System.Boolean boolean = ProjectM.Physics.Raycasting.OverlappingSphere()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    interactables.Add(local3) //(T& value)
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	System.Boolean ValidateCanInteractWith(Unity.Entities.Entity owner, Unity.Entities.Entity target)
		ulong local3 = 0

		System.Boolean boolean = this.ValidateCanInteractWith(owner, target, local3, local3) //(Entity owner, Entity target, float3& targetPosition, Boolean skipCollisionCheck)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	System.Boolean ValidateCanInteractWith(Unity.Entities.Entity owner, Unity.Entities.Entity target, Unity.Mathematics.float3& targetPosition, System.Boolean skipCollisionCheck)
		ulong local5 = 0
		targetPosition.x = local5
		targetPosition.z = local5

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    System.Boolean boolean = this.HasComponent<ProjectM.Interactable>(target) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CanFly>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean3 != False)
                        goto INSN_1829673C4
                    endif
		        endif
                

		        ProjectM.Interactable componentData = this.GetComponentData<ProjectM.Interactable>(target) //(Entity entity)

		        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData2.

		        Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData3.

		        ProjectM.Interactor componentData4 = .GetComponentData<ProjectM.Interactor>()
		          = componentData4.

		        ..ctor(2) //(Allocator allocator)
		        System.Int32 groupIndex = this.CollisionFilter.GroupIndex

		        System.Boolean boolean4 = ProjectM.Physics.Raycasting.OverlappingSphere()
		        ulong local23 = 0

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_1829673C4
                endif

		        T item = .Item
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1829673FE
                endif
		        local23 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local29 = 0
		    return local29

		    INSN_1829673FE:
		    targetPosition.z = 0

		    if (constant62 != 0)
                goto INSN_1829674BE
            endif
		      = this.
		    ulong local32 = 0
		      = this.
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> getChunkCollisionFromEntity = this.GetChunkCollisionFromEntity

		    System.Boolean boolean5 = ProjectM.LineOfSightUtility.LineOfSight()

		    if (boolean5 == False)
                goto INSN_1829673C4
            endif

		    INSN_1829674BE:
		    ulong local38 = 0

		    if (constant62 != 0)
                goto INSN_182967735
            endif

		    ..ctor(2) //(Allocator allocator)
		    System.Single single = targetPosition.z

		    Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		      = ray.
		      = ray.
		      = ray.

		    System.Boolean boolean6 = .CastRay()

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_182967735
            endif

		    T item2 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_182967718
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>()

		    if (boolean7 == False)
                goto INSN_182967660
            endif

		    INSN_182967660:

		    System.Boolean boolean8 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(target) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_1829673C4
            endif

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length4 = this.Length

		    if (length4 <= 0)
                goto INSN_1829673C4
            endif

		    Unity.Entities.LinkedEntityGroup item4 = this.Item

		    T item5 = this.Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item5 != 0)
                goto INSN_182967718
            endif
		    local38 += 1

		    System.Int32 length5 = item4.Length

		    INSN_182967718:
		    local38 += 1

		    System.Int32 length6 = .Length

		    INSN_182967735:

		    Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> buffer2 = .GetBuffer<ProjectM.InteractAbilityBuffer>()

		    System.Int32 length7 = .Length

		    if (length7 <= 0)
                goto INSN_1829677D0
            endif

		    T item6 = .Item

		    System.Boolean boolean9 = .CheckConditionGroup()

		    if (boolean9 != False)
                goto INSN_1829677CD
            endif
		    local38 += 1

		    System.Int32 length8 = .Length

		    INSN_1829677CD:

		    INSN_1829677D0:



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractValidator
	System.Boolean CanUseInteractAbility(Unity.Entities.Entity owner, Unity.Entities.Entity target, ProjectM.InteractAbilityBuffer ability)

		System.Boolean boolean = .CheckConditionGroup()
		return boolean


