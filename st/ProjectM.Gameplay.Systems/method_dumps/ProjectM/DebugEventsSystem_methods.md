Type: DebugEventsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HandleClientDebugEvent>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant16
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Rand = random

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		Unity.Entities.EntityQuery _Query = this._Query
		this._WorldFrame = constant25

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		base.CompleteDependency()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.HandleClientDebugEvent> nativeArray2 = .ToComponentDataArray<ProjectM.Network.HandleClientDebugEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray3 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		if (local2 < )
		    local2 += local2

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Network.LatencyDebugEvent>()

		    if (boolean != False)

		        this.LatencyEvent()
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Network.CrashDebugEvent>()

		    if (boolean2 == False)
                goto INSN_1814801AD
            endif

		    this.CrashEvent()

		    INSN_1814801AD:

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Network.SpawnDebugEvent>()

		    if (boolean3 == False)
                goto INSN_181480269
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.Network.SpawnDebugEvent componentData = .GetComponentData<ProjectM.Network.SpawnDebugEvent>()
		    Unity.Mathematics.quaternion rotation = componentData.Rotation

		    Unity.Entities.Entity entity = this.SpawnDebugEvent()

		    INSN_181480269:

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.Network.TrackVBloodDebugEvent>()

		    if (boolean4 == False)
                goto INSN_181480315
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    ProjectM.Network.TrackVBloodDebugEvent componentData2 = .GetComponentData<ProjectM.Network.TrackVBloodDebugEvent>()

		    this.TrackVBloodDebugEvent()

		    INSN_181480315:

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.Network.SpawnCharmeableDebugEvent>()

		    if (boolean5 == False)
                goto INSN_1814803B3
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    ProjectM.Network.SpawnCharmeableDebugEvent componentData3 = .GetComponentData<ProjectM.Network.SpawnCharmeableDebugEvent>()

		    this.SpawnCharmeableDebugEvent()

		    INSN_1814803B3:

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.Network.DestroyDebugEvent>()

		    if (boolean6 == False)
                goto INSN_1814804C9
            endif

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    ProjectM.Network.DestroyDebugEvent componentData4 = .GetComponentData<ProjectM.Network.DestroyDebugEvent>()
		      = componentData4.
		      = componentData4.
		      = componentData4.
		      = componentData4.
		      = componentData4.
		      = componentData4.
		      = componentData4.
		    ProjectM.Network.DestroyDebugEvent/DestroyWhere where = componentData4.Where

		    this.DestroyDebugEvent()

		    INSN_1814804C9:

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    System.Boolean boolean7 = .HasComponent<ProjectM.Network.GiveDebugEvent>()

		    if (boolean7 == False)
                goto INSN_181480531
            endif

		    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		    ProjectM.Network.GiveDebugEvent componentData5 = .GetComponentData<ProjectM.Network.GiveDebugEvent>()

		    this.GiveEvent()

		    INSN_181480531:

		    Unity.Entities.EntityManager entityManager13 = base.EntityManager

		    System.Boolean boolean8 = .HasComponent<ProjectM.Network.CustomizationDebugEvent>()

		    if (boolean8 == False)
                goto INSN_181480599
            endif

		    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		    ProjectM.Network.CustomizationDebugEvent componentData6 = .GetComponentData<ProjectM.Network.CustomizationDebugEvent>()

		    this.CustomizationEvent()

		    INSN_181480599:

		    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		    System.Boolean boolean9 = .HasComponent<ProjectM.Network.RandomizeCustomizationDebugEvent>()

		    if (boolean9 == False)
                goto INSN_181480600
            endif

		    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		    ProjectM.Network.RandomizeCustomizationDebugEvent componentData7 = .GetComponentData<ProjectM.Network.RandomizeCustomizationDebugEvent>()

		    this.RandomizeCustomizationEvent()

		    INSN_181480600:

		    Unity.Entities.EntityManager entityManager17 = base.EntityManager

		    System.Boolean boolean10 = .HasComponent<ProjectM.Network.RandomizeCustomization2DebugEvent>()

		    if (boolean10 == False)
                goto INSN_181480667
            endif

		    Unity.Entities.EntityManager entityManager18 = base.EntityManager

		    ProjectM.Network.RandomizeCustomization2DebugEvent componentData8 = .GetComponentData<ProjectM.Network.RandomizeCustomization2DebugEvent>()

		    this.RandomizeCustomizationEvent2()

		    INSN_181480667:

		    Unity.Entities.EntityManager entityManager19 = base.EntityManager

		    System.Boolean boolean11 = .HasComponent<ProjectM.Network.ChangeHealthDebugEvent>()

		    if (boolean11 == False)
                goto INSN_1814806CE
            endif

		    Unity.Entities.EntityManager entityManager20 = base.EntityManager

		    ProjectM.Network.ChangeHealthDebugEvent componentData9 = .GetComponentData<ProjectM.Network.ChangeHealthDebugEvent>()

		    this.ChangeHealthEvent()

		    INSN_1814806CE:

		    Unity.Entities.EntityManager entityManager21 = base.EntityManager

		    System.Boolean boolean12 = .HasComponent<ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent>()

		    if (boolean12 == False)
                goto INSN_18148074D
            endif

		    Unity.Entities.EntityManager entityManager22 = base.EntityManager

		    ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent componentData10 = .GetComponentData<ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent>()
		    System.Single single = componentData10.Position.y

		    this.ChangeHealthOfClosestToMouseEvent()

		    INSN_18148074D:

		    Unity.Entities.EntityManager entityManager23 = base.EntityManager

		    System.Boolean boolean13 = .HasComponent<ProjectM.Network.ChangeDurabilityDebugEvent>()

		    if (boolean13 == False)
                goto INSN_1814807B5
            endif

		    Unity.Entities.EntityManager entityManager24 = base.EntityManager

		    ProjectM.Network.ChangeDurabilityDebugEvent componentData11 = .GetComponentData<ProjectM.Network.ChangeDurabilityDebugEvent>()

		    this.ChangeDurabilityEvent()

		    INSN_1814807B5:

		    Unity.Entities.EntityManager entityManager25 = base.EntityManager

		    System.Boolean boolean14 = .HasComponent<ProjectM.Network.ChangeBloodDebugEvent>()

		    if (boolean14 == False)
                goto INSN_181480834
            endif

		    Unity.Entities.EntityManager entityManager26 = base.EntityManager

		    ProjectM.Network.ChangeBloodDebugEvent componentData12 = .GetComponentData<ProjectM.Network.ChangeBloodDebugEvent>()
		    ProjectM.PrefabGUID source = componentData12.Source

		    this.ChangeBloodEvent()

		    INSN_181480834:

		    Unity.Entities.EntityManager entityManager27 = base.EntityManager

		    System.Boolean boolean15 = .HasComponent<ProjectM.Network.ChangeVBloodDebugEvent>()

		    if (boolean15 == False)
                goto INSN_18148089B
            endif

		    Unity.Entities.EntityManager entityManager28 = base.EntityManager

		    ProjectM.Network.ChangeVBloodDebugEvent componentData13 = .GetComponentData<ProjectM.Network.ChangeVBloodDebugEvent>()

		    this.ChangeVBloodEvent()

		    INSN_18148089B:

		    Unity.Entities.EntityManager entityManager29 = base.EntityManager

		    System.Boolean boolean16 = .HasComponent<ProjectM.Network.SetDebugSettingEvent>()

		    if (boolean16 == False)
                goto INSN_181480903
            endif

		    Unity.Entities.EntityManager entityManager30 = base.EntityManager

		    ProjectM.Network.SetDebugSettingEvent componentData14 = .GetComponentData<ProjectM.Network.SetDebugSettingEvent>()

		    this.SetDebugSetting()

		    INSN_181480903:

		    Unity.Entities.EntityManager entityManager31 = base.EntityManager

		    System.Boolean boolean17 = .HasComponent<ProjectM.Network.ResetCooldownsDebugEvent>()

		    if (boolean17 == False)
                goto INSN_181480934
            endif

		    this.ResetCooldowns()

		    INSN_181480934:

		    Unity.Entities.EntityManager entityManager32 = base.EntityManager

		    System.Boolean boolean18 = .HasComponent<ProjectM.Network.CompleteJournalDebugEvent>()

		    if (boolean18 == False)
                goto INSN_181480991
            endif

		    this.CompleteJournal()

		    INSN_181480991:

		    Unity.Entities.EntityManager entityManager33 = base.EntityManager

		    System.Boolean boolean19 = .HasComponent<ProjectM.Network.SetTimeOfDayEvent>()

		    if (boolean19 == False)
                goto INSN_181480A0F
            endif

		    Unity.Entities.EntityManager entityManager34 = base.EntityManager

		    ProjectM.Network.SetTimeOfDayEvent componentData15 = .GetComponentData<ProjectM.Network.SetTimeOfDayEvent>()

		    this.SetTimeOfDay()

		    INSN_181480A0F:

		    Unity.Entities.EntityManager entityManager35 = base.EntityManager

		    System.Boolean boolean20 = .HasComponent<ProjectM.Network.ResetServerLogsEvent>()

		    if (boolean20 == False)
                goto INSN_181480A40
            endif

		    this.ResetServerLogs()

		    INSN_181480A40:

		    Unity.Entities.EntityManager entityManager36 = base.EntityManager

		    System.Boolean boolean21 = .HasComponent<ProjectM.Network.JumpToNextBloodMoonEvent>()

		    if (boolean21 == False)
                goto INSN_181480A71
            endif

		    this.JumpToNextBloodMoon()

		    INSN_181480A71:

		    Unity.Entities.EntityManager entityManager37 = base.EntityManager

		    System.Boolean boolean22 = .HasComponent<ProjectM.Network.UnlockRegionDebugEvent>()

		    if (boolean22 == False)
                goto INSN_181480B13
            endif

		    Unity.Entities.EntityManager entityManager38 = base.EntityManager

		    ProjectM.Network.UnlockRegionDebugEvent componentData16 = .GetComponentData<ProjectM.Network.UnlockRegionDebugEvent>()

		    this.UnlockRegion()

		    INSN_181480B13:

		    Unity.Entities.EntityManager entityManager39 = base.EntityManager

		    System.Boolean boolean23 = .HasComponent<ProjectM.Network.RespawnAiDebugEvent>()

		    if (boolean23 == False)
                goto INSN_181480B70
            endif

		    Unity.Entities.EntityManager entityManager40 = base.EntityManager

		    ProjectM.Network.RespawnAiDebugEvent componentData17 = .GetComponentData<ProjectM.Network.RespawnAiDebugEvent>()
		    System.Int32 local181 = componentData17.Range

		    this.RespawnAi()

		    INSN_181480B70:

		    Unity.Entities.EntityManager entityManager41 = base.EntityManager

		    System.Boolean boolean24 = .HasComponent<ProjectM.Network.DestroyDeadDebugEvent>()

		    if (boolean24 == False)
                goto INSN_181481035
            endif
		    System.Int64 local185 = 1
		    Unity.Entities.ComponentType[] local186 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		    local186[0] = componentType

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray4 = .ToEntityArray()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean25 = .MoveNext()

		    if (boolean25 == False)
                goto INSN_181480CA5
            endif

		    Unity.Entities.Entity current = .Current
		    ulong local198 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(local1, current, local198) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)

		    INSN_181480CA5:
		    local2 += 1

		    .Dispose()

		    if (local2 != 0)
                goto INSN_181481CB4
            endif

		    if (local2 == 0)
                goto INSN_181480D2D
            endif
		    System.Int32 -1 = 4294967295

		    INSN_181480D2D:
		    System.Int64 local201 = 1
		    Unity.Entities.ComponentType[] local202 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		    local202[0] = componentType2

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray5 = .ToEntityArray()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CompleteAllAchievementsEvent(ProjectM.Network.FromCharacter fromCharacter)

		this.UnlockAllVBloods()

		this.CompleteAllAchievements()

		this.UnlockAllResearch()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CompleteAllAchievements(ProjectM.Network.FromCharacter fromCharacter)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>()

		if (boolean != False)

		    Unity.Entities.World world = base.World

		    ProjectM.ClaimAchievementSystem existingSystem = world.GetExistingSystem<ProjectM.ClaimAchievementSystem>()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    System.Int32 1 = 1
		    Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[0]
		    Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc..ctor()
		    System.Int32 3 = 3
		    Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[0]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		    local16[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		    local16[1] = componentType2

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AchievementData>()
		    local16[2] = componentType3
		    entityQueryDesc.All = local16

		    if (componentType3 == 0)
                goto INSN_18147A44B
            endif
		    local13[0] = entityQueryDesc

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray = .ToComponentDataArray<ProjectM.PrefabGUID>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		    if (local3 < )

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.AchievementSubTaskEntry>()

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.AchievementSubTaskEntry> buffer = .GetBuffer<ProjectM.AchievementSubTaskEntry>()

		            System.Int32 length = .Length

		            if (length > 0)

		                existingSystem.CompleteAchievement()
		            endif
                    
		            local3 += 1
		        endwhile
                
		        goto INSN_18147A350
                
		    else
		        local3 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (local3 != 0)
                goto INSN_18147A471
            endif

		    if (local3 == 0)
                goto INSN_18147A3A1
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 305)
                goto INSN_18147A3A1
            endif

		    INSN_18147A3A1:
		    throw new System.MissingMethodException()

		    if (existingSystem != 0)
                goto INSN_18147A47C
            endif

		    if (local3 == 0)
                goto INSN_18147A3E2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 305)
                goto INSN_18147A3E2
            endif

		    INSN_18147A3E2:

		    .Dispose()

		    if (existingSystem != 0)
                goto INSN_18147A487
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_18147A44B:

		INSN_18147A471:

		INSN_18147A47C:

		INSN_18147A487:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void UnlockAllVBloods(ProjectM.Network.FromCharacter fromCharacter)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager local5 = base.EntityManager

		System.Boolean local7 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		if (local7 != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager local9 = base.EntityManager
		    System.Int32 1 = 1
		    Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[0]
		    Unity.Entities.EntityQueryDesc local11 = new Unity.Entities.EntityQueryDesc()
		    ulong local12 = 0

		    local11..ctor()
		    System.Int32 3 = 3
		    Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[0]

		    Unity.Entities.ComponentType local14 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		    local13[0] = local14

		    Unity.Entities.ComponentType local15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		    local13[1] = local15

		    Unity.Entities.ComponentType local16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()
		    local13[2] = local16
		    local11.All = local13

		    if (local16 == 0)
                goto INSN_181487E84
            endif
		    local10[0] = local11
		    ulong local17 = 0

		    Unity.Entities.EntityQuery local18 = .CreateEntityQuery()
		    System.Int64 local20 = 3

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> local21 = .ToComponentDataArray<ProjectM.PrefabGUID>()
		    ulong local23 = 0

		    Unity.Entities.World local24 = base.World

		    ProjectM.GameDataSystem local25 = local24.GetExistingSystem<ProjectM.GameDataSystem>()
		    ulong local26 = 0

		    Unity.Entities.World local27 = base.World

		    ProjectM.PrefabCollectionSystem local28 = local27.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    ulong local29 = 0

		    Unity.Entities.World local30 = base.World

		    ProjectM.ProgressionDependencySystem local31 = local30.GetExistingSystem<ProjectM.ProgressionDependencySystem>()

		    ProjectM.ProgressionUtility/UpdateUnlockedJobData local32 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		    System.Int64 local33 = 5
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local34 = local32.ProgressionDependencyMap
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local35 = local32.ProgressionUserContentFlagsDependencyMap
		    Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local36 = local32.ProgressionBookRecipesFromEntity
		      = local32.



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void UnlockAllResearch(ProjectM.Network.FromCharacter fromCharacter)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager local5 = base.EntityManager

		System.Boolean local7 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		if (local7 != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager local9 = base.EntityManager
		    System.Int32 1 = 1
		    Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[0]
		    Unity.Entities.EntityQueryDesc local11 = new Unity.Entities.EntityQueryDesc()
		    ulong local12 = 0

		    local11..ctor()
		    System.Int32 3 = 3
		    Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[0]

		    Unity.Entities.ComponentType local14 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		    local13[0] = local14

		    Unity.Entities.ComponentType local15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		    local13[1] = local15

		    Unity.Entities.ComponentType local16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ResearchBuffer>()
		    local13[2] = local16
		    local11.All = local13

		    if (local16 == 0)
                goto INSN_18148783B
            endif
		    local10[0] = local11
		    ulong local17 = 0

		    Unity.Entities.EntityQuery local18 = .CreateEntityQuery()
		    ulong local20 = 0
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> local21 = .ToEntityArray()
		    ulong local23 = 0

		    Unity.Entities.World local24 = base.World

		    ProjectM.GameDataSystem local25 = local24.GetExistingSystem<ProjectM.GameDataSystem>()
		    ulong local26 = 0

		    Unity.Entities.World local27 = base.World

		    ProjectM.PrefabCollectionSystem local28 = local27.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    ulong local29 = 0

		    Unity.Entities.World local30 = base.World

		    ProjectM.ProgressionDependencySystem local31 = local30.GetExistingSystem<ProjectM.ProgressionDependencySystem>()

		    ProjectM.ProgressionUtility/UpdateUnlockedJobData local32 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		    System.Int64 local33 = 5
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local34 = local32.ProgressionDependencyMap
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local35 = local32.ProgressionUserContentFlagsDependencyMap
		    Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local36 = local32.ProgressionBookRecipesFromEntity
		      = local32.



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void UnlockVBloodFeatures(ProjectM.Network.FromCharacter fromCharacter, ProjectM.DebugEventsSystem/VBloodFeatureType featureType)
		. = 18446744073709551614
		System.Int32 local3 = featureType.value__
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 376
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 136
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 688
		ulong local14 = 0

		Unity.Entities.World local15 = base.World

		ProjectM.PrefabCollectionSystem local16 = local15.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ulong local17 = 0

		Unity.Entities.World local18 = base.World

		ProjectM.ProgressionDependencySystem local19 = local18.GetOrCreateSystem<ProjectM.ProgressionDependencySystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local20 = local16._PrefabGuidToEntityMap
		ulong local21 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local22 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int32 2 = 2
		System.Int32 local23 = local22.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ControlUnit(ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.ControlDebugEvent clientEvent)
		ulong local4 = 0
		System.Int32 120 = 120
		System.Int32 120 = 120

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = world.GetNetworkIdMapAsync()
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (networkIdMapAsync == 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		        return
		    endif
            
		else
		endif
        
		ulong local23 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (networkIdMapAsync != 0)
            goto INSN_18147B019
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()

		[instruction error - managed method being called is null]
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.Controller>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.EntityInput>()

		if (boolean2 == False)
            goto INSN_18147AB39
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		  = entityManager4.
		this. = constant74
		  = entityManager4.
		this.m_StatePtr = 
		  = entityManager4.
		this. = constant74
		  = entityManager4.
		this._Query.__seqno = 
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = constant74
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = 
		this.<>JumpToNextBloodMoon_LambdaJob1_entityQuery.__seqno = constant74
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant74
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant76
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant74
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant76
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant74
		  = entityManager4.
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant76
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant74

		.SetComponentData<ProjectM.EntityInput>()

		INSN_18147AB39:

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.Velocity>()

		if (boolean3 == False)
            goto INSN_18147ABB3
        endif
		ulong local46 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		ulong local48 = 0

		.SetComponentData<ProjectM.Velocity>(local46, local48) //(Entity entity, T componentData)

		INSN_18147ABB3:
		ulong local49 = 0

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.ControllerMoveSpeedOverride>(local49) //(Entity entity)

		if (boolean4 != False)

		    Unity.Entities.World world2 = base.World

		    ProjectM.ModificationSystem existingSystem = world2.GetExistingSystem<ProjectM.ModificationSystem>()

		    ProjectM.ModificationStructure modificationStruct = world2.GetModificationStruct()

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer = this.GetBuffer<ProjectM.FloatModificationBuffer>()
		    ulong local61 = 0

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    ProjectM.ControllerMoveSpeedOverride componentData2 = .GetComponentData<ProjectM.ControllerMoveSpeedOverride>(local61) //(Entity entity)

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.AiMoveSpeeds>(local48) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_18147ADE9
            endif

		    ProjectM.Movement component = .GetComponent<ProjectM.Movement>()

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer2 = this.GetBuffer<ProjectM.FloatModificationBuffer>()
		    ProjectM.AiMoveSpeed local78 = componentData2.Value

		    System.Boolean boolean6 = this.RemoveModification()

		    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		    .SetComponentData<ProjectM.Movement>(local48, local48) //(Entity entity, T componentData)

		    INSN_18147ADE9:
		    ulong local82 = 0

		    [instruction error - managed method being called is null]
		    ulong local83 = 0

		    Unity.Entities.EntityManager entityManager13 = base.EntityManager

		    System.Boolean boolean7 = .HasComponent<ProjectM.AiMoveSpeeds>(local83) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_18147AFD2
            endif

		    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		    ProjectM.AiMoveSpeeds componentData3 = this.GetComponentData<ProjectM.Movement>()
		      = componentData3.
		      = componentData3.
		      = componentData3.
		      = componentData3.
		      = componentData3.

		    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		    ProjectM.AiMoveSpeeds componentData4 = this.GetComponentData<ProjectM.AiMoveSpeeds>()
		    System.Single variation = componentData4.Variation

		    System.Single single = this.Get()
		    ulong local97 = 0

		    ProjectM.ModificationId modificationId = this.ApplyModification()
		    ulong local99 = 0

		    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		    .SetComponentData<ProjectM.Movement>(local99, local97) //(Entity entity, T componentData)

		    INSN_18147AFD2:
		    ulong local101 = 0

		    Unity.Entities.EntityManager entityManager17 = base.EntityManager

		    .SetComponentData<ProjectM.ControllerMoveSpeedOverride>(local101, componentData2) //(Entity entity, T componentData)

		    INSN_18147B019:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void RenameUser(ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.RenameUserDebugEvent clientEvent)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()
		  = clientEvent.
		  = clientEvent.
		  = clientEvent.

		System.Boolean boolean = .TryGetValue(orCreateSystem, local4) //(TKey key, TValue& item)

		if (boolean != False)
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        System.String string = System.String.Format("Got rename for targetEntity: {0}:{1}", local15, local16) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string) //(Object message)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Network.User>(local4) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_1814828CB
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		          = clientEvent.
		          = clientEvent.
		          = componentData.
		          = clientEvent.
		        System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		          = componentData.

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        .SetComponentData<ProjectM.Network.User>()
		    else

		        UnityEngine.Debug.LogError("Unable to find rename target entity!") //(Object message)
		    endif
            
		    return
		endif
        

		System.String string2 = System.String.Format("Unable to find entity with networkId: {0}", boolean) //(String format, Object arg0)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetControlMoveSpeed(ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.SetControlMoveSpeedDebugEvent clientEvent)
		ProjectM.AiMoveSpeed local3 = clientEvent.Value
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>(local5) //(Entity entity)
		ulong local9 = 0
		System.Int32 version = componentData.PreviouslyControlled.Version

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Movement componentData2 = this.GetComponentData<ProjectM.Movement>(local9) //(Entity entity)

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()

		ProjectM.ModificationStructure modificationStruct = world.GetModificationStruct()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.ControllerMoveSpeedOverride>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.ControllerMoveSpeedOverride componentData3 = this.GetComponentData<ProjectM.ControllerMoveSpeedOverride>()
		else
		    ulong local34 = 0
		    ulong local35 = 0
		endif
        

		if (local35 != 0)
            goto INSN_1814836A6
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean2 = this.AddComponent<ProjectM.ControllerMoveSpeedOverride>()

		INSN_1814836A6:

		if (local34 == 0)
            goto INSN_1814836F5
        endif
		ulong local40 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer = .GetBuffer<ProjectM.FloatModificationBuffer>(local40) //(Entity entity)

		System.Boolean boolean3 = .RemoveModification()

		INSN_1814836F5:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AiMoveSpeeds>()

		if (boolean4 == False)
            goto INSN_181483806
        endif
		ulong local49 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		ProjectM.AiMoveSpeeds componentData4 = .GetComponentData<ProjectM.AiMoveSpeeds>(local49) //(Entity entity)
		System.Int32 local54 = local3.value__

		System.Single single = .Get()
		ulong local57 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer2 = .GetBuffer<ProjectM.FloatModificationBuffer>(local57) //(Entity entity)

		ProjectM.ModificationId modificationId = .ApplyModification()

		INSN_181483806:

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		this.SetComponentData<ProjectM.ControllerMoveSpeedOverride>()

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		this.SetComponentData<ProjectM.Movement>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void UnlockRegion(Unity.Entities.Entity userEntity, Unity.Mathematics.float3 position)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(existingSystem) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		Unity.Entities.LookupCache m_Cache = lookupParamsAndComplete.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		Unity.Entities.LookupCache m_Cache2 = lookupParamsAndComplete.DestroyType.m_Cache
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		System.UInt64 platformId = componentData.PlatformId
		  = componentData.
		System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager2, userEntity, local4) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.Network.DiscoveredMapZoneElement>(entityManager3, local4, local3) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.PlayerMapZonesDiscoverySystem.DiscoverZoneAtPosition()

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        [instruction error - managed method being called is null]
		    else
		    else
		    endif
            

		    .Dispose()

		    if (boundsType != 0)
                goto INSN_1814882B7
            endif
		    return

		    INSN_1814882B7:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void RespawnAi(Unity.Entities.Entity fromCharacter, ProjectM.Network.RespawnAiDebugEvent clientEvent)
		System.Int32 local3 = clientEvent.Range

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean = .AddComponentData<ProjectM.RespawnAiEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void LevelUp(Unity.Entities.Entity user, ProjectM.CurveCollection curveCollection)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Experience componentData = this.GetComponentData<ProjectM.Experience>(local5) //(Entity entity)

		this.GetExperienceAndLevel()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.SetComponentData<ProjectM.Experience>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetLevel(Unity.Entities.Entity user, System.Int32 level, ProjectM.CurveCollection curveCollection)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Experience componentData = this.GetComponentData<ProjectM.Experience>(local5) //(Entity entity)

		this.SetLevel()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.SetComponentData<ProjectM.Experience>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ResetLevel(Unity.Entities.Entity user)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Experience componentData = this.GetComponentData<ProjectM.Experience>(local3) //(Entity entity)
		ProjectM.CurveReference unitLevelDiffXPFactorCurve_HigherLevel = componentData.UnitLevelDiffXPFactorCurve_HigherLevel
		ProjectM.CurveReference requiredXPForLevelCurve = componentData.RequiredXPForLevelCurve

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.SetComponentData<ProjectM.Experience>()
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.ProgressionMapper componentData2 = this.GetComponentData<ProjectM.ProgressionMapper>(local11) //(Entity entity)
		  = componentData2.

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		.Clear()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer2 = .GetBuffer<ProjectM.UnlockedRecipeElement>()

		.Clear()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer3 = .GetBuffer<ProjectM.UnlockedBlueprintElement>()

		.Clear()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedShapeshiftElement> buffer4 = .GetBuffer<ProjectM.UnlockedShapeshiftElement>()

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ResetServerLogs()
		ulong local1 = 0

		ProjectM.LogCatcher.Reset()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void JumpToNextBloodMoon()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize(this, local3) //(DebugEventsSystem componentSystem, <>c__DisplayClass22_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>JumpToNextBloodMoon_LambdaJob0_entityQuery = this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery
		ulong local10 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>JumpToNextBloodMoon_LambdaJob0_profilerMarker = this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0>(local6, <>JumpToNextBloodMoon_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local16 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant18 != 0)
            goto INSN_18147C6B1
        endif

		if (local16 == 0)
            goto INSN_18147C490
        endif
		System.UInt32 local18 = local16 - 1

		INSN_18147C490:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local22 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local25 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18147C522
        endif
		 += 8

		INSN_18147C522:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1>(local22, <>JumpToNextBloodMoon_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local18 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local22) //(IntPtr markerPtr)

		if (constant33 != 0)
            goto INSN_18147C6BC
        endif

		if (local18 == 0)
            goto INSN_18147C5A7
        endif
		System.UInt32 local31 = local18 - 1
		local18 = local31
		if ( == 315) local18 = local31

		INSN_18147C5A7:

		.WriteToDisplayClass(local3) //(<>c__DisplayClass22_0& displayClass)

		[instruction error - managed method being called is null]
		ulong local34 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local37 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_18147C622
        endif
		 += 8

		INSN_18147C622:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2>(local34, <>JumpToNextBloodMoon_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local34) //(IntPtr markerPtr)

		if (constant48 != 0)
            goto INSN_18147C6C7
        endif

		[instruction error - managed method being called is null]
		return

		INSN_18147C6B1:

		INSN_18147C6BC:

		INSN_18147C6C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetTimeOfDay(ProjectM.Network.SetTimeOfDayEvent evt)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetTimeOfDay_LambdaJob0_entityQuery = this.<>SetTimeOfDay_LambdaJob0_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SetTimeOfDay_LambdaJob0_profilerMarker = this.<>SetTimeOfDay_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0>(local8, <>SetTimeOfDay_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local18 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant20 != 0)
            goto INSN_181484336
        endif

		if (local18 == 0)
            goto INSN_1814840DD
        endif
		System.UInt32 local20 = local18 - 1

		INSN_1814840DD:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		ulong local24 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local27 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18148419B
        endif
		 += 8

		INSN_18148419B:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1>(local24, <>SetTimeOfDay_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local20 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (constant35 != 0)
            goto INSN_181484341
        endif

		if (local20 == 0)
            goto INSN_181484226
        endif
		System.UInt32 local33 = local20 - 1
		local20 = local33
		if ( == 356) local20 = local33

		INSN_181484226:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		ulong local36 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local39 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_1814842A4
        endif
		 += 8

		INSN_1814842A4:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2>(local36, <>SetTimeOfDay_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local36) //(IntPtr markerPtr)

		if (constant50 != 0)
            goto INSN_18148434C
        endif

		.WriteToDisplayClass()
		return

		INSN_181484336:

		INSN_181484341:

		INSN_18148434C:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CompleteJournal(EntityCommandBufferSafe spawnCommandBuffer, ProjectM.Network.FromCharacter fromCharacter)
		. = 18446744073709551614
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CompleteJournal_LambdaJob0_entityQuery = this.<>CompleteJournal_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CompleteJournal_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CompleteJournal_LambdaJob0_profilerMarker = this.<>CompleteJournal_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CompleteJournal_LambdaJob0>(local9, <>CompleteJournal_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant15 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ResetCooldowns()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(DebugEventsSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ResetCooldowns_LambdaJob0_entityQuery = this.<>ResetCooldowns_LambdaJob0_entityQuery
		ulong local9 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ResetCooldowns_LambdaJob0_profilerMarker = this.<>ResetCooldowns_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0>(local5, <>ResetCooldowns_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local15 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant17 != 0)
            goto INSN_181482FE0
        endif

		if (local15 == 0)
            goto INSN_181482E16
        endif
		System.UInt32 local17 = local15 - 1

		INSN_181482E16:

		[instruction error - managed method being called is null]
		ulong local19 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local22 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181482E82
        endif
		 += 8

		INSN_181482E82:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1>(local19, <>ResetCooldowns_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local17 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local19) //(IntPtr markerPtr)

		if (constant29 != 0)
            goto INSN_181482FEB
        endif

		if (local17 == 0)
            goto INSN_181482F0A
        endif
		System.UInt32 local28 = local17 - 1
		local17 = local28
		if ( == 263) local17 = local28

		INSN_181482F0A:

		[instruction error - managed method being called is null]
		ulong local30 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local33 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_181482F63
        endif
		 += 8

		INSN_181482F63:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2>(local30, <>ResetCooldowns_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local30) //(IntPtr markerPtr)

		if (constant41 != 0)
            goto INSN_181482FF6
        endif
		return

		INSN_181482FE0:

		INSN_181482FEB:

		INSN_181482FF6:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void OverrideVampireAttackPower(ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.OverrideVampireAttackPowerDebugEvent clientEvent)
		ulong local5 = 0

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()

		ProjectM.ModificationStructure modificationStruct = world.GetModificationStruct()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer = .GetBuffer<ProjectM.FloatModificationBuffer>()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.UnitStats componentData = this.GetComponentData<ProjectM.UnitStats>()
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 

		if (existingSystem == 0)
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant22
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant23

		    ProjectM.ModificationId modificationId = .ApplyModification()

		    ProjectM.ModificationId modificationId2 = .ApplyModification()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant35
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant35
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant35
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant35
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 

		    if (existingSystem != 0)
                goto INSN_181482021
            endif
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant36
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant36
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		      = entityManager3.
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant36
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = 
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = entityManager3

		    .SetComponentData<ProjectM.UnitStats>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ReportStuckUnit(ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.ReportStuckUnitDebugEvent clientEvent)
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionDetectionSystem>()

		ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()
		  = clientEvent.

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()
		ulong local22 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local26 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Behaviours.BehaviourTreeState>(local26) //(Entity entity)

		    if (boolean != False)
		        ulong local29 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Behaviours.BehaviourTreeStateMetadata>(local29) //(Entity entity)

		        if (boolean2 != False)
		            ulong local32 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.AggroConsumer>(local32) //(Entity entity)

		            if (boolean3 != False)
                        goto INSN_181482BE8
                    endif
		        endif
                
		        local22 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return

		    INSN_181482BE8:
		      = clientEvent.

		    .LogStuckUnitReport()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void LogStuckUnitReport(Unity.Entities.Entity unitEntity, ProjectM.Network.FromCharacter fromCharacter, ProjectM.Network.ReportStuckUnitDebugEvent clientEvent)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Behaviours.BehaviourTreeState componentData = .GetComponentData<ProjectM.Behaviours.BehaviourTreeState>(unitEntity) //(Entity entity)
		ProjectM.Behaviours.GenericEnemyState local10 = componentData.Value

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Network.User componentData2 = this.GetComponentData<ProjectM.Network.User>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer = .GetBuffer<ProjectM.AggroBuffer>()

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.Behaviours.BehaviourTreeStateMetadata componentData3 = .GetComponentData<ProjectM.Behaviours.BehaviourTreeStateMetadata>()

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.AggroConsumer componentData4 = this.GetComponentData<ProjectM.AggroConsumer>()

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Transforms.Translation componentData5 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData5.
		Unity.Entities.ComponentType[] local32 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local32[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Dead>()
		local32[1] = componentType2

		[instruction error - managed method being called is null]

		System.Int32 int32 = .CalculateEntityCount()
		ulong local39 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Int32 aIUpdatesPerFrame = serverHostSettings.AIUpdatesPerFrame
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager7, unitEntity) //(EntityManager entityManager, Entity entity)

		System.String string = System.String.Concat("Unit name: ", debugName) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		System.String string2 = System.String.Format("Behaviour tree state: {0}", stringBuilder2) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)

		System.String string3 = System.String.Format("Time in state: {0}", stringBuilder3) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		System.String string4 = System.String.Format("Distance from pre combat pos: {0}, max distance: {1}", stringBuilder4, stringBuilder4) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string4) //(String value)

		System.Int32 length = stringBuilder.Length

		System.String string5 = System.String.Format("Aggro list length: {0}", length) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string5) //(String value)

		System.String string6 = System.String.Format("Active units: {0}, units updated per frame: {1}", stringBuilder6, stringBuilder6) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string6) //(String value)
		  = clientEvent.

		System.String string7 = System.String.Format("User message: {0}", stringBuilder7) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendFormat()

		System.String string8 = stringBuilder.ToString()

		System.String string9 = System.String.Format("StuckUnitReport_{0}_", string8) //(String format, Object arg0)

		System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string9) //(String name)

		System.IO.File.WriteAllText(dumpFilePath, string8) //(String path, String contents)

		System.String string10 = System.String.Concat("Stuck unit report written to: ", dumpFilePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string10) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetDebugSetting(System.Int32 fromUserIndex, ProjectM.Network.SetDebugSettingEvent& clientEvent)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.SyncedServerDebugSettings>()

		if (boolean != False)

		    ProjectM.SyncedServerDebugSettings singleton = .GetSingleton<ProjectM.SyncedServerDebugSettings>()
		    System.Boolean allWaypointsUnlocked = singleton.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = singleton.EveryoneIsAdmin
		    System.Boolean _Initialized = singleton._Initialized

		    Unity.Entities.World world = base.World

		    .SetSetting()

		    .SetSingleton<ProjectM.SyncedServerDebugSettings>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void LatencyEvent(System.Int32 fromUserIndex)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local5 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.LatencyDebugEvent>(entityManager, local5, fromUserIndex) //(EntityManager entityManager, T eventData, Int32 userIndex)

		ProjectM.WorldFrame singleton = .GetSingleton()

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Got latency event on server on frame: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CrashEvent(System.Int32 fromUserIndex)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local10 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CrashEvent_LambdaJob0_profilerMarker = this.<>CrashEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0>(local3, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local3) //(IntPtr markerPtr)

		if (constant13 != 0)
            goto INSN_18147B166
        endif

		[instruction error - managed method being called is null]
		return

		INSN_18147B166:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void TrackVBloodDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.TrackVBloodDebugEvent& clientEvent, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 376
		ulong local9 = 0
		ulong local10 = 0

		Unity.Entities.World local11 = base.World

		ProjectM.PrefabCollectionSystem local12 = local11.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local13 = local12._PrefabGuidToEntityMap
		System.Int64 local14 = 0xA9115C57

		System.Boolean local15 = .TryGetValue(local14, local6) //(TKey key, TValue& item)

		if (local15 != False)
		    ulong local16 = 0

		    ProjectM.BuffUtility/GetBuffComponentsFuncs local17 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		    System.Int64 local18 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	Unity.Entities.Entity SpawnDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.SpawnDebugEvent& clientEvent, EntityCommandBufferSafe spawnCommandBuffer, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.Entity entity = spawnCommandBuffer.Instantiate(local5) //(Entity e)
		    System.Single single = clientEvent.Position.z

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Transforms.Translation>(local5) //(Entity entity)

		    if (boolean2 != False)

		        spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.LastTranslation>(local5) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_181484BC6
            endif

		    spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_181484BC6:
		    Unity.Mathematics.quaternion rotation = clientEvent.Rotation

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean4 = .HasComponent<Unity.Transforms.Rotation>(local5) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_181484C26
            endif

		    spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_181484C26:

		    System.Boolean boolean5 = base.HasComponent<ProjectM.MiscAiGameplayData>(local5) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_181484C8C
            endif

		    ProjectM.MiscAiGameplayData component = base.GetComponent<ProjectM.MiscAiGameplayData>(local5) //(Entity entity)
		    System.Boolean local30 = clientEvent.Roam == local6

		    spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_181484C8C:

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.SpawnBuffIfPlayerInRange>(local5) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_181484CDC
            endif

		    spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    spawnCommandBuffer.RemoveComponent<ProjectM.SpawnBuffIfPlayerInRange>(entity) //(Entity e)

		    INSN_181484CDC:

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean7 = .HasComponent<ProjectM.Team>(local5) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_181484F1E
            endif

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ProjectM.Network.SpawnDebugEvent/TeamEnum team = clientEvent.Team

		    if (team == 0)
                goto INSN_181484EA7
            endif

		    if (team == 1)
                goto INSN_181484D98
            endif

		    if (team != 2)
                goto INSN_181484EA7
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    System.Boolean boolean8 = .HasComponent<ProjectM.PlayerCharacter>(local5) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_181484EA7
            endif

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    Unity.Entities.Entity playerTeamPrefab = orCreateSystem.PlayerTeamPrefab

		    Unity.Entities.Entity entity2 = .Instantiate(playerTeamPrefab) //(Entity srcEntity)

		    INSN_181484D98:

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local53 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>SpawnDebugEvent_LambdaJob0_entityQuery = this.<>SpawnDebugEvent_LambdaJob0_entityQuery
		    ulong local57 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_181484E22
            endif
		     += 8

		    INSN_181484E22:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnDebugEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>SpawnDebugEvent_LambdaJob0_profilerMarker = this.<>SpawnDebugEvent_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnDebugEvent_LambdaJob0>(local53, <>SpawnDebugEvent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local53) //(IntPtr markerPtr)

		    if (<>SpawnDebugEvent_LambdaJob0_entityQuery != 0)
                goto INSN_181485077
            endif

		    [instruction error - managed method being called is null]

		    INSN_181484EA7:
		    ulong local64 = 0

		    ..ctor(entity2) //(Entity value)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_181484F1E:

		    Unity.Entities.Entity entity3 = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]
		    return entity
		endif
        

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local77 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_181485077:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SpawnCharmeableDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.SpawnCharmeableDebugEvent& clientEvent, EntityCommandBufferSafe spawnCommandBuffer, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    ulong local12 = 0
		    System.Single single = clientEvent.Position.z

		    Unity.Entities.Entity entity = this.SpawnDebugEvent()
		    System.Int64 local19 = 0x4DACCB4C

		    System.Boolean boolean2 = .TryGetValue(local19, local6) //(TKey key, TValue& item)

		    if (boolean2 != False)
		        ulong local21 = 0

		        [instruction error - managed method being called is null]

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local24 = 0

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>SpawnCharmeableDebugEvent_LambdaJob0_entityQuery = this.<>SpawnCharmeableDebugEvent_LambdaJob0_entityQuery
		        ulong local28 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>SpawnCharmeableDebugEvent_LambdaJob0_profilerMarker = this.<>SpawnCharmeableDebugEvent_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0>(local24, <>SpawnCharmeableDebugEvent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		        if (<>SpawnCharmeableDebugEvent_LambdaJob0_entityQuery != 0)
                    goto INSN_181484888
                endif

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            
		    return
		endif
        

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_181484888:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void DestroyDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.DestroyDebugEvent& clientEvent, EntityCommandBufferSafe spawnCommandBuffer, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		ulong local9 = 0

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		System.Int32 8 = 8
		  = singleton.

		if ( != local6)

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		    System.String string = clientEvent.ToString()
		    System.Int64 local22 = 1

		    System.Boolean boolean = System.Enum.TryParse<ProjectM.Network.DestroyDebugEvent/DestroyWhat>(string, local22, local6) //(String value, Boolean ignoreCase, TEnum& result)

		    if (boolean == False)
		        ProjectM.PrefabGUID prefabGuid = clientEvent.PrefabGuid

		        System.Boolean boolean2 = .TryGetValue(prefabGuid, local6) //(TKey key, TValue& item)

		        if (boolean2 == False)
		            ProjectM.PrefabGUID prefabGuid2 = clientEvent.PrefabGuid

		            System.String string2 = System.String.Format("DestroyDebugEvent - Unable to find prefab with guid: {0}", prefabGuid2) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string2) //(Object message)
		        else

		            Unity.Entities.World world2 = base.World

		            ProjectM.PostUpdateBarrier existingSystem = world2.GetExistingSystem<ProjectM.PostUpdateBarrier>()

		            [instruction error - managed method being called is null]

		            Unity.Entities.EntityManager entityManager = base.EntityManager
		            System.Int64 local36 = 1
		            Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[1]

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		            local37[0] = componentType

		            Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		            System.Int32 2 = 2

		            Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		            ulong local47 = 0
		            System.Int32 2 = 2

		            ..ctor()

		            if (clientEvent.Where != 0)

		                .AddRange()

		                System.Int32 length = .Length

		                if (local6 >= length)
                            goto INSN_18147BBFA
                        endif

		                Unity.Entities.Entity item = .Item

		                [instruction error - managed method being called is null]

		                if (item != 0)
                            goto INSN_18147BB96
                        endif

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(item) //(Entity entity)

		                if (componentData == clientEvent.PrefabGuid)
                            goto INSN_18147BBC7
                        endif
		                local6 += 1
		            endif
                    

		            Unity.Entities.World world3 = base.World

		            ProjectM.CollisionSystem existingSystem2 = world3.GetExistingSystem<ProjectM.CollisionSystem>()

		            Unity.Physics.CollisionWorld collisionWorldAndComplete = existingSystem2.GetCollisionWorldAndComplete()
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		            Unity.Physics.Broadphase broadphase = collisionWorldAndComplete.Broadphase
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.
		              = collisionWorldAndComplete.

		            ..ctor()
		            System.Single single = clientEvent.Position.z
		              = .

		            System.Boolean boolean3 = .OverlapSphere()

		            System.Int32 length2 = .Length

		            if (length2 == 0)
                        goto INSN_18147BC7C
                    endif
		            ulong local69 = 0

		            Unity.Collections.NativeSortExtension.Sort<Unity.Physics.DistanceHit, ProjectM.Physics.DistanceHitDistanceComparer>(local9, local69) //(NativeList`1 list, U comp)

		            System.Int32 length3 = .Length

		            if (local6 < length3)

		                T item2 = .Item
		                  = .

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.PrefabGUID>()

		                if (boolean4 == False)
                            goto INSN_18147BB8F
                        endif

		                .Add()

		                INSN_18147BB8F:
		                local6 += 1

		                INSN_18147BB96:

		                if ( != 0)
                            goto INSN_18147BBC7
                        endif

		                [instruction error - managed method being called is null]

		                if (boolean4 != False)
                            goto INSN_18147BBF3
                        endif

		                [instruction error - managed method being called is null]

		                if (boolean4 != False)
                            goto INSN_18147BBF3
                        endif

		                INSN_18147BBC7:

		                ProjectM.Shared.DestroyUtility.Destroy()
		                local6 += 1
		                System.Int32 amount = clientEvent.Amount

		                if (amount <= 0)
                            goto INSN_18147BBF3
                        endif

		                if (local6 >= amount)
                            goto INSN_18147BBFA
                        endif

		                INSN_18147BBF3:
		                local37 += 1

		                INSN_18147BBFA:
		                ProjectM.PrefabGUID prefabGuid3 = clientEvent.PrefabGuid

		                System.String string3 = System.String.Format("DestroyDebugEvent Destroyed {0} entities of type: {1}", local82, local82) //(String format, Object arg0, Object arg1)

		                UnityEngine.Debug.Log(string3) //(Object message)

		                INSN_18147BC7C:

		                .Dispose()

		                if (prefabGuid3 != 0)
                            goto INSN_18147BD29
                        endif
		            else

		                System.String string4 = .ToString()

		                System.String string5 = System.String.Concat("Prevented Dangerous Destroy command from user ", string4) //(String str0, String str1)

		                UnityEngine.Debug.LogWarning(string5) //(Object message)
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_18147BD29:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void GiveEvent(System.Int32 fromUserIndex, ProjectM.Network.GiveDebugEvent& clientEvent)
		. = 18446744073709551614
		System.Int32 80 = 80
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		System.Int32 amount = clientEvent.Amount

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GiveEvent_LambdaJob0_entityQuery = this.<>GiveEvent_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>GiveEvent_LambdaJob0_profilerMarker = this.<>GiveEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>GiveEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (<>GiveEvent_LambdaJob0_entityQuery == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CustomizationEvent(System.Int32 fromUserIndex, ProjectM.Network.CustomizationDebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 index = clientEvent.Index

		System.String string = System.String.Format()

		UnityEngine.Debug.Log(string) //(Object message)
		System.Int32 index2 = clientEvent.Index

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local14 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CustomizationEvent_LambdaJob0_entityQuery = this.<>CustomizationEvent_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>CustomizationEvent_LambdaJob0_profilerMarker = this.<>CustomizationEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>CustomizationEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local14) //(IntPtr markerPtr)

		if (index == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void RandomizeCustomizationEvent(System.Int32 fromUserIndex, ProjectM.Network.RandomizeCustomizationDebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity characterCustomizationSettings = existingSystem.CharacterCustomizationSettings

		ProjectM.CharacterCustomizationSettingsComponent componentData = .GetComponentData<ProjectM.CharacterCustomizationSettingsComponent>()
		System.Byte femaleHairsCount = componentData.FemaleHairsCount
		System.Byte femaleAccessoriesCount = componentData.FemaleAccessoriesCount

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local19 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RandomizeCustomizationEvent_LambdaJob0_entityQuery = this.<>RandomizeCustomizationEvent_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>RandomizeCustomizationEvent_LambdaJob0_profilerMarker = this.<>RandomizeCustomizationEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>RandomizeCustomizationEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local19) //(IntPtr markerPtr)

		if (<>RandomizeCustomizationEvent_LambdaJob0_entityQuery == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void RandomizeCustomizationEvent2(System.Int32 fromUserIndex, ProjectM.Network.RandomizeCustomization2DebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 80 = 80

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity characterCustomizationSettings = existingSystem.CharacterCustomizationSettings

		ProjectM.CharacterCustomizationSettingsComponent componentData = .GetComponentData<ProjectM.CharacterCustomizationSettingsComponent>()
		System.Byte femaleHairsCount = componentData.FemaleHairsCount
		System.Byte femaleAccessoriesCount = componentData.FemaleAccessoriesCount

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RandomizeCustomizationEvent2_LambdaJob0_entityQuery = this.<>RandomizeCustomizationEvent2_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>RandomizeCustomizationEvent2_LambdaJob0_profilerMarker = this.<>RandomizeCustomizationEvent2_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>RandomizeCustomizationEvent2_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (<>RandomizeCustomizationEvent2_LambdaJob0_entityQuery == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ChangeHealthEvent(System.Int32 fromUserIndex, ProjectM.Network.ChangeHealthDebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ChangeHealthEvent_LambdaJob0_entityQuery = this.<>ChangeHealthEvent_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>ChangeHealthEvent_LambdaJob0_profilerMarker = this.<>ChangeHealthEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>ChangeHealthEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant8 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ChangeHealthOfClosestToMouseEvent(System.Int32 _, ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent& clientEvent)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()

		Unity.Physics.CollisionWorld collisionWorldAndComplete = existingSystem.GetCollisionWorldAndComplete()
		existingSystem. = constant16
		Unity.Physics.Broadphase broadphase = collisionWorldAndComplete.Broadphase
		existingSystem. = broadphase
		  = collisionWorldAndComplete.
		existingSystem. = constant16
		  = collisionWorldAndComplete.
		existingSystem. = broadphase
		  = collisionWorldAndComplete.
		existingSystem. = constant16
		  = collisionWorldAndComplete.
		existingSystem. = broadphase
		  = collisionWorldAndComplete.
		existingSystem. = constant16
		  = collisionWorldAndComplete.
		existingSystem. = constant16
		existingSystem. = constant17
		Unity.Physics.Broadphase broadphase2 = collisionWorldAndComplete.Broadphase
		existingSystem.m_StatePtr = broadphase2
		  = collisionWorldAndComplete.
		existingSystem._StaticBodyWorld = constant17
		  = collisionWorldAndComplete.
		existingSystem._IsServer = broadphase2
		  = collisionWorldAndComplete.
		existingSystem. = constant17
		  = collisionWorldAndComplete.
		existingSystem. = broadphase2
		  = collisionWorldAndComplete.
		Unity.Mathematics.float2 position = clientEvent.Position
		existingSystem. = constant17
		System.Single single = clientEvent.Position.y

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		..ctor()

		..ctor()
		  = collisionWorldAndComplete.
		  = .

		System.Boolean boolean = .OverlapSphere()

		System.Int32 length = .Length

		if (length != 0)
		    ulong local26 = 0

		    Unity.Collections.NativeSortExtension.Sort<Unity.Physics.DistanceHit, ProjectM.Physics.DistanceHitDistanceComparer>(local5, local26) //(NativeList`1 list, U comp)

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item = .Item
		        ulong local29 = 0
		          = .

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Health>(local29) //(Entity entity)

		        if (boolean2 != False)
		            ulong local32 = 0

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.Dead>(local32) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_181479BF2
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length3 = .Length
		    endif
            
		endif
        
		return

		INSN_181479BF2:
		ulong local36 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ChangeDurabilityEvent(System.Int32 fromUserIndex, ProjectM.Network.ChangeDurabilityDebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Single amount = clientEvent.Amount

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ChangeDurabilityEvent_LambdaJob0_entityQuery = this.<>ChangeDurabilityEvent_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ChangeDurabilityEvent_LambdaJob0_profilerMarker = this.<>ChangeDurabilityEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0>(local9, <>ChangeDurabilityEvent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant15 == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ChangeBloodEvent(System.Int32 fromUserIndex, ProjectM.Network.ChangeBloodDebugEvent& clientEvent)
		ulong local4 = 0
		System.Int32 80 = 80
		ulong local6 = 0
		System.Single quality = clientEvent.Quality
		ProjectM.PrefabGUID source = clientEvent.Source

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>ChangeBloodEvent_LambdaJob0_entityQuery = this.<>ChangeBloodEvent_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>ChangeBloodEvent_LambdaJob0_profilerMarker = this.<>ChangeBloodEvent_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>ChangeBloodEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant26 != 0)
                goto INSN_181479504
            endif

		    .WriteToDisplayClass()
		    return
		endif
        

		System.String string = System.String.Format("ChangeBloodEvent - Unable to find prefab with guid: {0}", source) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_181479504:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ChangeVBloodEvent(System.Int32 fromUserIndex, ProjectM.Network.ChangeVBloodDebugEvent& clientEvent)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>ChangeVBloodEvent_LambdaJob0_entityQuery = this.<>ChangeVBloodEvent_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>ChangeVBloodEvent_LambdaJob0_profilerMarker = this.<>ChangeVBloodEvent_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>ChangeVBloodEvent_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local13) //(IntPtr markerPtr)

		    if (<>ChangeVBloodEvent_LambdaJob0_entityQuery != 0)
                goto INSN_181479EC8
            endif

		    [instruction error - managed method being called is null]
		    return
		endif
        

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_181479EC8:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void CastAbilityServerDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.CastAbilityServerDebugEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ProjectM.PrefabGUID abilityGroup = clientEvent.AbilityGroup
		ulong local7 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAndComplete = .GetNetworkIdMapAndComplete()

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.EntityInput componentData2 = this.GetComponentData<ProjectM.EntityInput>()
		    System.Single single = componentData2.AimPosition.z
		    this. = constant41
		    Unity.Mathematics.float3 aimDirection = componentData2.AimDirection
		    this.m_StatePtr = single
		    Unity.Mathematics.float3 aimPositionPlane = componentData2.AimPositionPlane
		    this. = aimDirection
		    System.Int32 version = componentData2.HoveredEntity.Version
		    this._Query.__seqno = aimPositionPlane
		    ProjectM.InputState state = componentData2.State
		    this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = version
		    ProjectM.InputFlag inputsDown = componentData2.State.InputsDown
		    this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = state
		    ProjectM.InputFlag inputsUpInThisContext = componentData2.State.InputsUpInThisContext
		    this.<>JumpToNextBloodMoon_LambdaJob1_entityQuery.__seqno = inputsDown
		    this. = inputsUpInThisContext
		    System.Single single2 = componentData2.AimPosition.z
		    this. = constant42
		    Unity.Mathematics.float3 aimDirection2 = componentData2.AimDirection
		    this.m_StatePtr = single2
		    Unity.Mathematics.float3 aimPositionPlane2 = componentData2.AimPositionPlane
		    this. = aimDirection2
		    System.Int32 version2 = componentData2.HoveredEntity.Version
		    this._Query.__seqno = aimPositionPlane2
		    ProjectM.InputState state2 = componentData2.State
		    this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = version2
		    this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = state2

		    T value = .Value
		      = .

		    T value2 = .Value
		      = .

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .
		    ulong local37 = 0
		    System.Int64 local38 = 1

		    if (local38 == 0)
		    else
		        ulong local40 = 0

		        System.Single single3 = Unity.Mathematics.math.length()
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant61
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant61
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant61
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant61
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant62
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant62
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40
		      = entityManager3.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant62
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = local40

		    .SetComponentData<ProjectM.EntityInput>()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.TargetDirection componentData3 = this.GetComponentData<ProjectM.TargetDirection>()
		      = componentData3.

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    .SetComponentData<ProjectM.TargetDirection>(local7, local7) //(Entity entity, T componentData)

		    [instruction error - managed method being called is null]
		      = entityManager5.

		    [instruction error - managed method being called is null]
		      = local7.

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    [instruction error - managed method being called is null]

		    .SetComponentData<Unity.Transforms.Rotation>()

		    Unity.Entities.World world2 = base.World

		    ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		    System.Int32 local67 = abilityGroup.GuidHash

		    System.Boolean boolean2 = world2.TryGetValue()

		    if (boolean2 == False)
                goto INSN_181479217
            endif
		    ulong local69 = 0

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    ProjectM.PrefabGUID componentData4 = .GetComponentData<ProjectM.PrefabGUID>(local69) //(Entity entity)
		    System.Int32 local73 = componentData4.GuidHash

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    ProjectM.AbilityBar_Shared componentData5 = this.GetComponentData<ProjectM.AbilityBar_Shared>()
		    System.Single globalCooldown = componentData5.GlobalCooldown
		    this. = constant103
		    System.Single castTime = componentData5.CastTime
		    this.m_StatePtr = globalCooldown
		    System.Int32 serverInterruptCounter = componentData5.ServerInterruptCounter
		    this. = castTime
		    ProjectM.PrefabGUID forceCastGroup = componentData5.ForceCastGroup
		    this._Query.__seqno = serverInterruptCounter
		    ProjectM.NetworkedEntity castAbility = componentData5.CastAbility
		    this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = forceCastGroup
		    Unity.Entities.Entity _Entity = componentData5.PreviousCastGroup._Entity
		    this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = castAbility
		    System.Int32 version3 = componentData5.PreviousCastAbility._Entity.Version
		    this.<>JumpToNextBloodMoon_LambdaJob1_entityQuery.__seqno = _Entity
		    ProjectM.ModifiableFloat travelCooldownModifier = componentData5.TravelCooldownModifier
		    this.<>JumpToNextBloodMoon_LambdaJob2_entityQuery = version3
		    System.Single _Value = componentData5.WeaponCooldownModifier._Value
		    System.UInt16 _Identifier = componentData5.SpellCooldownModifier._Identifier
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = travelCooldownModifier
		    this.<>SetTimeOfDay_LambdaJob0_entityQuery.__seqno = _Value
		    this.<>SetTimeOfDay_LambdaJob1_entityQuery = _Identifier

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		      = entityManager9.
		    this. = constant105
		      = entityManager9.
		    this.m_StatePtr = _Value
		      = entityManager9.
		    this. = constant105
		      = entityManager9.
		    this._Query.__seqno = _Value
		      = entityManager9.
		    this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = constant105
		      = entityManager9.
		    this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = _Value
		      = entityManager9.
		    this.<>JumpToNextBloodMoon_LambdaJob1_entityQuery.__seqno = constant105
		      = entityManager9.
		    this.<>JumpToNextBloodMoon_LambdaJob2_entityQuery = _Value
		      = entityManager9.
		      = entityManager9.
		    this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = constant105
		    this.<>SetTimeOfDay_LambdaJob0_entityQuery.__seqno = _Value
		    this.<>SetTimeOfDay_LambdaJob1_entityQuery = entityManager9

		    .SetComponentData<ProjectM.AbilityBar_Shared>(local7, local7) //(Entity entity, T componentData)

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem2._PrefabGuidToEntityMap

		    System.Boolean boolean3 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()
		    return

		    INSN_181479217:
		else
		endif
        

		System.String string = System.String.Format("CastAbilityServerDebugEvent: Unable to find entity with networkId: {0}", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetUserContentDebugEvent(System.Int32 fromUserIndex, ProjectM.Network.SetUserContentDebugEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)

		ProjectM.Network.User component = .GetComponent<ProjectM.Network.User>()
		System.UInt64 platformId = component.PlatformId
		ProjectM.NetworkedEntity localCharacter = component.LocalCharacter
		  = component.
		System.Byte byte0002 = component.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = component.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = component.CharacterName.bytes.byte0050
		  = component.

		base.SetComponent<ProjectM.Network.User>()

		ProjectM.UserContentUtility.UpdateUserContent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void SetMovementSpeed(Unity.Entities.Entity entity, ProjectM.Network.FromCharacter from)
		System.Int32 120 = 120
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Movement>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.FloatModificationBuffer>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.SetMovementSpeedDebugEvent componentData = this.GetComponentData<ProjectM.Network.SetMovementSpeedDebugEvent>(entity) //(Entity entity)
		        ulong local16 = 0

		        if (local16 <= )

		            Unity.Entities.World world = base.World

		            ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()
		            ulong local20 = 0

		            ProjectM.ModificationStructure modificationStruct = world.GetModificationStruct()

		            [instruction error - managed method being called is null]

		            if (modificationStruct == 0)
		                ProjectM.ModificationId _MovementSpeedModificationId = this._MovementSpeedModificationId

		                System.Boolean boolean3 = .ModifyModification(_MovementSpeedModificationId, local20, local4) //(ModificationId id, Single modValue, DynamicBuffer`1 modifications)
		            else

		                ProjectM.ModificationId modificationId = .ApplyModification()
		            else

		                [instruction error - managed method being called is null]

		                if (componentData == 0)
		                    ProjectM.ModificationId _MovementSpeedModificationId2 = this._MovementSpeedModificationId

		                    System.Boolean boolean4 = .RemoveModification(_MovementSpeedModificationId2, local4) //(ModificationId id, DynamicBuffer`1 modifications)
		                endif
                        
		                ulong local38 = 0
		            endif
                    
		            this._MovementSpeedModificationId = local38
		        endif
                

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        this.SetComponentData<ProjectM.Movement>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void ApplyBuff(ProjectM.Network.FromCharacter from, ProjectM.Network.ApplyBuffDebugEvent applyBuffDebugEvent)
		ProjectM.PrefabGUID local3 = applyBuffDebugEvent.BuffPrefabGUID
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 376
		ulong local7 = 0
		ulong local8 = 0

		Unity.Entities.World local9 = base.World

		ProjectM.PrefabCollectionSystem local10 = local9.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ulong local11 = 0

		Unity.Entities.World local12 = base.World

		ProjectM.ProgressionDependencySystem local13 = local12.GetOrCreateSystem<ProjectM.ProgressionDependencySystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local14 = local10._PrefabGuidToEntityMap
		System.Int32 local15 = local3.GuidHash

		System.Boolean local16 = .TryGetValue(local15, local4) //(TKey key, TValue& item)

		if (local16 != False)
		    ulong local17 = 0

		    ProjectM.BuffUtility/GetBuffComponentsFuncs local18 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		    System.Int64 local19 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void .cctor()
		. = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>JumpToNextBloodMoon_LambdaJob0_entityQuery = constant85
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant95 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("JumpToNextBloodMoon_LambdaJob0", {'constant95' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>JumpToNextBloodMoon_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerTime>()
		local25[0] = componentType2
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>JumpToNextBloodMoon_LambdaJob1_entityQuery = constant110
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant120 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("JumpToNextBloodMoon_LambdaJob1", {'constant120' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>JumpToNextBloodMoon_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local37 = 1
		Unity.Entities.EntityQueryDesc[] local38 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local38[0] = entityQueryDesc3
		System.Int64 local41 = 1
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local42[0] = componentType3
		entityQueryDesc3.All = local42

		[instruction error - managed method being called is null]
		this.<>JumpToNextBloodMoon_LambdaJob2_entityQuery = constant135
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local47 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local47, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local51 = 0
		ulong local52 = 0
		System.Int32 constant145 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("JumpToNextBloodMoon_LambdaJob2", {'constant145' (constant value of type System.UInt16)}, local51, local52) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>JumpToNextBloodMoon_LambdaJob2_profilerMarker = intPtr3
		System.Int64 local54 = 1
		Unity.Entities.EntityQueryDesc[] local55 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local55[0] = entityQueryDesc4
		System.Int64 local58 = 1
		Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local59[0] = componentType4
		entityQueryDesc4.All = local59

		[instruction error - managed method being called is null]
		this.<>SetTimeOfDay_LambdaJob0_entityQuery = constant160
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local64 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local64, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local68 = 0
		ulong local69 = 0
		System.Int32 constant170 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetTimeOfDay_LambdaJob0", {'constant170' (constant value of type System.UInt16)}, local68, local69) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetTimeOfDay_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local71 = 1
		Unity.Entities.EntityQueryDesc[] local72 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local72[0] = entityQueryDesc5
		System.Int64 local75 = 1
		Unity.Entities.ComponentType[] local76 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerTime>()
		local76[0] = componentType5
		entityQueryDesc5.All = local76

		[instruction error - managed method being called is null]
		this.<>SetTimeOfDay_LambdaJob1_entityQuery = constant185
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local81 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local81, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local85 = 0
		ulong local86 = 0
		System.Int32 constant195 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetTimeOfDay_LambdaJob1", {'constant195' (constant value of type System.UInt16)}, local85, local86) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetTimeOfDay_LambdaJob1_profilerMarker = intPtr5
		System.Int64 local88 = 1
		Unity.Entities.EntityQueryDesc[] local89 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local89[0] = entityQueryDesc6
		System.Int64 local92 = 1
		Unity.Entities.ComponentType[] local93 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local93[0] = componentType6
		entityQueryDesc6.All = local93

		[instruction error - managed method being called is null]
		this.<>SetTimeOfDay_LambdaJob2_entityQuery = constant210
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local98 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local98, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local102 = 0
		ulong local103 = 0
		System.Int32 constant220 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetTimeOfDay_LambdaJob2", {'constant220' (constant value of type System.UInt16)}, local102, local103) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetTimeOfDay_LambdaJob2_profilerMarker = intPtr6
		System.Int64 local105 = 1
		Unity.Entities.EntityQueryDesc[] local106 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local106[0] = entityQueryDesc7
		System.Int64 local109 = 2
		Unity.Entities.ComponentType[] local110 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AchievementData>()
		local110[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local110[1] = componentType8
		entityQueryDesc7.All = local110
		entityQueryDesc7.Options = 1

		[instruction error - managed method being called is null]
		this.<>CompleteJournal_LambdaJob0_entityQuery = constant238
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local116 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local116, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CompleteJournal_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		ulong local117 = 0
		ulong local118 = 0
		System.Int32 constant244 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CompleteJournal_LambdaJob0", {'constant244' (constant value of type System.UInt16)}, local117, local118) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CompleteJournal_LambdaJob0_profilerMarker = intPtr7
		System.Int64 local120 = 1
		Unity.Entities.EntityQueryDesc[] local121 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local121[0] = entityQueryDesc8
		System.Int64 local124 = 1
		Unity.Entities.ComponentType[] local125 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityCooldownState>()
		local125[0] = componentType9
		entityQueryDesc8.All = local125

		[instruction error - managed method being called is null]
		this.<>ResetCooldowns_LambdaJob0_entityQuery = constant259
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local130 = 0

		jobChunkRunWithoutJobSystemDelegate14..ctor(local130, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate15 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate15
		ulong local134 = 0
		ulong local135 = 0
		System.Int32 constant269 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ResetCooldowns_LambdaJob0", {'constant269' (constant value of type System.UInt16)}, local134, local135) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ResetCooldowns_LambdaJob0_profilerMarker = intPtr8
		System.Int64 local137 = 1
		Unity.Entities.EntityQueryDesc[] local138 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc9 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc9..ctor()
		local138[0] = entityQueryDesc9
		System.Int64 local141 = 2
		Unity.Entities.ComponentType[] local142 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityChargesState>()
		local142[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityChargesData>()
		local142[1] = componentType11
		entityQueryDesc9.All = local142

		[instruction error - managed method being called is null]
		this.<>ResetCooldowns_LambdaJob1_entityQuery = constant287
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate16 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local148 = 0

		jobChunkRunWithoutJobSystemDelegate16..ctor(local148, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate17 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate17
		ulong local152 = 0
		ulong local153 = 0
		System.Int32 constant297 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ResetCooldowns_LambdaJob1", {'constant297' (constant value of type System.UInt16)}, local152, local153) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ResetCooldowns_LambdaJob1_profilerMarker = intPtr9
		System.Int64 local155 = 1
		Unity.Entities.EntityQueryDesc[] local156 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc10 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc10..ctor()
		local156[0] = entityQueryDesc10
		System.Int64 local159 = 1
		Unity.Entities.ComponentType[] local160 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Energy>()
		local160[0] = componentType12
		entityQueryDesc10.All = local160

		[instruction error - managed method being called is null]
		this.<>ResetCooldowns_LambdaJob2_entityQuery = constant312
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate18 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local165 = 0

		jobChunkRunWithoutJobSystemDelegate18..ctor(local165, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate18
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst9 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate19 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst9) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate19
		ulong local169 = 0
		ulong local170 = 0
		System.Int32 constant322 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ResetCooldowns_LambdaJob2", {'constant322' (constant value of type System.UInt16)}, local169, local170) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ResetCooldowns_LambdaJob2_profilerMarker = intPtr10
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local174 = 0

		jobRunWithoutJobSystemDelegate..ctor(local174, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst10 = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst10) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CrashEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local178 = 0
		ulong local179 = 0
		System.Int32 constant332 = 1

		System.IntPtr intPtr11 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CrashEvent_LambdaJob0", {'constant332' (constant value of type System.UInt16)}, local178, local179) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CrashEvent_LambdaJob0_profilerMarker = intPtr11



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerTime>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForJumpToNextBloodMoon_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetTimeOfDay_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetTimeOfDay_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerTime>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetTimeOfDay_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCompleteJournal_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AchievementData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForResetCooldowns_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityCooldownState>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForResetCooldowns_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityChargesState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityChargesData>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForResetCooldowns_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Energy>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnDebugEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnCharmeableDebugEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGiveEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCustomizationEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRandomizeCustomizationEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRandomizeCustomizationEvent2_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeHealthEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeDurabilityEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeBloodEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChangeVBloodEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0_RunWithoutJobSystem_0000068A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob1_RunWithoutJobSystem_00000693$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob2_RunWithoutJobSystem_0000069C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob0_RunWithoutJobSystem_000006A5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob1_RunWithoutJobSystem_000006AE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SetTimeOfDay_LambdaJob2_RunWithoutJobSystem_000006B7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob0_RunWithoutJobSystem_000006C7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob1_RunWithoutJobSystem_000006CE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_ResetCooldowns_LambdaJob2_RunWithoutJobSystem_000006D5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_CrashEvent_LambdaJob0_RunWithoutJobSystem_000006DD$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnDebugEvent_LambdaJob0_RunWithoutJobSystem_000006E4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0_RunWithoutJobSystem_000006ED$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return


