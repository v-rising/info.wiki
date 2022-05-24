Type: UseConsumableSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.ProgressionDependencySystem existingSystem4 = world4.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem5 = world5.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem5

		Unity.Entities.World world6 = base.World

		ProjectM.GameDataSystem orCreateSystem = world6.GetOrCreateSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = orCreateSystem

		Unity.Entities.World world7 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world7.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2
		ulong local22 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local22

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant44

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant47

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant50

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant54
		Unity.Entities.ComponentType[] local35 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UseItemEvent>()
		local35[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local35[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant63

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local8 = 0
		ulong local9 = 0
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem.ScrollingCombatTextEventPrefab
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		RandomLocalizationKeys randomLocalizationKeys = _GameDataSystem.RandomLocalizationKeys
		StunLocalization.LocalizationKey requirementsNotMetKey = randomLocalizationKeys.RequirementsNotMetKey
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTimeAccessor = this._ServerTimeAccessor
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem2._PrefabGuidToEntityMap
		SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle = this._DayNightCycle
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem

		Unity.Entities.Entity sCTCollection = _PrefabCollectionSystem3.SCTCollection

		ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		ProjectM.PrefabGUID castFailResult_Type = componentData.CastFailResult_Type
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = _PrefabCollectionSystem4._PrefabGuidToEntityMap

		base.CompleteDependency()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.UseItemEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.UseItemEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()
		ulong local61 = 0

		if (local9 < )
		    System.Int32 0 = 0
		    local9 += local9

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean != False)

		        if (constant89 >= )
                    goto INSN_1810CC8A5
                endif

		        [instruction error - managed method being called is null]

		        if (local8 != 0)
                    goto INSN_1810CC8A5
                endif

		        if ( == 0)
                    goto INSN_1810CC8A5
                endif
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem2.<ItemHashLookupMap>k__BackingField

		        System.Boolean boolean2 = .TryGetValue(local8, local8) //(TKey key, TValue& item)

		        if (boolean2 == False)
                    goto INSN_1810CC8A5
                endif
		        ulong local73 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 == False)
                        goto INSN_1810CC8A5
                    endif

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		            if (boolean4 == False)
                        goto INSN_1810CC8A5
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean4 != False)
                        goto INSN_1810CC8A5
                    endif
		        endif
                
		        ulong local81 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)
                    goto INSN_1810CBFE5
                endif

		        System.Boolean boolean5 = .TryGetValue()

		        if (boolean5 != False)
                    goto INSN_1810CBFE5
                endif

		        System.String string = System.String.Format("Attempted to UseItem '{0}', but that item entity did not exist.", local84) //(String format, Object arg0)

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		        local9 += 1
		    endwhile
            
		    goto INSN_1810CC8CB
            

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean6 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>()

		    if (boolean6 == False)
                goto INSN_1810CC0A5
            endif

		    System.Int32 length = .Length

		    if (local9 >= length)
                goto INSN_1810CC0A5
            endif

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    T item = .Item
		      = .

		    System.Boolean boolean7 = .HasComponent<ProjectM.ConsumableImpairBuff>()

		    if (boolean7 != False)
                goto INSN_1810CC8A5
            endif
		    local9 += 1

		    INSN_1810CC0A5:
		    System.Int64 local96 = 1

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		    System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		    if (_Initialized != False)
                goto INSN_1810CC2A3
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    System.Boolean boolean8 = .HasComponent<ProjectM.RequiredProgressionToConsume>()

		    if (boolean8 == False)
                goto INSN_1810CC2A3
            endif

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RequiredProgressionToConsume> buffer = .GetBuffer<ProjectM.RequiredProgressionToConsume>()

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_1810CC2A3
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (boolean9 == False)
                goto INSN_1810CC2A3
            endif

		    System.Boolean boolean10 = .TryGetSyncedEntity(local9) //(Entity& entity)

		    if (boolean10 == False)
                goto INSN_1810CC2A3
            endif

		    System.Int32 length3 = .Length

		    if (local9 >= length3)
                goto INSN_1810CC2A3
            endif

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		    ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		    ProjectM.RequiredProgressionToConsume item2 = .Item
		    ProjectM.PrefabGUID local121 = item2.RequirementGuid
		    System.Int32 local122 = local121.GuidHash

		    System.Boolean boolean11 = ProjectM.ProgressionUtility.HasUnlockedProgression()
		    local9 += 1

		    INSN_1810CC2A3:

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    System.Boolean boolean12 = EntityManagerExtensions.TryGetBuffer<ProjectM.ConsumableCondition>()

		    if (boolean12 == False)
                goto INSN_1810CC444
            endif

		    System.Int32 length4 = .Length

		    if (local9 >= length4)
                goto INSN_1810CC444
            endif

		    T item3 = .Item
		      = .

		    System.Boolean boolean13 = .CheckConditionGroup()

		    if (boolean13 == False)
                goto INSN_1810CC365
            endif
		    local9 += 1

		    INSN_1810CC365:

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Entities.EntityManager entityManager12 = .EntityManager
		      = .

		    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()

		    INSN_1810CC444:
		    ulong local145 = 0

		    if (local9 == 0)
                goto INSN_1810CC762
            endif

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    System.Boolean boolean14 = .HasComponent<ProjectM.ApplyBuffOnConsume>()

		    if (boolean14 == False)
                goto INSN_1810CC4F3
            endif

		    .ApplyBuffOnConsume()

		    INSN_1810CC4F3:

		    Unity.Entities.EntityManager entityManager14 = .EntityManager

		    System.Boolean boolean15 = .HasComponent<ProjectM.GiveProgressionOnConsume>()

		    if (boolean15 == False)
                goto INSN_1810CC569
            endif

		    .GiveProgressionOnConsume()

		    INSN_1810CC569:

		    Unity.Entities.EntityManager entityManager15 = .EntityManager

		    System.Boolean boolean16 = .HasComponent<ProjectM.CastAbilityOnConsume>()

		    if (boolean16 == False)
                goto INSN_1810CC614
            endif

		    .CastAbility()

		    INSN_1810CC614:

		    if ( == 0)
                goto INSN_1810CC8A5
            endif

		    if (local8 == 0)
                goto INSN_1810CC8A5
            endif

		    if (local72 != 0)
                goto INSN_1810CC6F2
            endif

		    Unity.Entities.EntityManager entityManager16 = .EntityManager

		    System.Boolean boolean17 = ProjectM.InventoryUtilitiesServer.TryRemoveItemAtIndex()

		    if (boolean17 != False)
                goto INSN_1810CC6F2
            endif

		    System.String string2 = System.String.Format("We had verified that consumable '{0}' existed in characters inventory, but when we wanted to remove it, it no longer existed.", local8) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    local9 += 1

		    INSN_1810CC6F2:

		    Unity.Entities.EntityManager entityManager17 = .EntityManager

		    System.Boolean boolean18 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		    if (boolean18 != False)
                goto INSN_1810CC8A5
            endif

		    System.String string3 = System.String.Format("We had verified that consumable '{0}' existed in characters inventory, but when we wanted to remove it, it no longer existed.", local8) //(String format, Object arg0)

		    INSN_1810CC762:

		    Unity.Entities.EntityManager entityManager18 = .EntityManager

		    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData3.

		    Unity.Entities.EntityManager entityManager19 = .EntityManager
		      = .

		    Unity.Entities.Entity entity2 = ProjectM.ScrollingCombatTextMessage.Create()
		    local9 += 1
		endif
        

		System.String string4 = System.String.Format()

		UnityEngine.Debug.LogError(string4) //(Object message)

		INSN_1810CC8A5:
		local9 += 1
		else
		local9 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local9 != 0)
        goto INSN_1810CC9B6
    endif

		if (local9 == 0)
        goto INSN_1810CC91F
    endif
		System.Int32 -1 = 4294967295

		if ( != 0x58F)
        goto INSN_1810CC91F
    endif

		INSN_1810CC91F:
		throw new System.MissingMethodException()

		if (constant250 != 0)
        goto INSN_1810CC9C1
    endif

		Unity.Entities.EntityManager entityManager20 = .EntityManager

		.DestroyEntity()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1810CC9B6:

		INSN_1810CC9C1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void UseItem(Unity.Entities.Entity entity, ProjectM.Network.UseItemEvent& useItem, ProjectM.Network.FromCharacter& fromCharacter, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity sctPrefab, ProjectM.SCTTypeCollection& sctCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void ApplyBuffOnConsume(ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity itemEntity, System.Boolean& shouldConsumeItem, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)
		. = 18446744073709551614
		ulong local7 = 0
		System.Int64 local8 = 376
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		Unity.Entities.EntityManager local12 = base.EntityManager

		ProjectM.ApplyBuffOnConsume local13 = .GetComponentData<ProjectM.ApplyBuffOnConsume>(itemEntity) //(Entity entity)
		ulong local16 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local17 = base.Entities
		ulong local18 = 0
		ulong local19 = 0

		.ScheduleTimeInitialize()
		ulong local20 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local21 = this.<>FindExistingBuff_entityQuery
		ulong local22 = 0

		System.Boolean local23 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local23 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local24 = ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local25 = 0
		Unity.Profiling.ProfilerMarker local26 = this.<>FindExistingBuff_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff>(local18, local21, local24) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local27 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local18) //(IntPtr markerPtr)

		if (constant22 != 0)
            goto INSN_1810CA3F8
        endif
		ulong local28 = 0

		.WriteToDisplayClass()

		if ( != 0)
            goto INSN_1810CA3E1
        endif
		ulong local29 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local30 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local31 = 2
		System.Int32 local32 = local30.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void GiveProgressionOnConsume(ProjectM.InventoryBuffer inventoryItem, ProjectM.Network.FromCharacter fromCharacter, System.Boolean& shouldConsumeItem)
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 136
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 712
		ulong local11 = 0
		System.Int64 local12 = 704
		ulong local14 = 0

		Unity.Entities.EntityManager local15 = base.EntityManager

		System.Boolean local16 = .HasComponent<ProjectM.ControlledBy>()

		if (local16 != False)
		    ulong local17 = 0

		    Unity.Entities.EntityManager local18 = base.EntityManager

		    ProjectM.ControlledBy local19 = .GetComponentData<ProjectM.ControlledBy>()
		    ulong local20 = 0

		    Unity.Entities.EntityManager local21 = base.EntityManager

		    System.Boolean local22 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (local22 != False)
		        ulong local23 = 0

		        Unity.Entities.EntityManager local24 = base.EntityManager

		        System.Boolean local25 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		        if (local25 != False)
		            ulong local27 = 0

		            Unity.Entities.EntityManager local28 = base.EntityManager

		            System.Boolean local29 = .HasComponent<ProjectM.UnlockedProgressionElement>()

		            if (local29 != False)
		                ulong local30 = 0

		                Unity.Entities.EntityManager local31 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> local32 = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		                System.Int32 local34 = .Length

		                if (local34 > 0)

		                    ProjectM.UnlockedProgressionElement local35 = .Item
		                    ulong local36 = 0
		                    ProjectM.PrefabGUID local37 = local35.UnlockedPrefab

		                    [instruction error - managed method being called is null]

		                    if (local35 != 0)
                                goto INSN_1810CAE20
                            endif
		                    local8 += 1

		                    System.Int32 local38 = .Length
		                endif
                        

		                System.Int32 local39 = .Add()
		                ProjectM.ProgressionDependencySystem local40 = this._ProgressionDependencySystem
		                ProjectM.PrefabCollectionSystem local41 = this._PrefabCollectionSystem

		                ProjectM.ProgressionUtility/UpdateUnlockedJobData local42 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		                System.Int64 local43 = 5
		                Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local44 = local42.ProgressionDependencyMap
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local45 = local42.ProgressionUserContentFlagsDependencyMap
		                Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local46 = local42.ProgressionBookRecipesFromEntity
		                  = local42.



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void CastAbility(ProjectM.InventoryBuffer inventoryItem, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity itemEntity, System.Boolean removeByItemEntity, System.Boolean& shouldConsumeItem)
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		local8.m_value = local7

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.CastAbilityOnConsume componentData = .GetComponentData<ProjectM.CastAbilityOnConsume>(local9) //(Entity entity)
		ProjectM.PrefabGUID local13 = componentData.AbilityGuid

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.AbilityBar_Shared>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilityGroupSlotBuffer>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        System.Int32 local24 = local13.GuidHash

		        System.Boolean boolean3 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()

		        if (boolean3 == False)
		            ulong local26 = 0

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager5, local26) //(EntityManager entityManager, Entity entity)

		            System.String string = System.String.Format("Tried to cast ability: {0} when using item: {1} but it didn't exist.", boolean3, debugName) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        else

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            ProjectM.AbilityBar_Shared componentData2 = this.GetComponentData<ProjectM.AbilityBar_Shared>()
		            System.Single globalCooldown = componentData2.GlobalCooldown
		            this. = constant41
		            System.Single castTime = componentData2.CastTime
		            this.m_StatePtr = globalCooldown
		            System.Int32 serverInterruptCounter = componentData2.ServerInterruptCounter
		            this._Query.__seqno = castTime
		            ProjectM.PrefabGUID forceCastGroup = componentData2.ForceCastGroup
		            this._DestroyBarrier = serverInterruptCounter
		            ProjectM.NetworkedEntity castAbility = componentData2.CastAbility
		            this._ProgressionDependencySystem = forceCastGroup
		            Unity.Entities.Entity _Entity = componentData2.PreviousCastGroup._Entity
		            this._NetworkIdSystem = castAbility
		            ProjectM.ModifiableFloat travelCooldownModifier = componentData2.TravelCooldownModifier
		            this._CachedTeamsChecked = _Entity
		            System.Int32 version = componentData2.PreviousCastAbility._Entity.Version
		            this._ServerTimeAccessor = version
		            System.Single _Value = componentData2.WeaponCooldownModifier._Value
		            System.UInt16 _Identifier = componentData2.SpellCooldownModifier._Identifier
		            this._DayNightCycle = travelCooldownModifier
		            this._ServerDebugSettings = _Value
		            this._BalanceSettings = _Identifier

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager
		              = entityManager7.
		            this. = constant43
		              = entityManager7.
		            this.m_StatePtr = travelCooldownModifier
		              = entityManager7.
		            this._Query.__seqno = constant43
		              = entityManager7.
		            this._DestroyBarrier = travelCooldownModifier
		              = entityManager7.
		            this._ProgressionDependencySystem = constant43
		              = entityManager7.
		            this._NetworkIdSystem = travelCooldownModifier
		              = entityManager7.
		            this._CachedTeamsChecked = constant43
		              = entityManager7.
		            this._ServerTimeAccessor = travelCooldownModifier
		              = entityManager7.
		              = entityManager7.
		            this._DayNightCycle = constant43
		            this._ServerDebugSettings = travelCooldownModifier
		            this._BalanceSettings = entityManager7

		            .SetComponentData<ProjectM.AbilityBar_Shared>()

		            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>(entityManager8, local7, local8) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                .SetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>()
		            endif
                    

		            Unity.Entities.EntityManager entityManager10 = base.EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBloodAbility>(entityManager10, local7, local7) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean5 == False)
                        goto INSN_1810CA8E1
                    endif
		            ulong local57 = 0

		            Unity.Entities.EntityManager entityManager11 = base.EntityManager

		            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>(entityManager11, local57, local7) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean6 == False)
                        goto INSN_1810CA8E1
                    endif

		            Unity.Entities.EntityManager entityManager12 = base.EntityManager

		            .SetComponentData<ProjectM.StoredBloodAbility>()

		            INSN_1810CA8E1:

		            Unity.Entities.EntityManager entityManager13 = base.EntityManager

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupGiveProgressionOnCast>()

		            if (boolean7 == False)
                        goto INSN_1810CA94E
                    endif

		            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		            .SetComponentData<ProjectM.AbilityGroupGiveProgressionOnCast>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>FindExistingBuff_entityQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindExistingBuff", {'constant43' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindExistingBuff_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant53 = 1
		ulong local27 = 0
		ulong local28 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GiveProgressionOnConsume_LambdaJob0", {'constant53' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GiveProgressionOnConsume_LambdaJob0_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindExistingBuff_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	static System.Void Initialize$<>c__DisplayClass_FindExistingBuff_RunWithoutJobSystem_00000E9C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem
	static System.Void Initialize$<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0_RunWithoutJobSystem_00000EA4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


