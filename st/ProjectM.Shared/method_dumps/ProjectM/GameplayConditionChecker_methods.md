Type: GameplayConditionChecker


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static ProjectM.GameplayConditionChecker Create(Unity.Entities.SystemBase systemBase, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> balanceSettings, SingletonAccessor`1<ProjectM.DayNightCycle> dayNightCycle, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Physics.CollisionWorld& collisionWorld, SingletonAccessor`1<ProjectM.ServerTime> serverTime, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked, ProjectM.Tiles.TileMapCollisionMath/MapData mapData)

		Unity.Entities.EntityManager entityManager = serverDebugSettings.EntityManager

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean everyoneIsAdmin = smart.EveryoneIsAdmin

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()

		Unity.Entities.World world = serverDebugSettings.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		Unity.Entities.SystemState* m_StatePtr = existingSystem.m_StatePtr
		world. = constant25
		world. = m_StatePtr
		System.UInt64 __seqno = existingSystem._RegisterManagedDataQuery.__seqno
		  = existingSystem.
		world. = __seqno
		  = existingSystem.
		world. = m_StatePtr
		  = existingSystem.
		world. = __seqno
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = existingSystem.<ItemHashLookupMap>k__BackingField
		world. = m_StatePtr
		world. = ItemHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap = existingSystem.<ItemGroupHashLookupMap>k__BackingField
		world. = ItemGroupHashLookupMap
		Unity.Entities.SystemState* m_StatePtr2 = existingSystem.m_StatePtr
		world. = constant26
		System.UInt64 __seqno2 = existingSystem._RegisterManagedDataQuery.__seqno
		world.m_SystemLookup = m_StatePtr2
		  = existingSystem.
		world.<Systems>k__BackingField = __seqno2
		  = existingSystem.
		world.m_Unmanaged.m_EntityManager = m_StatePtr2
		  = existingSystem.
		world.m_TimeSingletonQuery = __seqno2
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap2 = existingSystem.<ItemHashLookupMap>k__BackingField
		world.<QuitUpdate>k__BackingField = m_StatePtr2
		world. = ItemHashLookupMap2
		Unity.Entities.SystemState* m_StatePtr3 = existingSystem.m_StatePtr
		world. = constant27
		System.UInt64 __seqno3 = existingSystem._RegisterManagedDataQuery.__seqno
		world.m_SystemLookup = m_StatePtr3
		  = existingSystem.
		world.<Systems>k__BackingField = __seqno3
		  = existingSystem.
		world.m_Unmanaged.m_EntityManager = m_StatePtr3
		  = existingSystem.
		world.m_TimeSingletonQuery = __seqno3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap3 = existingSystem.<ItemHashLookupMap>k__BackingField
		world.<QuitUpdate>k__BackingField = m_StatePtr3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap2 = existingSystem.<ItemGroupHashLookupMap>k__BackingField
		world. = ItemHashLookupMap3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> DropTableDataHashLookupMap = existingSystem.<DropTableDataHashLookupMap>k__BackingField
		world. = ItemGroupHashLookupMap2
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.BlueprintData> BlueprintHashLookupMap = existingSystem.<BlueprintHashLookupMap>k__BackingField
		world. = DropTableDataHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = existingSystem.<RecipeHashLookupMap>k__BackingField
		world. = BlueprintHashLookupMap
		world. = RecipeHashLookupMap

		System.Boolean boolean = serverDebugSettings.HasSingleton()

		if (boolean == False)
		else

		    ProjectM.SyncedServerDebugSettings singleton = serverDebugSettings.GetSingleton()
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		      = singleton.
		endif
        

		System.Boolean boolean2 = serverDebugSettings.HasSingleton()

		if (boolean2 != False)
            goto INSN_184B2B13A
        endif

		INSN_184B2B13A:

		T singleton2 = .GetSingleton()

		System.DateTime dateTime = .GetDateTime()

		System.Int32 hour = .Hour

		System.Int32 minute = .Minute

		System.DayOfWeek dayOfWeek = .DayOfWeek

		if (dayOfWeek != 6)
            goto INSN_184B2B1CB
        endif

		INSN_184B2B1CB:

		System.DayOfWeek dayOfWeek2 = .DayOfWeek
		System.Boolean local66 = dayOfWeek2 == 0
		return systemBase
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean CheckConditionGroup(Unity.Entities.Entity self, Unity.Entities.Entity owner, Unity.Entities.Entity target, System.Int32 conditionIndex)

		System.Boolean boolean = this.CheckConditionGroup()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean CheckConditionGroup(Unity.Entities.Entity self, Unity.Entities.Entity owner, Unity.Entities.Entity target, Unity.Entities.Entity conditionContainer, System.Int32 conditionIndex)

		System.Boolean boolean = this.HasComponent<ProjectM.GameplayCondition>()

		if (boolean != False)

		    System.Boolean boolean2 = this.HasComponent<ProjectM.GameplayConditionGroup>()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> buffer = .GetBuffer<ProjectM.GameplayConditionGroup>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> buffer2 = .GetBuffer<ProjectM.GameplayCondition>()

		        System.Boolean boolean3 = this.CheckConditionGroup()
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean CheckConditionGroup(Unity.Entities.Entity self, Unity.Entities.Entity owner, Unity.Entities.Entity target, System.Int32 conditionIndex, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer)

		System.Int32 length = .Length

		if ( < length)

		    T item = .Item
		      = .

		    System.Boolean boolean = this.CheckConditionGroup()
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean CheckConditionGroup(Unity.Entities.Entity self, Unity.Entities.Entity owner, Unity.Entities.Entity target, ProjectM.GameplayConditionGroup groupData, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup> conditionGroupBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition> conditionBuffer)
		ulong local7 = 0

		if ( > local7)
		    System.Int32 0 = 0

		    T item = .Item
		      = .

		    System.Boolean boolean = .CheckConditionGroup()

		    if ( == 0)

		        if (boolean != False)
		        endif
                

		        if (boolean != False)
                    goto INSN_184B26F4B
                endif
		        local7 += 1
		    endif
            
		    ulong local15 = 0

		    if ( > 0)
		        System.Int32 0 = 0

		        T item2 = .Item
		          = .
		          = .

		        System.Boolean boolean2 = .CheckCondition()

		        if ( == 0)

		            if (boolean2 != False)
		            endif
                    

		            if (boolean2 != False)
                        goto INSN_184B26F4B
                    endif
		            local15 += 1
		        endif
                

		        if ( != 1)
                    goto INSN_184B26F4B
                endif
		    endif
            
		    ulong local20 = 0
		    return local20

		    INSN_184B26F4B:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean CheckCondition(Unity.Entities.Entity self, Unity.Entities.Entity owner, Unity.Entities.Entity target, ProjectM.GameplayCondition data)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0
		ulong local11 = 0
		ulong local14 = 0
		ulong local16 = 0

		[instruction error - managed method being called is null]

		if (local16 != 0)

		    if (local16 != 0)

		        if (local16 == 1)
		        else
		        else
		        endif
                

		        if (local14 > 76)
                    goto INSN_184B2AC1F
                endif
		        local14 += constant113

		        System.Boolean boolean = this.HasComponent<ProjectM.Health>(owner) //(Entity entity)

		        if (boolean == False)
                    goto INSN_184B279AE
                endif

		        ProjectM.Health componentData = .GetComponentData<ProjectM.Health>()

		        System.Boolean boolean2 = ProjectM.GameplayConditionChecker.DoFloatCheck()

		        while (boolean2 == False)

		            INSN_184B279AE:

		            System.Boolean boolean3 = this.HasComponent<ProjectM.Health>(owner) //(Entity entity)

		            if (boolean3 != False)

		                ProjectM.Health componentData2 = .GetComponentData<ProjectM.Health>()

		                [instruction error - managed method being called is null]

		                System.Boolean boolean4 = this.HasComponent<ProjectM.Energy>(owner) //(Entity entity)

		                if (boolean4 != False)

		                    ProjectM.Energy componentData3 = .GetComponentData<ProjectM.Energy>()

		                    System.Boolean boolean5 = this.HasComponent<ProjectM.Energy>(owner) //(Entity entity)

		                    if (boolean5 != False)

		                        ProjectM.Energy componentData4 = .GetComponentData<ProjectM.Energy>()
		                        ProjectM.ModifiableFloat gainPerSecond = componentData4.GainPerSecond

		                        [instruction error - managed method being called is null]

		                        System.Boolean boolean6 = this.HasComponent<ProjectM.Blood>(owner) //(Entity entity)

		                        if (boolean6 != False)

		                            ProjectM.Blood componentData5 = .GetComponentData<ProjectM.Blood>()

		                            System.Boolean boolean7 = this.HasComponent<ProjectM.Blood>(owner) //(Entity entity)

		                            if (boolean7 != False)

		                                ProjectM.Blood componentData6 = .GetComponentData<ProjectM.Blood>()

		                                System.Boolean boolean8 = this.HasComponent<ProjectM.EntityCategory>(owner) //(Entity entity)

		                                if (boolean8 == False)
                                            goto INSN_184B27BA2
                                        endif

		                                ProjectM.EntityCategory componentData7 = this.GetComponentData<ProjectM.EntityCategory>(owner) //(Entity entity)

		                                INSN_184B27BA2:

		                                System.Boolean isSame = .IsSame()

		                                if (constant150 != 0)
                                            goto INSN_184B27BDB
                                        endif

		                                if (isSame != False)

		                                    INSN_184B27BDB:

		                                    if (isSame == False)

		                                        System.Boolean boolean9 = this.HasComponent<ProjectM.AttachedBuffer>(owner) //(Entity entity)

		                                        if (boolean9 == False)
                                                    goto INSN_184B29978
                                                endif

		                                        Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()

		                                        System.Int32 length = .Length

		                                        if (length <= 0)
                                                    goto INSN_184B27D02
                                                endif

		                                        T item = .Item
		                                          = .

		                                        System.Boolean boolean10 = this.HasComponent<ProjectM.PrefabGUID>()

		                                        if (boolean10 == False)
                                                    goto INSN_184B27CE0
                                                endif

		                                        ProjectM.PrefabGUID componentData8 = this.GetComponentData<ProjectM.PrefabGUID>()
		                                        System.Int32 local56 = componentData8.GuidHash

		                                        [instruction error - managed method being called is null]

		                                        if (componentData8 != 0)
                                                    goto INSN_184B27CFF
                                                endif

		                                        INSN_184B27CE0:
		                                        isSame += 1

		                                        System.Int32 length2 = .Length

		                                        if (isSame >= length2)
                                                    goto INSN_184B27D02
                                                endif

		                                        INSN_184B27CFF:

		                                        INSN_184B27D02:
		                                        ulong local58 = 0

		                                        [instruction error - managed method being called is null]

		                                        [instruction error - managed method being called is null]

		                                        if (length2 == 0)
                                                    goto INSN_184B27D2B
                                                endif

		                                        if (length2 != 0)

		                                            INSN_184B27D2B:
		                                            ulong local60 = 0

		                                            [instruction error - managed method being called is null]

		                                            [instruction error - managed method being called is null]

		                                            if (length2 == 0)
                                                        goto INSN_184B27BF4
                                                    endif

		                                            System.Boolean boolean11 = this.HasComponent<ProjectM.Team>()

		                                            if (boolean11 != False)

		                                                ProjectM.Team componentData9 = .GetComponentData<ProjectM.Team>()
		                                                  = componentData9.

		                                                System.Boolean boolean12 = this.HasComponent<ProjectM.Team>()

		                                                if (boolean12 != False)

		                                                    ProjectM.Team componentData10 = .GetComponentData<ProjectM.Team>()
		                                                      = componentData10.

		                                                    System.Boolean boolean13 = this.TryGetFaction()

		                                                    if (boolean13 == False)
                                                                goto INSN_184B27E84
                                                            endif

		                                                    System.Boolean boolean14 = this.TryGetFaction()

		                                                    if (boolean14 == False)
                                                                goto INSN_184B27E84
                                                            endif

		                                                    System.Boolean boolean15 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		                                                    System.Boolean boolean16 = ProjectM.GameplayConditionChecker.DoBoolCheck()
		                                                endwhile
                                                        
		                                                goto INSN_184B27BF4
                                                        

		                                                System.Boolean isAllies = .IsAllies()

		                                                System.Boolean boolean17 = ProjectM.GameplayConditionChecker.DoBoolCheck()
		                                                isAllies = isSame

		                                                System.Boolean boolean18 = this.HasComponent<ProjectM.Health>()

		                                                if (boolean18 != False)
		                                                    isAllies = isSame

		                                                    System.Boolean boolean19 = this.HasComponent<ProjectM.Dead>()
		                                                    System.Boolean local89 = boolean19 == False

		                                                    System.Boolean boolean20 = ProjectM.GameplayConditionChecker.DoBoolCheck()

		                                                    [instruction error - managed method being called is null]

		                                                    System.Boolean boolean21 = ProjectM.GameplayConditionChecker.DoBoolCheck()
		                                                    boolean20 = isSame

		                                                    System.Boolean boolean22 = this.HasComponent<ProjectM.BloodConsumeSource>()

		                                                    if (boolean22 != False)

		                                                        ProjectM.BloodConsumeSource componentData11 = .GetComponentData<ProjectM.BloodConsumeSource>()

		                                                        System.Boolean boolean23 = this.HasComponent<ProjectM.Door>()

		                                                        if (boolean23 != False)

		                                                            ProjectM.Door componentData12 = .GetComponentData<ProjectM.Door>()
		                                                            System.Boolean denyManualCloseDoor = componentData12.DenyManualCloseDoor

		                                                            if (constant211 == 0)
                                                                        goto INSN_184B27BF4
                                                                    endif
		                                                            System.Boolean local101 =  == constant170

		                                                            System.Boolean boolean24 = ProjectM.GameplayConditionChecker.DoBoolCheck()
		                                                            local101 = isSame

		                                                            System.Boolean boolean25 = this.HasComponent<ProjectM.CharmSource>()
		                                                            local101 = boolean25

		                                                            System.Boolean boolean26 = ProjectM.GameplayConditionChecker.DoBoolCheck()

		                                                            System.Boolean boolean27 = this.HasComponent<ProjectM.ControlledBy>()

		                                                            if (boolean27 != False)

		                                                                ProjectM.ControlledBy componentData13 = this.GetComponentData<ProjectM.ControlledBy>()
		                                                                ProjectM.SyncedServerDebugSettings serverDebugSettings = this.ServerDebugSettings
		                                                                System.Boolean allWaypointsUnlocked = this.ServerDebugSettings.AllWaypointsUnlocked
		                                                                System.Boolean everyoneIsAdmin = this.ServerDebugSettings.EveryoneIsAdmin
		                                                                System.Boolean _Initialized = this.ServerDebugSettings._Initialized

		                                                                System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()
		                                                                isSame = isWaypointUnlocked

		                                                                if (isSame == False)

		                                                                    if (isWaypointUnlocked != False)
                                                                                goto INSN_184B27BF4
                                                                            endif

		                                                                    System.Boolean boolean28 = this.HasComponent<ProjectM.UserOwner>()

		                                                                    if (boolean28 != False)

		                                                                        System.Boolean boolean29 = this.HasComponent<ProjectM.ControlledBy>()

		                                                                        if (boolean29 != False)

		                                                                            ProjectM.ControlledBy componentData14 = this.GetComponentData<ProjectM.ControlledBy>()

		                                                                            ProjectM.UserOwner componentData15 = .GetComponentData<ProjectM.UserOwner>()
		                                                                              = componentData15.

		                                                                            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		                                                                            [instruction error - managed method being called is null]

		                                                                            System.Boolean boolean30 = this.HasComponent<ProjectM.UserOwner>()

		                                                                            if (boolean30 != False)

		                                                                                ProjectM.UserOwner componentData16 = .GetComponentData<ProjectM.UserOwner>()
		                                                                                  = componentData16.

		                                                                                Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		                                                                                ulong local128 = 0

		                                                                                [instruction error - managed method being called is null]

		                                                                                [instruction error - managed method being called is null]

		                                                                                System.Boolean boolean31 = this.HasComponent<ProjectM.RespawnPoint>()

		                                                                                if (boolean31 != False)

		                                                                                    ProjectM.RespawnPoint componentData17 = .GetComponentData<ProjectM.RespawnPoint>()
		                                                                                    ProjectM.PrefabGUID spawnSleepingBuff = componentData17.SpawnSleepingBuff
		                                                                                    System.Int32 version = componentData17.RespawnPointOwner._Entity.Version

		                                                                                    System.Boolean boolean32 = .TryGetSyncedEntity(local7) //(Entity& entity)

		                                                                                    System.Boolean boolean33 = ProjectM.InventoryUtilities.TryGetInventory()

		                                                                                    if (boolean33 != False)

		                                                                                        if ( <= isSame)
                                                                                                    goto INSN_184B282F7
                                                                                                endif

		                                                                                        [instruction error - managed method being called is null]

		                                                                                        if (local8 == 0)
                                                                                                    goto INSN_184B282E6
                                                                                                endif

		                                                                                        INSN_184B282E6:
		                                                                                        isSame += 1

		                                                                                        INSN_184B282F7:

		                                                                                        System.Boolean boolean34 = ProjectM.GameplayConditionChecker.DoIntCheck()

		                                                                                        System.Boolean boolean35 = this.HasComponent<ProjectM.AttachedBuffer>()

		                                                                                        if (boolean35 != False)

		                                                                                            Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = .GetBuffer<ProjectM.AttachedBuffer>()

		                                                                                            System.Int32 length3 = .Length

		                                                                                            if (length3 <= 0)
                                                                                                        goto INSN_184B283ED
                                                                                                    endif

		                                                                                            T item2 = .Item
		                                                                                              = .

		                                                                                            System.Boolean boolean36 = this.HasComponent<ProjectM.PrefabGUID>()

		                                                                                            if (boolean36 == False)
                                                                                                        goto INSN_184B283CF
                                                                                                    endif

		                                                                                            System.Boolean boolean37 = this.HasComponent<ProjectM.MountBuff>()

		                                                                                            if (boolean37 != False)
                                                                                                        goto INSN_184B27D48
                                                                                                    endif

		                                                                                            INSN_184B283CF:
		                                                                                            isSame += 1

		                                                                                            System.Int32 length4 = .Length

		                                                                                            INSN_184B283ED:

		                                                                                            System.Boolean boolean38 = this.HasComponent<ProjectM.AttachedBuffer>()

		                                                                                            if (boolean38 != False)

		                                                                                                Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer3 = .GetBuffer<ProjectM.AttachedBuffer>()

		                                                                                                System.Int32 length5 = .Length

		                                                                                                if (length5 <= 0)
                                                                                                            goto INSN_184B27D02
                                                                                                        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean HasBlockFeedBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity conditionalTarget, ProjectM.GameplayCondition& data)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(conditionalTarget) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        System.Boolean boolean2 = .HasComponent<ProjectM.BlockFeedBuff>()

		        if (boolean2 != False)
                    goto INSN_184B2B4F3
                endif
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local12 = 0
		    return local12

		    INSN_184B2B4F3:
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean CanBeConsumed(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity conditionalTarget, ProjectM.GameplayCondition& data)

		System.Boolean boolean = .HasComponent<ProjectM.BloodConsumeSource>(conditionalTarget) //(Entity entity)

		if (boolean != False)

		    ProjectM.BloodConsumeSource componentData = .GetComponentData<ProjectM.BloodConsumeSource>()
		    System.Boolean canBeConsumed = componentData.CanBeConsumed
		    return canBeConsumed
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean DoFloatCheck(ProjectM.GameplayCondition& data, System.Single v)
		ProjectM.ConditionTypes conditionType = data.ConditionType

		if (conditionType <= 5)
		     += constant2

		    if (conditionType == 5)
                goto INSN_184B2B328
            endif
		endif
        
		ulong local3 = 0
		return local3
		return local3
		return local3
		System.Single floatValue = data.FloatValue
		return local3
		System.Single floatValue2 = data.FloatValue
		return local3

		if (floatValue2 != v)

		    INSN_184B2B328:
		    System.Int64 local6 = 1
		    return local6
		     += 8
		     += 20
		     += 32
		     += 204



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean DoIntCheck(ProjectM.GameplayCondition& data, System.Int32 v)
		ProjectM.ConditionTypes conditionType = data.ConditionType

		if (conditionType <= 5)
		    il2cppMethodInfo += constant2
		    System.Boolean local3 = v == data.IntValue
		    return local3
		    System.Boolean local4 = v > data.IntValue
		    return local4
		    System.Boolean local5 = v <= data.IntValue
		    return local5
		    System.Boolean local6 = v < data.IntValue
		    return local6
		    System.Boolean local7 = v <= data.IntValue
		    return local7
		    System.Boolean local8 = v != data.IntValue
		    return local8
		endif
        
		ulong local9 = 0
		return local9
		local9 += 121
		local9 += 132
		local9 += 143
		local9 += 154
		local9 += 165
		local9 += 204



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean DoBoolCheck(ProjectM.GameplayCondition& data, System.Boolean v)
		ProjectM.ConditionTypes conditionType = data.ConditionType

		if (conditionType == 0)
		    System.Boolean local3 = v == data.BoolValue
		    return local3
		endif
        

		if (conditionType != 5)
            goto INSN_184B2B288
        endif
		System.Boolean local4 = v != data.BoolValue
		return local4

		INSN_184B2B288:

		UnityEngine.Debug.LogError("DoBoolCheck has invalid ConditionType. Only Equals and NotEquals are supported for bool checks.") //(Object message)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	static System.Boolean IsWounded(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity conditionalTarget)

		System.Boolean boolean = .HasComponent<ProjectM.WoundedConstants>(conditionalTarget) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Health>(conditionalTarget) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Health componentData = .GetComponentData<ProjectM.Health>()

		        [instruction error - managed method being called is null]

		        ProjectM.WoundedConstants componentData2 = .GetComponentData<ProjectM.WoundedConstants>()
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		          = componentData2.
		        return componentData2
		    endif
            
		    ulong local10 = 0
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayConditionChecker
	System.Boolean TryGetFaction(Unity.Entities.Entity entity, ProjectM.Faction& result)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.FactionReference>()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity item = .Item

		    ProjectM.Faction componentData = this.GetComponentData<ProjectM.Faction>(item) //(Entity entity)
		    result.Data = componentData
		    return True
		endif
        
		ulong local8 = 0
		result.Data = local8
		return local8


