Type: ProgressionUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void UpdateUnlockedBuffers(Unity.Entities.Entity progressionEntity, Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgressionElements, ProjectM.ProgressionUtility/UpdateUnlockedJobData& jobData)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> userFromEntity = jobData.UserFromEntity
		Unity.Entities.LookupCache m_Cache = jobData.UserFromEntity.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attached> attachedFromEntity = jobData.AttachedFromEntity
		Unity.Entities.LookupCache m_Cache2 = jobData.AttachedFromEntity.m_Cache

		T item = .Item

		T item2 = .Item
		  = .

		ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void UpdateUnlockedBuffers(Unity.Entities.Entity progressionEntity, Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgressionElements, ProjectM.Shared.UserContentFlags userContentFlags, ProjectM.ProgressionUtility/UpdateUnlockedJobData& jobData)
		System.Int32 local4 = userContentFlags.value__
		ulong local5 = 0
		ulong local6 = 0
		  = jobData.

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		  = jobData.

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		  = jobData.

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		  = jobData.

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		  = jobData.

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		System.Int32 length = unlockedProgressionElements.Length

		if (length > 0)

		    ProjectM.UnlockedProgressionElement item6 = unlockedProgressionElements.Item
		    ProjectM.PrefabGUID local21 = item6.UnlockedPrefab
		    ProjectM.PrefabGUID local22 = item6.UnlockedPrefab

		    System.Boolean boolean = unlockedProgressionElements.TryGetValue(local21, local6) //(TKey key, TValue& item)

		    if (boolean != False)
		          = jobData.

		        System.Boolean boolean2 = unlockedProgressionElements.HasComponent(local6) //(Entity entity)

		        if (boolean2 != False)
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> item7 = unlockedProgressionElements.Item

		            System.Int32 length2 = unlockedProgressionElements.Length

		            if (length2 > 0)

		                ProjectM.ProgressionBookBlueprintElement item8 = unlockedProgressionElements.Item
		                ProjectM.PrefabGUID local31 = item8.Blueprint

		                [instruction error - managed method being called is null]

		                System.Int32 int32 = .Add(item8) //(T elem)
		                local6 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		              = jobData.

		            System.Boolean boolean3 = unlockedProgressionElements.HasComponent(local6) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_184828A25
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> item9 = unlockedProgressionElements.Item

		            System.Int32 length4 = unlockedProgressionElements.Length

		            if (length4 <= 0)
                        goto INSN_184828A25
                    endif

		            ProjectM.TechUnlockBlueprintBuffer item10 = unlockedProgressionElements.Item
		            ProjectM.PrefabGUID local41 = item10.Guid

		            [instruction error - managed method being called is null]

		            System.Int32 int322 = .Add(item10) //(T elem)
		            local6 += 1

		            System.Int32 length5 = .Length

		            INSN_184828A25:
		              = jobData.

		            System.Boolean boolean4 = .HasComponent(local6) //(Entity entity)

		            if (boolean4 == False)
                        goto INSN_184828B15
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<T> item11 = .Item

		            System.Int32 length6 = .Length

		            if (length6 <= 0)
                        goto INSN_184828B15
                    endif

		            ProjectM.ProgressionBookRecipeElement item12 = .Item
		            ProjectM.PrefabGUID local51 = item12.Recipe

		            [instruction error - managed method being called is null]

		            System.Int32 int323 = .Add(item12) //(T elem)
		            local6 += 1

		            System.Int32 length7 = .Length

		            INSN_184828B15:
		              = jobData.

		            System.Boolean boolean5 = .HasComponent(local6) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_184828C15
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<T> item13 = .Item

		            System.Int32 length8 = .Length

		            if (length8 <= 0)
                        goto INSN_184828C15
                    endif

		            ProjectM.TechUnlockRecipeBuffer item14 = .Item
		            ProjectM.PrefabGUID local61 = item14.Guid

		            [instruction error - managed method being called is null]

		            System.Int32 int324 = .Add(item14) //(T elem)
		            local6 += 1

		            System.Int32 length9 = .Length

		            INSN_184828C15:
		              = jobData.

		            System.Boolean boolean6 = .HasComponent(local6) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_184828D14
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<T> item15 = .Item

		            System.Int32 length10 = .Length

		            if (length10 <= 0)
                        goto INSN_184828D14
                    endif

		            ProjectM.ProgressionBookShapeshiftElement item16 = .Item
		            ProjectM.PrefabGUID local71 = item16.Shapeshift

		            [instruction error - managed method being called is null]

		            System.Int32 int325 = local71.Add(item16) //(T elem)
		            local6 += 1

		            System.Int32 length11 = local71.Length

		            INSN_184828D14:
		              = jobData.

		            System.Boolean boolean7 = local71.HasComponent(local6) //(Entity entity)

		            if (boolean7 == False)
                        goto INSN_184828E15
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<T> item17 = local71.Item

		            System.Int32 length12 = local71.Length

		            if (length12 <= 0)
                        goto INSN_184828E15
                    endif

		            ProjectM.TechUnlockAbilityBuffer item18 = local71.Item

		            System.Int32 int326 = local71.Add(item18) //(T elem)
		            local6 += 1

		            System.Int32 length13 = local71.Length

		            INSN_184828E15:
		              = jobData.

		            System.Boolean boolean8 = local71.HasComponent(local6) //(Entity entity)

		            if (boolean8 == False)
                        goto INSN_184828F05
                    endif
		              = jobData.

		            Unity.Entities.DynamicBuffer`1<T> item19 = local71.Item

		            System.Int32 length14 = local71.Length

		            if (length14 <= 0)
                        goto INSN_184828F05
                    endif

		            ProjectM.TechUnlockPassiveBuffer item20 = local71.Item

		            System.Int32 int327 = local71.Add(local6) //(T elem)
		            local6 += 1

		            System.Int32 length15 = local71.Length

		            INSN_184828F05:

		            System.Boolean boolean9 = local71.HasComponent(local6) //(Entity entity)

		            if (boolean9 == False)
                        goto INSN_184828F5A
                    endif

		            System.Int32 int328 = local71.Add(local22) //(T elem)

		            INSN_184828F5A:

		            System.Boolean boolean10 = local71.HasComponent(local6) //(Entity entity)

		            if (boolean10 == False)
                        goto INSN_184828FAF
                    endif
		            System.Int32 local98 = local22.GuidHash

		            [instruction error - managed method being called is null]

		            System.Int32 int329 = .Add(boolean10) //(T elem)

		            INSN_184828FAF:

		            System.Boolean boolean11 = .HasComponent(local6) //(Entity entity)

		            if (boolean11 == False)
                        goto INSN_184829004
                    endif
		            System.Int32 local104 = local22.GuidHash

		            [instruction error - managed method being called is null]

		            System.Int32 int3210 = .Add(boolean11) //(T elem)
		        endif
                
		        local6 += 1

		        System.Int32 length16 = unlockedProgressionElements.Length
		    endif
            

		    System.Int32 length17 = .Length
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap = jobData.ProgressionDependencyMap

		    ProjectM.UnlockedBlueprintElement item21 = .Item
		    ProjectM.PrefabGUID local111 = item21.UnlockedBlueprint

		    System.Boolean boolean12 = .TryGetFirstValue()

		    if (boolean12 == False)
                goto INSN_1848290ED
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int3211 = .Add(boolean12) //(T elem)
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap2 = jobData.ProgressionDependencyMap

		    System.Boolean boolean13 = .TryGetNextValue()

		    if (boolean13 != False)
                goto INSN_1848290A3
            endif

		    INSN_1848290ED:

		    System.Int32 length18 = .Length
		    length17 = length18
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap3 = jobData.ProgressionDependencyMap

		    ProjectM.UnlockedRecipeElement item22 = .Item
		    ProjectM.PrefabGUID local121 = item22.UnlockedRecipe

		    System.Boolean boolean14 = .TryGetFirstValue()

		    if (boolean14 == False)
                goto INSN_1848291AD
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int3212 = .Add(boolean14) //(T elem)
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap4 = jobData.ProgressionDependencyMap

		    System.Boolean boolean15 = .TryGetNextValue()

		    if (boolean15 != False)
                goto INSN_184829163
            endif

		    INSN_1848291AD:

		    System.Int32 length19 = .Length
		    length17 = length19
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap5 = jobData.ProgressionDependencyMap

		    ProjectM.UnlockedShapeshiftElement item23 = .Item
		    ProjectM.PrefabGUID local131 = item23.UnlockedShapeshift

		    System.Boolean boolean16 = .TryGetFirstValue()

		    if (boolean16 == False)
                goto INSN_184829256
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int3213 = local6.Add(boolean16) //(T elem)
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap6 = jobData.ProgressionDependencyMap

		    System.Boolean boolean17 = .TryGetNextValue()

		    if (boolean17 != False)
                goto INSN_184829211
            endif

		    INSN_184829256:

		    System.Int32 length20 = .Length

		    if (length20 <= 0)
                goto INSN_1848292F9
            endif

		    ProjectM.UnlockedBlueprintElement item24 = .Item
		    ProjectM.PrefabGUID local140 = item24.UnlockedBlueprint

		    System.Boolean boolean18 = .TryGetValue(local140, local6) //(TKey key, TValue& item)

		    System.Boolean boolean19 = ProjectM.UserContentUtility.HasUnlocked()

		    .set_Item(local6, item24) //(Int32 index, T value)
		    local6 += 1

		    System.Int32 length21 = .Length

		    INSN_1848292F9:

		    System.Int32 length22 = .Length

		    if (length22 <= 0)
                goto INSN_18482938A
            endif

		    ProjectM.UnlockedRecipeElement item25 = .Item
		    ProjectM.PrefabGUID local148 = item25.UnlockedRecipe

		    System.Boolean boolean20 = .TryGetValue(local148, local6) //(TKey key, TValue& item)

		    System.Boolean boolean21 = ProjectM.UserContentUtility.HasUnlocked()

		    .set_Item(local6, item25) //(Int32 index, T value)
		    local6 += 1

		    System.Int32 length23 = .Length

		    INSN_18482938A:

		    System.Int32 length24 = .Length

		    if (length24 <= 0)
                goto INSN_184829428
            endif

		    ProjectM.UnlockedShapeshiftElement item26 = .Item



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Int32 GetUnlockedAbilityCount(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity progressionEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent<ProjectM.UnlockedAbilityElement>(progressionEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer = .GetBuffer<ProjectM.UnlockedAbilityElement>()

		    System.Int32 length = .Length
		    return length
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean HasUnlockedShapeshift(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity user, ProjectM.PrefabGUID shapeShift, ProjectM.ProgressionUtility/ProgressionNotUnlockedReason& notUnlockedReason)
		System.Int32 local5 = shapeShift.GuidHash

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		if (constant10 == 0)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (boolean != False)

		        System.Boolean boolean2 = .TryGetSyncedEntity(user) //(Entity& entity)

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent<ProjectM.UnlockedShapeshiftElement>(user) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedShapeshiftElement> buffer = .GetBuffer<ProjectM.UnlockedShapeshiftElement>(user) //(Entity entity)
		                ulong local14 = 0

		                System.Int32 length = .Length

		                if (length > 0)

		                    ProjectM.UnlockedShapeshiftElement item = .Item
		                    ProjectM.PrefabGUID local18 = item.UnlockedShapeshift

		                    [instruction error - managed method being called is null]

		                    if (item != 0)
                                goto INSN_184827506
                            endif
		                    local14 += 1

		                    System.Int32 length2 = local18.Length
		                endif
                        

		                INSN_184827506:
		                System.Int32 local21 = user.Index

		                ProjectM.UnlockedShapeshiftElement item2 = .Item
		                System.Boolean local23 = item2 != 0
		            else
		            else
		            endif
                    
		            return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean TryGetProgressionEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity user, Unity.Entities.Entity& progressionEntity)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>(entityManager, user, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(progressionEntity) //(Entity& entity)
		    return boolean2
		endif
        
		ulong local7 = 0
		progressionEntity.Index = local7
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean TryGetProgressionEntity(Unity.Entities.Entity user, Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper> getProgressionMapper, Unity.Entities.Entity& progressionEntity)
		ulong local3 = 0

		System.Boolean boolean = getProgressionMapper.HasComponent(user) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    System.Boolean boolean2 = .TryGetSyncedEntity(progressionEntity) //(Entity& entity)
		    return boolean2
		endif
        
		ulong local8 = 0
		progressionEntity.Index = local8
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean TryGetDiscoveredMapZones(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity user, Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>& result)
		ulong local4 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> buffer = .GetBuffer<ProjectM.Network.DiscoveredMapZoneElement>()
		        result.m_Buffer = constant23
		        return True
		    endif
            
		    ulong local9 = 0
		    result.m_Buffer = local9
		    result. = local9
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean HasDiscoveredMapZone(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity user, ProjectM.Terrain.MapZoneId zoneId)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>(entityManager, user, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> buffer = .GetBuffer<ProjectM.Network.DiscoveredMapZoneElement>()

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item
		            System.Byte zoneIndex = zoneId.ZoneIndex
		              = .

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_184826A9B
                    endif
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local15 = 0
		        return local15

		        INSN_184826A9B:
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean HasDiscoveredMapZone(ProjectM.Terrain.MapZoneId zoneId, Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZones)
		ulong local2 = 0

		System.Int32 length = discoveredMapZones.Length

		if (length > 0)

		    T item = .Item
		    System.Byte zoneIndex = zoneId.ZoneIndex
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_184826896
            endif
		    local2 += 1

		    System.Int32 length2 = discoveredMapZones.Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_184826896:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean HasUnlockedProgression(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity progressionEntity, ProjectM.PrefabGUID progression)
		System.Int32 local4 = progression.GuidHash
		ulong local5 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		System.Boolean boolean = .HasComponent<ProjectM.UnlockedProgressionElement>(progressionEntity) //(Entity entity)
		ulong local10 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>(progressionEntity) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.UnlockedProgressionElement item = .Item
		        ProjectM.PrefabGUID local16 = item.UnlockedPrefab

		        [instruction error - managed method being called is null]

		        if (item == 0)
		            local10 += 1

		            System.Int32 length2 = .Length
		        else
		        endif
                

		        System.Boolean boolean2 = local16.HasComponent<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_184826DA9
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer2 = local16.GetBuffer<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_184826DA9
                endif

		        ProjectM.UnlockedRecipeElement item2 = .Item
		        ProjectM.PrefabGUID local24 = item2.UnlockedRecipe

		        [instruction error - managed method being called is null]

		        if (item2 != 0)
                    goto INSN_184826DA2
                endif
		        local10 += 1

		        System.Int32 length4 = .Length

		        INSN_184826DA2:

		        INSN_184826DA9:

		        System.Boolean boolean3 = .HasComponent<ProjectM.UnlockedBlueprintElement>(progressionEntity) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_184826E48
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer3 = .GetBuffer<ProjectM.UnlockedBlueprintElement>(progressionEntity) //(Entity entity)

		        System.Int32 length5 = .Length

		        if (length5 <= 0)
                    goto INSN_184826E48
                endif

		        ProjectM.UnlockedBlueprintElement item3 = .Item
		        ProjectM.PrefabGUID local31 = item3.UnlockedBlueprint

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_184826E40
                endif
		        local10 += 1

		        System.Int32 length6 = local31.Length

		        INSN_184826E40:

		        INSN_184826E48:

		        System.Boolean boolean4 = local31.HasComponent<ProjectM.UnlockedShapeshiftElement>(progressionEntity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_184826EDD
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedShapeshiftElement> buffer4 = local31.GetBuffer<ProjectM.UnlockedShapeshiftElement>(progressionEntity) //(Entity entity)

		        System.Int32 length7 = local31.Length

		        if (length7 <= 0)
                    goto INSN_184826EDD
                endif

		        ProjectM.UnlockedShapeshiftElement item4 = local31.Item
		        ProjectM.PrefabGUID local38 = item4.UnlockedShapeshift

		        [instruction error - managed method being called is null]

		        if (item4 != 0)
                    goto INSN_184826EDA
                endif
		        local10 += 1

		        System.Int32 length8 = local38.Length

		        INSN_184826EDA:

		        INSN_184826EDD:

		        System.Boolean boolean5 = local38.HasComponent<ProjectM.UnlockedPassiveElement>(progressionEntity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_184826F6D
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedPassiveElement> buffer5 = local38.GetBuffer<ProjectM.UnlockedPassiveElement>(progressionEntity) //(Entity entity)

		        System.Int32 length9 = local38.Length

		        if (length9 <= 0)
                    goto INSN_184826F6D
                endif

		        ProjectM.UnlockedPassiveElement item5 = local38.Item
		        ProjectM.PrefabGUID local45 = item5.UnlockedPassive

		        [instruction error - managed method being called is null]

		        if (item5 != 0)
                    goto INSN_184826F6A
                endif
		        local10 += 1

		        System.Int32 length10 = local45.Length

		        INSN_184826F6A:

		        INSN_184826F6D:

		        System.Boolean boolean6 = local45.HasComponent<ProjectM.UnlockedAbilityElement>(progressionEntity) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_184827000
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer6 = local45.GetBuffer<ProjectM.UnlockedAbilityElement>(progressionEntity) //(Entity entity)

		        System.Int32 length11 = local45.Length

		        if (length11 <= 0)
                    goto INSN_184827000
                endif

		        ProjectM.UnlockedAbilityElement item6 = local45.Item
		        ProjectM.PrefabGUID local52 = item6.UnlockedAbility

		        [instruction error - managed method being called is null]

		        if (item6 != 0)
                    goto INSN_184826FFD
                endif
		        local10 += 1

		        System.Int32 length12 = local52.Length

		        INSN_184826FFD:

		        INSN_184827000:

		        if (constant28 != 0)
                    goto INSN_184827037
                endif

		        if (1 != 0)
                    goto INSN_184827037
                endif
		        ulong local54 = 0
		        return local54

		        INSN_184827037:
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean HasUnlockedRecipeForItem(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity progressionEntity, ProjectM.PrefabGUID item, System.Nullable`1<ProjectM.RecipeData>& recipeData)
		System.Int32 local5 = item.GuidHash
		ulong local6 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin

		System.Boolean boolean = everyoneIsAdmin.HasComponent<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer = everyoneIsAdmin.GetBuffer<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)
		    ulong local14 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.UnlockedRecipeElement item = .Item
		        ProjectM.PrefabGUID local19 = item.UnlockedRecipe

		        TValue item2 = .Item

		        System.Boolean boolean2 = .HasComponent<ProjectM.RecipeOutputBuffer>(local14) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer2 = .GetBuffer<ProjectM.RecipeOutputBuffer>(local14) //(Entity entity)
		            ulong local23 = 0

		            System.Int32 length2 = .Length

		            if (length2 > 0)

		                ProjectM.RecipeOutputBuffer item3 = .Item
		                ProjectM.PrefabGUID local28 = item3.Guid

		                [instruction error - managed method being called is null]

		                if (item3 != 0)
                            goto INSN_1848272D2
                        endif
		                local23 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		            local14 += 1

		            System.Int32 length4 = .Length
		        endwhile
                
		        goto INSN_184827341
                
		        ulong local31 = 0
		        length4.m_value = local31
		        length4. = local31
		        length4. = local31
		        length4. = local31

		        if ( != 0)
                    goto INSN_184827328
                endif

		        INSN_1848272D2:
		        ulong local33 = 0

		        ..ctor()

		        INSN_184827328:
		        return True

		        INSN_184827341:
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void GetMappedShapeshiftAbilities(Unity.Collections.NativeList`1<ProjectM.PrefabGUID>& output, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.GameDataSystem gameDataSystem)
		ulong local4 = 0

		output.Clear()

		ProjectM.Network.User componentData = output.GetComponentData<ProjectM.Network.User>()
		ulong local6 = 0
		ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		  = componentData.
		System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		  = componentData.

		ProjectM.PrefabGUID mappedShapeshiftAbility = ProjectM.ProgressionUtility.GetMappedShapeshiftAbility()

		output.Add()
		local6 += 1

		Unity.Entities.DynamicBuffer`1<ProjectM.ShapeshiftAbility> buffer = .GetBuffer<ProjectM.ShapeshiftAbility>()
		ulong local16 = 0

		System.Int32 length = output.Length

		if (length > 0)

		    ProjectM.PrefabGUID item = output.Item

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        ProjectM.PrefabGUID item2 = output.Item
		        System.Int32 local22 = item2.GuidHash

		        System.Boolean boolean = ProjectM.ProgressionUtility.HasUnlockedShapeshift()

		        if (boolean != False)
                    goto INSN_1848264C7
                endif
		    endif
            
		    ulong local25 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_184826476
            endif

		    ProjectM.ShapeshiftAbility item3 = .Item
		    ProjectM.PrefabGUID local28 = item3.ShapeshiftAbilityId
		    ulong local29 = 0

		    System.Int32 length3 = output.Length

		    if (length3 <= 0)
                goto INSN_184826406
            endif

		    ProjectM.PrefabGUID item4 = output.Item
		    System.Int32 local33 = local28.GuidHash
		    System.Int32 local34 = item4.GuidHash

		    [instruction error - managed method being called is null]

		    if (item4 != 0)
                goto INSN_184826459
            endif
		    local29 += 1

		    System.Int32 length4 = output.Length

		    INSN_184826406:
		    System.Int32 local37 = local28.GuidHash

		    System.Boolean boolean2 = ProjectM.ProgressionUtility.HasUnlockedShapeshift()

		    if (boolean2 != False)
                goto INSN_184826503
            endif

		    INSN_184826459:
		    local25 += 1

		    System.Int32 length5 = .Length

		    INSN_184826476:
		    ulong local40 = 0

		    [instruction error - managed method being called is null]

		    ProjectM.ProgressionUtility.SetMappedShapeshiftAbility()

		    INSN_1848264C7:
		    local16 += 1

		    System.Int32 length6 = output.Length
		endif
        
		return

		INSN_184826503:

		output.set_Item(local16, local6) //(Int32 index, T value)



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static ProjectM.PrefabGUID GetMappedShapeshiftAbility(System.Int32 slot, ProjectM.Network.User user)

		System.String string = System.String.Format("SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)
		ulong local6 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt(string, local6) //(String key, Int32 defaultValue)
		return int



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void ClearMappedShapeshiftAbilities(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.GameDataSystem gameDataSystem)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		ProjectM.ProgressionUtility.SetMappedShapeshiftAbility()
		local3 += 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.String GetShapeshiftSettingsKey(System.Int32 slot, ProjectM.Network.User user)

		System.String string = System.String.Format("SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void SetMappedShapeshiftAbility(System.Int32 slot, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID prefabGuid, System.Boolean clearPrevious)

		if (constant2 == 0)
		endif
        
		ulong local6 = 0

		ProjectM.Network.User componentData = slot.GetComponentData<ProjectM.Network.User>()
		ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		  = componentData.
		System.Byte byte0002 = componentData.CharacterName.bytes.offset0032.byte0002
		  = componentData.
		  = componentData.
		  = componentData.
		System.Byte byte0050 = componentData.CharacterName.bytes.byte0050

		System.String string = System.String.Format("SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}", "SHAPESHIFT_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)

		ProjectM.PrefabGUID mappedShapeshiftAbility = ProjectM.ProgressionUtility.GetMappedShapeshiftAbility()
		ulong local23 = 0
		System.Int32 local24 = mappedShapeshiftAbility.GuidHash

		[instruction error - managed method being called is null]
		ulong local25 = 0

		if (local23 == 0)
            goto INSN_184827C71
        endif
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		ProjectM.ProgressionUtility.GetMappedShapeshiftAbilities()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_184827C69
        endif

		ProjectM.PrefabGUID item = .Item
		System.Int32 local29 = item.GuidHash

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_184827C4C
        endif

		ProjectM.ProgressionUtility.SetMappedShapeshiftAbility()

		INSN_184827C4C:
		local25 += 1

		System.Int32 length2 = .Length

		INSN_184827C69:

		INSN_184827C71:

		UnityEngine.PlayerPrefs.SetInt()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void GetMappedEmoteAbilities(Unity.Collections.NativeList`1<ProjectM.PrefabGUID>& output, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.GameDataSystem gameDataSystem)
		ulong local4 = 0

		output.Clear()

		ProjectM.Network.User componentData = output.GetComponentData<ProjectM.Network.User>()
		ulong local6 = 0
		ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		  = componentData.
		System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		  = componentData.

		ProjectM.PrefabGUID mappedEmoteAbility = ProjectM.ProgressionUtility.GetMappedEmoteAbility()

		output.Add()
		local6 += 1

		Unity.Entities.DynamicBuffer`1<ProjectM.EmoteAbility> buffer = .GetBuffer<ProjectM.EmoteAbility>()
		ulong local16 = 0

		System.Int32 length = output.Length

		if (length > 0)

		    ProjectM.PrefabGUID item = output.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
		        ulong local21 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            ProjectM.EmoteAbility item2 = .Item
		            ProjectM.PrefabGUID local24 = item2.EmoteAbilityId
		            ulong local25 = 0

		            System.Int32 length3 = output.Length

		            if (length3 > 0)

		                ProjectM.PrefabGUID item3 = output.Item
		                System.Int32 local29 = local24.GuidHash
		                System.Int32 local30 = item3.GuidHash

		                [instruction error - managed method being called is null]

		                if (item3 != 0)
                            goto INSN_184825ED7
                        endif
		                local25 += 1

		                System.Int32 length4 = output.Length
		            endif
                    
		            System.Int32 local32 = local24.GuidHash

		            output.set_Item(local16, local32) //(Int32 index, T value)

		            INSN_184825ED7:
		            local21 += 1

		            System.Int32 length5 = .Length
		        endif
                
		        ulong local36 = 0

		        [instruction error - managed method being called is null]

		        ProjectM.ProgressionUtility.SetMappedEmoteAbility()
		    endif
            
		    local16 += 1

		    System.Int32 length6 = output.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static ProjectM.PrefabGUID GetMappedEmoteAbility(System.Int32 slot, ProjectM.Network.User user)

		System.String string = System.String.Format("EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)
		ulong local6 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt(string, local6) //(String key, Int32 defaultValue)
		return int



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.String GetEmoteSettingsKey(System.Int32 slot, ProjectM.Network.User user)

		System.String string = System.String.Format("EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void SetMappedEmoteAbility(System.Int32 slot, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID prefabGuid, System.Boolean clearPrevious)
		ulong local6 = 0

		ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		  = componentData.
		System.Byte byte0002 = componentData.CharacterName.bytes.offset0032.byte0002
		  = componentData.
		  = componentData.
		  = componentData.
		System.Byte byte0050 = componentData.CharacterName.bytes.byte0050

		System.String string = System.String.Format("EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}", "EMOTE_SLOT_{0}_USER_{1}") //(String format, Object arg0, Object arg1)

		ProjectM.PrefabGUID mappedEmoteAbility = ProjectM.ProgressionUtility.GetMappedEmoteAbility()
		ulong local23 = 0
		System.Int32 local24 = mappedEmoteAbility.GuidHash

		[instruction error - managed method being called is null]
		ulong local25 = 0

		if (local23 != 0)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    ProjectM.ProgressionUtility.GetMappedEmoteAbilities()

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.PrefabGUID item = .Item
		        System.Int32 local29 = item.GuidHash

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            ProjectM.ProgressionUtility.SetMappedEmoteAbility()
		        endif
                
		        local25 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        

		UnityEngine.PlayerPrefs.SetInt(string, local23) //(String key, Int32 value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean AlwaysUnlocked(ProjectM.RecipeData& recipeData, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap)

		System.Boolean boolean = progressionDependencyMap.TryGetValue()

		if (boolean == False)
		    System.Boolean alwaysUnlocked = recipeData.AlwaysUnlocked
		    return alwaysUnlocked
		endif
        

		Unity.Entities.Entity item = prefabLookupMap.Item

		ProjectM.RecipeData componentData = .GetComponentData<ProjectM.RecipeData>()
		return constant17



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Boolean UserOwnsRequiredContent(ProjectM.RecipeData& recipeData, ProjectM.Shared.UserContentFlags userContentFlags, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> userContentDependencies)
		System.Int32 local3 = userContentFlags.value__

		System.Boolean boolean = userContentDependencies.TryGetValue()

		if (boolean != False)
		    System.Boolean local7 = local5 == 
		    return local7
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility
	static System.Void .cctor()
		. = 8
		. = 8
		return


