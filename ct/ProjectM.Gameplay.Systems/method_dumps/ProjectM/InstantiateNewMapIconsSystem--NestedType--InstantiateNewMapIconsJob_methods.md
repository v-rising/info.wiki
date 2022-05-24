Type: InstantiateNewMapIconsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem/InstantiateNewMapIconsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated == False)
		        ulong local8 = 0
		        System.Int32 4 = 4
		        System.Int32 2 = 2

		        ..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)
		        this.CachedTeamsChecked = local8
		    endif
            

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    Unity.Entities.BufferTypeHandle`1<ProjectM.MapIconPerUserData> mapIconPerUserDataType = this.MapIconPerUserDataType

		    Unity.Entities.BufferAccessor`1<ProjectM.MapIconPerUserData> bufferAccessor = .GetBufferAccessor<ProjectM.MapIconPerUserData>()
		    Unity.Entities.BufferTypeHandle`1<ProjectM.AttachMapIconsToEntity> attachMapIconsToEntityType = this.AttachMapIconsToEntityType

		    Unity.Entities.BufferAccessor`1<ProjectM.AttachMapIconsToEntity> bufferAccessor2 = .GetBufferAccessor<ProjectM.AttachMapIconsToEntity>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> prefabGUIDType = this.PrefabGUIDType

		    System.Boolean boolean2 = chunk.Has<ProjectM.PrefabGUID>(prefabGUIDType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    ulong local19 = 0

		    if (boolean2 == False)
                goto INSN_181B30FC9
            endif
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> prefabGUIDType2 = this.PrefabGUIDType

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray3 = chunk.GetNativeArray<ProjectM.PrefabGUID>()

		    INSN_181B30FC9:
		    ulong local23 = 0
		    System.Int32 m_Length = nativeArray3.m_Length

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = chunk.Item
		    ulong local28 = 0

		    if ( == local28)
                goto INSN_181B31062
            endif

		    INSN_181B31062:
		    ulong local29 = 0
		    this.TeamChecker._TeamsChecked = constant55

		    if ( <= local29)
                goto INSN_181B3130B
            endif
		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = this.UserEntities

		    T item3 = .Item
		    ulong local33 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_181B312D9
            endif

		    System.Int32 length2 = .Length
		    length2 += local33

		    System.Int32 length3 = .Length

		    if (length2 >= length3)
                goto INSN_181B3112D
            endif

		    ProjectM.MapIconPerUserData item4 = .Item

		    if (item4 != 0)
                goto INSN_181B312B6
            endif

		    INSN_181B3112D:

		    ProjectM.AttachMapIconsToEntity item5 = .Item
		    ProjectM.PrefabGUID local41 = item5.Prefab

		    this.AttachMapIconForUser()

		    System.Int32 length4 = .Length
		    m_Length = length4

		    System.Int32 length5 = .Length

		    System.Int32 length6 = .Length
		    length6 += length5

		    if (length6 <= m_Length)
                goto INSN_181B31290
            endif
		    length5 = length6

		    System.String string = System.String.Format("Resized from {0} to {1}!", length5, length6) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)

		    .ResizeUninitialized(length6) //(Int32 length)

		    Unity.Collections.NativeArray`1<T> nativeArray4 = .AsNativeArray()

		    if (m_Length >= constant87)
                goto INSN_181B31290
            endif
		     -= m_Length

		    INSN_181B31290:
		    System.Int64 local51 = 1

		    .set_Item(length2, local51) //(Int32 index, T value)

		    INSN_181B312B6:
		    local33 += 1

		    System.Int32 length7 = .Length

		    INSN_181B312D9:
		    length7 += 8
		    local29 += 1

		    INSN_181B3130B:
		     += 8
		    length7 += 12
		    local23 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem/InstantiateNewMapIconsJob
	System.Void AttachMapIconForUser(Unity.Entities.Entity entity, Unity.Transforms.Translation translation, ProjectM.AttachMapIconsToEntity attachMapIcon, ProjectM.PrefabGUID entityPrefab, Unity.Entities.Entity userEntity, System.Boolean& wasCreatedOrShouldStopAttempting)
		ProjectM.PrefabGUID local7 = attachMapIcon.Prefab
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 local10 = local7.GuidHash

		System.Boolean boolean = .TryGetValue(local10, local9) //(TKey key, TValue& item)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local9) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .

		        if (constant45 != 0)

		            T item2 = .Item
		              = .

		            System.Boolean isDiscoverable = ProjectM.MapIconUtilities.IsDiscoverable(translation, local8, local9) //(Translation& mapIconTranslation, Translation& userTranslation, MapIconData& mapIconData)

		            if (isDiscoverable == False)
                        goto INSN_181B30AF6
                    endif
		        endif
                

		        System.Boolean boolean3 = .HasComponent(local9) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181B307F1
                endif

		        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181B30AB6
                endif

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181B30A3A
                endif

		        T item3 = .Item
		          = .

		        T item4 = .Item
		          = .

		        ProjectM.TeamBoundMapIcon item5 = .Item

		        System.Boolean isTeamAllowed = ProjectM.MapIconUtilities.IsTeamAllowed()

		        if (isTeamAllowed == False)
                    goto INSN_181B30AF6
                endif

		        INSN_181B307F1:

		        System.Boolean boolean6 = .HasComponent(local9) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_181B30984
                endif

		        System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_181B30B05
                endif

		        System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		        if (boolean8 == False)
                    goto INSN_181B30A0F
                endif

		        ProjectM.ProgressionMapper item6 = .Item
		          = item6.

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean9 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean9 == False)
                    goto INSN_181B30AF6
                endif

		        Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		        System.Int32 length = .Length

		        if (length != 1)
                    goto INSN_181B30A0F
                endif

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_181B30984
                endif

		        ProjectM.UnlockedProgressionElement item9 = .Item
		        ProjectM.PrefabGUID local37 = item9.UnlockedPrefab

		        T item10 = .Item
		        System.Int32 local40 = local37.GuidHash

		        [instruction error - managed method being called is null]

		        if (item10 != 0)
                    goto INSN_181B30A0F
                endif
		        local9 += 1

		        System.Int32 length3 = local40.Length

		        INSN_181B30984:

		        System.Boolean boolean10 = .HasComponent(local9) //(Entity entity)

		        if (boolean10 == False)
                    goto INSN_181B30BBB
                endif

		        ProjectM.UserBoundMapIconSource item11 = .Item

		        if (item11 != 1)
                    goto INSN_181B30BBB
                endif

		        System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)

		        if (boolean11 == False)
                    goto INSN_181B30B48
                endif

		        ProjectM.PlayerDeathContainer item12 = .Item

		        [instruction error - managed method being called is null]

		        if (item12 == 0)
                    goto INSN_181B30BBB
                endif

		        INSN_181B30A0F:
		        return

		        INSN_181B30A3A:

		        System.String string = System.String.Format("Attempted to attach a TeamBoundMapIcon of type {0} to an entity of type {1}. However, the target user did not have a Team! This is highly weird.", item12, item12) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        INSN_181B30AB6:

		        INSN_181B30AF6:
		        local51.m_value = local9

		        INSN_181B30B05:

		        INSN_181B30B48:

		        System.String string2 = System.String.Format("Attempted to attach a UserBoundMapIcon (DeathContainerOwner) of type {0} to an entity of type {1} that didn't have a PlayerDeathContainer.", local51, local51) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_181B30BBB:

		        this.InstantiateMapIcon()
		    endif
            

		    System.String string3 = System.String.Format("Attempted to attach map icons to entity of type {0}. The map icon prefab with guid hash {1} does not have MapIconDataFromEntity!", local59, local59) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		endif
        

		System.String string4 = System.String.Format("Attempted to attach map icons to entity of type {0}. The map icon prefab with guid hash {1} did not exist", boolean, boolean) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string4) //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem/InstantiateNewMapIconsJob
	System.Void InstantiateMapIcon(Unity.Entities.Entity& entity, ProjectM.PrefabGUID& entityPrefab, ProjectM.AttachMapIconsToEntity& attachMapIcon, Unity.Entities.Entity& mapIconPrefab, Unity.Entities.Entity& toUserEntity, ProjectM.MapIconData& mapIconData)

		Unity.Entities.Entity entity = .Instantiate(entity) //(Entity e)
		  = entity.
		  = entity.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181B31728
        endif

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		ProjectM.VBloodBoundMapIcon item3 = .Item

		T item4 = .Item
		  = .

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B31728:

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181B3190A
        endif

		if (this.IsServer == False)
            goto INSN_181B318AB
        endif

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_181B31851
        endif

		T item5 = .Item
		  = .

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_181B3190A
        endif

		T item6 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B31851:
		//UNKNOWN CLASS OFFSET READ HERE

		System.String string = System.String.Format()

		INSN_181B318AB:

		System.String string2 = System.String.Format()

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_181B3190A:
		ulong local36 = 0

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_181B3194A
        endif

		ProjectM.Network.NetworkId item7 = .Item

		INSN_181B3194A:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean7 = .HasComponent()

		if (boolean7 == False)
            goto INSN_181B319BA
        endif

		if (this.IsServer == local36)
            goto INSN_181B31A22
        endif

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B319BA:

		System.Boolean boolean8 = .HasComponent()

		if (boolean8 == False)
            goto INSN_181B31AE9
        endif

		if (this.IsServer == local36)
            goto INSN_181B31A91
        endif

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B31A22:

		System.String string3 = System.String.Format()

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_181B31A91:

		System.String string4 = System.String.Format("Attempted to attach a PlayerMapIcon on the client side to an entity of type {0}. Currently this is only safe+possible on the server.", local46) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string4) //(Object message)

		INSN_181B31AE9:

		System.Boolean boolean9 = .HasComponent()

		if (boolean9 == False)
            goto INSN_181B31B45
        endif

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B31B45:

		System.Boolean boolean10 = .HasComponent()

		if (boolean10 == False)
            goto INSN_181B31BFD
        endif

		T item8 = .Item
		ulong local54 = 0
		  = .

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		T item9 = .Item
		  = .

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B31BFD:

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = .

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local62 = 0

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		.AddComponent<ProjectM.MapIcon_Client>(entity) //(Entity e)

		.AddComponent<ProjectM.MapIcon_Client>(entity) //(Entity e)

		.AddComponent<ProjectM.MapIcon_Server>(entity) //(Entity e)
		return


