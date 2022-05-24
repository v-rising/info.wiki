Type: BloodAltarSystem_InsertBlood_System


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._InitializeSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.ProgressionDependencySystem existingSystem5 = world5.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem5
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.TryInsertBloodEvent>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local16[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant35

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.SpawnBarrier _InitializeSystem = this._InitializeSystem

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.TryInsertBloodEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.TryInsertBloodEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local2 < )
		    local2 += local2
		    System.Int32 0 = 0

		    this.HandleEvent()
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		local2 += 1
		throw new System.MissingMethodException()

		if (constant38 != 0)
            goto INSN_181DF3C80
        endif

		if (local2 == 0)
            goto INSN_181DF3C45
        endif
		System.Int32 -1 = 4294967295

		if ( != 178)
            goto INSN_181DF3C45
        endif

		INSN_181DF3C45:
		throw new System.MissingMethodException()

		if (constant45 != 0)
            goto INSN_181DF3C8B
        endif
		return

		INSN_181DF3C80:

		INSN_181DF3C8B:



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void HandleEvent(ProjectM.Network.TryInsertBloodEvent insertBloodEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, EntityCommandBufferSafe commandBuffer)
		ulong local5 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get(local5) //(ComponentSystemBase systemBase)
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ProjectM.PrefabGUID huntTarget = insertBloodEvent.HuntTarget

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.BloodHuntBuffer>(local5) //(Entity entity)

		    if (boolean2 != False)
		        ulong local25 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		        if (boolean3 != False)
		            ulong local29 = 0

		            System.Boolean boolean4 = entityManager2.TryGetSyncedEntity()

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager
		                ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                ProjectM.PrefabGUID huntTarget2 = insertBloodEvent.HuntTarget

		                System.Boolean boolean5 = ProjectM.ProgressionUtility.HasUnlockedProgression(entityManager3, _GameDataSystem, local29, huntTarget2) //(EntityManager entityManager, GameDataSystem gameDataSystem, Entity progressionEntity, PrefabGUID progression)
		            endif
                    

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.BloodHuntBuffer> buffer = .GetBuffer<ProjectM.BloodHuntBuffer>()
		            ulong local40 = 0

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_181DF341C
                    endif
		            ProjectM.PrefabGUID huntTarget3 = insertBloodEvent.HuntTarget

		            ProjectM.BloodHuntBuffer item = .Item
		            System.Int32 local45 = huntTarget3.GuidHash
		            ProjectM.PrefabGUID local46 = item.BloodHuntTarget

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_181DF32F3
                    endif
		            local40 += 1

		            System.Int32 length2 = local46.Length

		            INSN_181DF32F3:

		            if (item == 0)
                        goto INSN_181DF344B
                    endif

		            if (local25 != 0)
                        goto INSN_181DF341C
                    endif

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            System.Boolean boolean6 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		            if (boolean6 == False)
                        goto INSN_181DF341C
                    endif

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager
		            ulong local57 = 0

		            System.Boolean boolean7 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		            if (boolean7 != False)
                        goto INSN_181DF341C
                    endif
		            ProjectM.PrefabGUID huntTarget4 = insertBloodEvent.HuntTarget

		            this.UnlockProgression()
		        endif
                
		        return

		        INSN_181DF344B:

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        ProjectM.EditableTileModel componentData = this.GetComponentData<ProjectM.EditableTileModel>()
		        System.Boolean canRepair = componentData.CanRepair
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		        System.Boolean local66 = canRepair == False

		        Unity.Entities.Entity item2 = this.Item

		        ProjectM.VBloodConsumeSource component = base.GetComponent<ProjectM.VBloodConsumeSource>()
		        ulong local70 = 0
		        ProjectM.PrefabGUID itemRequirement = component.ItemRequirement

		        [instruction error - managed method being called is null]
		        ProjectM.PrefabGUID local73 = component.Source
		        System.Int32 local74 = itemRequirement.GuidHash

		        [instruction error - managed method being called is null]

		        if (component == 0)
                    goto INSN_181DF3529
                endif

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager
		        ulong local77 = 0
		        System.Int32 local78 = itemRequirement.GuidHash

		        System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory2()

		        INSN_181DF3529:
		        ulong local82 = 0

		        if (constant67 != 0)
                    goto INSN_181DF35DB
                endif

		        if (local77 == 0)
                    goto INSN_181DF341C
                endif
		        ulong local83 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 local85 = itemRequirement.GuidHash

		        [instruction error - managed method being called is null]

		        if (boolean8 == False)
                    goto INSN_181DF35DB
                endif

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager
		        System.Int32 local89 = itemRequirement.GuidHash

		        ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager
		        System.Int32 local92 = itemRequirement.GuidHash

		        ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		        INSN_181DF35DB:

		        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.BloodHuntBuffer> buffer2 = .GetBuffer<ProjectM.BloodHuntBuffer>()

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_181DF3685
                endif
		        ProjectM.PrefabGUID huntTarget5 = insertBloodEvent.HuntTarget

		        ProjectM.BloodHuntBuffer item3 = .Item
		        ulong local101 = 0
		        System.Int32 local102 = huntTarget5.GuidHash
		        ProjectM.PrefabGUID local103 = item3.BloodHuntTarget

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_181DF366F
                endif
		        local82 += 1

		        System.Int32 length4 = local103.Length

		        INSN_181DF366F:

		        local103.set_Item(local82, local101) //(Int32 index, T value)

		        INSN_181DF3685:

		        if (constant67 != 0)
                    goto INSN_181DF341C
                endif

		        Unity.Entities.EntityManager entityManager12 = base.EntityManager

		        System.Boolean boolean9 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		        if (boolean9 == False)
                    goto INSN_181DF341C
                endif

		        Unity.Entities.EntityManager entityManager13 = base.EntityManager
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		        ProjectM.PrefabGUID huntTarget6 = insertBloodEvent.HuntTarget
		        ulong local114 = 0

		        System.Boolean boolean10 = ProjectM.ProgressionUtility.HasUnlockedProgression(entityManager13, _GameDataSystem2, local82, huntTarget6) //(EntityManager entityManager, GameDataSystem gameDataSystem, Entity progressionEntity, PrefabGUID progression)

		        if (boolean10 != False)
                    goto INSN_181DF341C
                endif
		        ProjectM.PrefabGUID huntTarget7 = insertBloodEvent.HuntTarget
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void UnlockProgression(ProjectM.Network.TryInsertBloodEvent insertBloodEvent, ProjectM.Network.FromCharacter fromCharacter, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, Unity.Entities.Entity targetBloodAltar, Unity.Entities.Entity progressionEntity)
		. = 18446744073709551614
		ulong local7 = 0
		System.Int64 local8 = 136
		ulong local9 = 0
		ulong local10 = 0
		System.Int64 local11 = 688
		ulong local12 = 0
		ulong local13 = 0
		ulong local14 = 0
		System.Int64 local15 = 136
		ulong local16 = 0
		ulong local17 = 0

		Unity.Entities.EntityManager local18 = base.EntityManager

		System.Boolean local20 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		if (local20 != False)
		    ulong local21 = 0

		    Unity.Entities.EntityManager local22 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> local23 = .GetBuffer<ProjectM.UnlockedProgressionElement>()
		    ProjectM.PrefabGUID local25 = insertBloodEvent.HuntTarget

		    System.Int32 local26 = .Add(local25) //(T elem)
		    ProjectM.PrefabGUID local28 = insertBloodEvent.HuntTarget

		    Unity.Entities.Entity local29 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		    ProjectM.PrefabGUID local30 = insertBloodEvent.HuntTarget

		    Unity.Entities.Entity local31 = .Item
		    ulong local32 = 0

		    Unity.Entities.EntityManager local33 = base.EntityManager

		    System.Boolean local34 = .HasComponent<ProjectM.VBloodUnlockTechBuffer>(local31) //(Entity entity)

		    if (local34 != False)
		        ulong local35 = 0

		        Unity.Entities.EntityManager local36 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.VBloodUnlockTechBuffer> local37 = .GetBuffer<ProjectM.VBloodUnlockTechBuffer>()

		        Unity.Collections.NativeArray`1/Enumerator<T> local39 = .GetEnumerator()

		        System.Boolean local41 = .MoveNext()

		        if (local41 != False)

		            ProjectM.VBloodUnlockTechBuffer local42 = .Current
		            ProjectM.PrefabGUID local43 = local42.Guid
		            ProjectM.PrefabGUID local44 = local42.Guid

		            System.Int32 local45 = .Add(local44) //(T elem)
		            System.Int32 local47 = local43.GuidHash

		            Unity.Entities.Entity local48 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		        endif
                

		        .Dispose()

		        if (local12 != 0)
                    goto INSN_181DF459B
                endif
		    endif
            

		    ProjectM.Network.User local51 = .GetComponent<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity local53 = local51.LocalCharacter
		    System.UInt64 local54 = local51.PlatformId
		      = local51.
		    System.Byte local55 = local51.CharacterName.bytes.offset0016.byte0002
		    System.Byte local56 = local51.CharacterName.bytes.offset0032.byte0002
		    System.Byte local57 = local51.CharacterName.bytes.byte0050
		      = local51.
		    ProjectM.PrefabGUID local59 = insertBloodEvent.HuntTarget

		    Unity.Entities.Entity local60 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		    ProjectM.PrefabCollectionSystem local61 = this._PrefabCollectionSystem
		    ulong local62 = 0

		    Unity.Entities.Entity local63 = local61.NetworkedSequencePrefab
		    ulong local64 = 0

		    Unity.Entities.Entity local65 = commandBuffer.Instantiate(local63) //(Entity e)
		    ulong local66 = 0
		    ulong local68 = 0

		    [instruction error - managed method being called is null]
		      = local66.

		    ProjectM.BloodAltar local69 = base.GetComponent<ProjectM.BloodAltar>()
		    ulong local71 = 0

		    commandBuffer.AssertEntitySpawnedWithinECB(local65) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local73 = 0

		    Unity.Entities.EntityManager local74 = base.EntityManager

		    Unity.Transforms.Translation local76 = .GetComponentData<Unity.Transforms.Translation>()
		      = local76.
		    ulong local77 = 0

		    commandBuffer.AssertEntitySpawnedWithinECB(local65) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local79 = 0

		    Unity.Entities.EntityManager local80 = base.EntityManager

		    Unity.Transforms.Rotation local82 = .GetComponentData<Unity.Transforms.Rotation>()
		    ulong local83 = 0

		    commandBuffer.AssertEntitySpawnedWithinECB(local65) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ProjectM.ProgressionDependencySystem local86 = this._ProgressionDependencySystem
		    ProjectM.PrefabCollectionSystem local87 = this._PrefabCollectionSystem

		    ProjectM.ProgressionUtility/UpdateUnlockedJobData local88 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		    System.Int64 local89 = 5
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local90 = local88.ProgressionDependencyMap
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local91 = local88.ProgressionUserContentFlagsDependencyMap
		    Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local92 = local88.ProgressionBookRecipesFromEntity
		      = local88.



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_InsertBlood_System
	System.Void OnCreateForCompiler()

		base..ctor()
		return


