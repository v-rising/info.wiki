Type: ClaimAchievementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ProgressionDependencySystem existingSystem2 = world2.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.SpawnBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.DestroyBarrier existingSystem5 = world5.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem5

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant30
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClaimAchievementEvent>()
		local19[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local19[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant39

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.ClaimAchievementEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.ClaimAchievementEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local3 < )
		    local3 += local3

		    this.HandleEvent()
		    local3 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _Query = this._Query

		.DestroyEntity(_Query) //(EntityQuery entityQuery)
		local3 += 1
		throw new System.MissingMethodException()

		if (constant20 != 0)
            goto INSN_1849B95DE
        endif

		if (local3 == 0)
            goto INSN_1849B95B6
        endif
		System.Int32 -1 = 4294967295

		if ( != 116)
            goto INSN_1849B95B6
        endif

		INSN_1849B95B6:
		throw new System.MissingMethodException()

		if (constant27 != 0)
            goto INSN_1849B95E9
        endif
		return

		INSN_1849B95DE:

		INSN_1849B95E9:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void HandleEvent(ProjectM.Network.ClaimAchievementEvent claimAchievement, ProjectM.Network.FromCharacter fromCharacter)
		ProjectM.PrefabGUID local3 = claimAchievement.Achievement
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>()

		if (boolean != False)
		    ulong local9 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.AchievementClaimedElement>(local9) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        System.Int32 local14 = local3.GuidHash

		        System.Boolean boolean3 = .TryGetValue(local14, local5) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.AchievementSubTaskEntry>(local5) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> buffer = this.GetBuffer<ProjectM.AchievementClaimedElement>()

		                System.Int32 length = .Length

		                if (length > 0)

		                    ProjectM.AchievementClaimedElement item = .Item
		                    System.Int32 local26 = local3.GuidHash
		                    ProjectM.PrefabGUID local27 = item.AchievementPrefabGuid

		                    [instruction error - managed method being called is null]

		                    if (item != 0)
                                goto INSN_1849B906B
                            endif
		                    local5 += 1

		                    System.Int32 length2 = .Length
		                endif
                        

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AchievementSubTaskEntry> buffer2 = this.GetBuffer<ProjectM.AchievementSubTaskEntry>()

		                System.Int32 length3 = .Length

		                if (length3 <= 0)
                            goto INSN_1849B906B
                        endif

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AchievementInProgressElement> buffer3 = this.GetBuffer<ProjectM.AchievementInProgressElement>()

		                System.Int32 length4 = .Length

		                if (length4 <= 0)
                            goto INSN_1849B903D
                        endif

		                ProjectM.AchievementSubTaskEntry item2 = .Item
		                ProjectM.PrefabGUID local39 = item2.PrefabGuid
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		                System.Int32 local42 = local39.GuidHash

		                System.Boolean boolean5 = .TryGetValue(local42, local5) //(TKey key, TValue& item)

		                if (boolean5 == False)
                            goto INSN_1849B909B
                        endif

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                ProjectM.AchievementSubTaskData componentData = this.GetComponentData<ProjectM.AchievementSubTaskData>()
		                System.Int32 local47 = local39.GuidHash

		                System.Boolean isSubTaskCompleted = this.IsSubTaskCompleted()

		                if (isSubTaskCompleted == False)
                            goto INSN_1849B906B
                        endif
		                local5 += 1

		                System.Int32 length5 = .Length

		                INSN_1849B903D:
		                System.Int32 local50 = local3.GuidHash

		                this.CompleteAchievement()
		            endif
                    
		        endif
                
		    endif
            
		    return

		    INSN_1849B909B:

		    System.String string = System.String.Format("Achievement Prefab {0} has broken SubTask list at index {1}.", local52, local52) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void CompleteAchievement(ProjectM.PrefabGUID achievementPrefabGuid, Unity.Entities.Entity userEntity, Unity.Entities.Entity characterEntity, Unity.Entities.Entity achievementOwnerEntity, System.Boolean logOnDuplicate)
		. = 18446744073709551614
		System.Int32 local6 = achievementPrefabGuid.GuidHash
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 136
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 688
		ulong local14 = 0
		ulong local15 = 0

		Unity.Entities.EntityManager local16 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> local17 = .GetBuffer<ProjectM.AchievementClaimedElement>()

		System.Int32 local19 = .Length

		if (local19 > 0)

		    ProjectM.AchievementClaimedElement local20 = .Item
		    ulong local21 = 0
		    ProjectM.PrefabGUID local22 = local20.AchievementPrefabGuid

		    [instruction error - managed method being called is null]

		    if (local20 != 0)
                goto INSN_1849B8749
            endif
		    local8 += 1

		    System.Int32 local23 = .Length
		endif
        
		ProjectM.PrefabCollectionSystem local24 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local25 = local24._PrefabGuidToEntityMap

		System.Boolean local26 = .TryGetValue(local6, local8) //(TKey key, TValue& item)

		if (local26 == False)
            goto INSN_1849B87F1
        endif
		ulong local27 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ProjectM.GameDataSystem local28 = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> local29 = local28.<ItemHashLookupMap>k__BackingField
		ulong local30 = 0

		Unity.Entities.EntityManager local31 = base.EntityManager

		ProjectM.Network.User local32 = .GetComponentData<ProjectM.Network.User>()
		ProjectM.NetworkedEntity local34 = local32.LocalCharacter
		System.UInt64 local35 = local32.PlatformId
		  = local32.
		System.Byte local36 = local32.CharacterName.bytes.offset0016.byte0002
		System.Byte local37 = local32.CharacterName.bytes.offset0032.byte0002
		System.Byte local38 = local32.CharacterName.bytes.byte0050
		  = local32.
		ulong local39 = 0

		Unity.Entities.EntityManager local40 = base.EntityManager

		Unity.Transforms.Translation local41 = .GetComponentData<Unity.Transforms.Translation>()
		ulong local42 = 0

		Unity.Entities.EntityManager local43 = base.EntityManager

		Unity.Transforms.Rotation local44 = .GetComponentData<Unity.Transforms.Rotation>()
		ulong local45 = 0

		Unity.Entities.EntityManager local46 = base.EntityManager

		System.Boolean local47 = .HasComponent<ProjectM.AchievementData>(local8) //(Entity entity)

		if (local47 == False)
            goto INSN_1849B8B7A
        endif
		ulong local48 = 0

		Unity.Entities.EntityManager local49 = base.EntityManager

		ProjectM.AchievementData local50 = .GetComponentData<ProjectM.AchievementData>(local8) //(Entity entity)
		ulong local51 = 0

		[instruction error - managed method being called is null]
		ulong local52 = 0
		ProjectM.PrefabGUID local53 = local50.Reward
		ProjectM.PrefabGUID local54 = local50.Reward

		[instruction error - managed method being called is null]

		if (local50 == 0)
            goto INSN_1849B8B7A
        endif
		ProjectM.PrefabCollectionSystem local55 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local56 = local55._PrefabGuidToEntityMap
		ProjectM.PrefabGUID local57 = local50.Reward

		Unity.Entities.Entity local58 = .Item
		ulong local59 = 0

		Unity.Entities.Entity local60 = .Instantiate(local58) //(Entity e)
		ulong local61 = 0

		Unity.Entities.EntityManager local62 = .EntityManager

		System.Boolean local63 = .HasComponent<ProjectM.EntityOwner>(local58) //(Entity entity)

		if (local63 == False)
            goto INSN_1849B856E
        endif
		ulong local65 = 0

		.AssertEntitySpawnedWithinECB(local60) //(Entity entity)
		  = .

		[instruction error - managed method being called is null]

		INSN_1849B856E:
		ulong local66 = 0

		Unity.Entities.EntityManager local67 = .EntityManager

		System.Boolean local68 = .HasComponent<ProjectM.ProgressionGain>(local58) //(Entity entity)

		if (local68 == False)
            goto INSN_1849B89A6
        endif
		ulong local69 = 0

		Unity.Entities.EntityManager local70 = .EntityManager

		ProjectM.ProgressionMapper local71 = .GetComponentData<ProjectM.ProgressionMapper>()
		  = local71.
		ulong local72 = 0

		Unity.Entities.EntityManager local73 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> local74 = .GetBuffer<ProjectM.UnlockedProgressionElement>()
		ProjectM.PrefabGUID local76 = local50.Reward

		System.Int32 local77 = .Add(local76) //(T elem)
		ProjectM.PrefabGUID local78 = local50.Reward

		Unity.Entities.Entity local79 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		ulong local80 = 0

		Unity.Entities.EntityManager local81 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> local82 = .GetBuffer<ProjectM.ProgressionBookTechElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> local84 = .GetEnumerator()

		System.Boolean local86 = .MoveNext()

		if (local86 == False)
            goto INSN_1849B8814
        endif

		ProjectM.ProgressionBookTechElement local87 = .Current
		ProjectM.PrefabGUID local88 = local87.Tech
		ProjectM.PrefabGUID local89 = local87.Tech

		System.Int32 local90 = .Add(local89) //(T elem)
		System.Int32 local91 = local88.GuidHash

		Unity.Entities.Entity local92 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()

		INSN_1849B8749:

		if ( == local8)
            goto INSN_1849B87F1
        endif

		System.String local93 = System.String.Format("User: {0}:{1} tried to unlock achievement: {2} although it was already unlocked!", local92, local92, local92) //(String format, Object arg0, Object arg1, Object arg2)
		ulong local94 = 0

		UnityEngine.Debug.LogError(local93) //(Object message)

		INSN_1849B87F1:
		return

		INSN_1849B8814:
		local8 += 1
		ulong local96 = 0

		.Dispose()

		if (local6 != 0)
            goto INSN_1849B8C35
        endif

		if (local8 == 0)
            goto INSN_1849B88BB
        endif
		System.Int32 -1 = 4294967295

		INSN_1849B88BB:

		ProjectM.ProgressionUtility/UpdateUnlockedJobData local98 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		System.Int64 local99 = 5
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> local100 = local98.ProgressionDependencyMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> local101 = local98.ProgressionUserContentFlagsDependencyMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> local102 = local98.ProgressionBookRecipesFromEntity
		  = local98.



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Boolean IsSubTaskCompleted(ProjectM.PrefabGUID prefabGuid, System.Int32 requiredCompletedCount, Unity.Entities.DynamicBuffer`1<ProjectM.AchievementInProgressElement> subAchievementInProgressList)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = subAchievementInProgressList.Length

		if (length > 0)

		    ProjectM.AchievementInProgressElement item = subAchievementInProgressList.Item
		    ProjectM.PrefabGUID local10 = item.AchievementPrefabGuid

		    [instruction error - managed method being called is null]

		    if (item == 0)
                goto INSN_1849B91D6
            endif
		    local6 += 1

		    System.Int32 length2 = subAchievementInProgressList.Length
		endif
        
		return local5

		INSN_1849B91D6:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimAchievementSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


