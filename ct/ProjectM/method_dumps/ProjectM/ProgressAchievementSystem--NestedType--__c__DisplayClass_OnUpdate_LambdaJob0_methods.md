Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ProgressAchievementEventV2& progressAchievementEvent)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		this.DestroyEntity(entity) //(Entity e)
		Unity.Entities.Entity user = progressAchievementEvent.User
		Unity.Entities.EntityManager entityManager = this.entityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>(entityManager, user, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.AchievementInProgressElement>(local4) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent<ProjectM.AchievementClaimedElement>(local4) //(Entity entity)

		        if (boolean3 != False)
		            Unity.Entities.Entity user2 = progressAchievementEvent.User
		            Unity.Entities.EntityManager entityManager2 = this.entityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>(entityManager2, user2, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean4 != False)

		                Unity.Entities.DynamicBuffer`1<T> item = .Item
		                System.Int32 2 = 2

		                ..ctor(2) //(Allocator allocator)

		                if (progressAchievementEvent.ProgressType == constant47)

		                    System.Boolean boolean5 = .TryGetValue()

		                    if (boolean5 != False)

		                        System.Boolean boolean6 = .HasComponent<ProjectM.VBloodConsumeSource>(local4) //(Entity entity)

		                        if (boolean6 != False)

		                            .Add()
		                        else

		                            Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		                            ulong local22 = 0

		                            if (local22 < )
		                                Unity.Collections.NativeArray`1<Unity.Entities.Entity> subAchievements = this.subAchievements

		                                ProjectM.AchievementSubTaskData componentData = .GetComponentData<ProjectM.AchievementSubTaskData>()
		                                ProjectM.EntityCategory entityCategory = componentData.EntityCategory
		                                ProjectM.AchievementProgressType progressType = componentData.ProgressType

		                                ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>()
		                                Unity.Collections.NativeArray`1<Unity.Entities.Entity> achievements = this.achievements
		                                System.Int32 local31 = componentData2.GuidHash
		                                Unity.Entities.EntityManager entityManager3 = this.entityManager

		                                System.Boolean boolean7 = ProjectM.ProgressAchievementSystem.TryGetParentAchievementEntity()

		                                if (boolean7 != False)
		                                    ulong local34 = 0
		                                    ulong local35 = 0

		                                    ProjectM.AchievementData componentData3 = .GetComponentData<ProjectM.AchievementData>(local4) //(Entity entity)

		                                    ProjectM.PrefabGUID componentData4 = .GetComponentData<ProjectM.PrefabGUID>(local4) //(Entity entity)
		                                    System.Int32 local38 = componentData4.GuidHash

		                                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                                    System.Boolean boolean8 = .MoveNext()

		                                    if (boolean8 != False)

		                                        ProjectM.AchievementClaimedElement current = .Current
		                                        ProjectM.PrefabGUID local43 = current.AchievementPrefabGuid
		                                        ulong local44 = 0

		                                        [instruction error - managed method being called is null]
		                                        ProjectM.PrefabGUID local46 = current.AchievementPrefabGuid
		                                        ProjectM.PrefabGUID local47 = componentData3.Reward

		                                        [instruction error - managed method being called is null]

		                                        if (current != 0)
		                                            ProjectM.PrefabGUID local49 = componentData3.Reward
		                                            System.Int32 local50 = local43.GuidHash

		                                            [instruction error - managed method being called is null]
		                                            System.Int64 local51 = 1
		                                        endif
                                                
		                                        System.Int32 local53 = local43.GuidHash

		                                        [instruction error - managed method being called is null]

		                                        if (current != 0)
		                                            local6 += 1
		                                        else
		                                            local6 += 1
		                                        endif
                                                

		                                        .Dispose()

		                                        if (local5 != 0)
                                                    goto INSN_181A3579F
                                                endif

		                                        if (local6 == 0)
                                                    goto INSN_181A35492
                                                endif
		                                        System.Int32 -1 = 4294967295

		                                        INSN_181A35492:

		                                        if (local35 != 0)
                                                    goto INSN_181A35633
                                                endif
		                                        ulong local58 = 0

		                                        [instruction error - managed method being called is null]
		                                        ProjectM.PrefabGUID local60 = componentData3.Reward

		                                        [instruction error - managed method being called is null]

		                                        if (-1 == 0)
                                                    goto INSN_181A354BF
                                                endif

		                                        if (local34 == 0)
                                                    goto INSN_181A35633
                                                endif

		                                        INSN_181A354BF:

		                                        if ( != -1)
                                                    goto INSN_181A3563B
                                                endif

		                                        if (constant97 != 0)
                                                    goto INSN_181A35507
                                                endif

		                                        [instruction error - managed method being called is null]

		                                        if (constant97 != 0)
                                                    goto INSN_181A3563B
                                                endif

		                                        INSN_181A35507:

		                                        if (constant100 != 4)
                                                    goto INSN_181A35532
                                                endif

		                                        [instruction error - managed method being called is null]

		                                        if (constant100 != 0)
                                                    goto INSN_181A3563B
                                                endif

		                                        INSN_181A35532:

		                                        if (constant103 > 1)
                                                    goto INSN_181A355DA
                                                endif

		                                        System.Boolean boolean9 = local4.TryGetValue()

		                                        if (boolean9 == False)
                                                    goto INSN_181A35643
                                                endif

		                                        System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityCategory>(local4, local4, local4) //(EntityManager entityManager, Entity entity, T& component)

		                                        if (boolean10 == False)
                                                    goto INSN_181A35643
                                                endif

		                                        if (constant112 != 1)
                                                    goto INSN_181A355BD
                                                endif

		                                        System.Boolean isSame = .IsSame(local4) //(EntityCategory other)

		                                        if (isSame == False)
                                                    goto INSN_181A35643
                                                endif

		                                        INSN_181A355BD:

		                                        if (constant116 != 2)
                                                    goto INSN_181A355DA
                                                endif

		                                        System.Boolean isSameMaterial = .IsSameMaterial(local4) //(EntityCategory other)

		                                        if (isSameMaterial == False)
                                                    goto INSN_181A35643
                                                endif

		                                        INSN_181A355DA:

		                                        System.Boolean boolean11 = .CheckConditionGroup()

		                                        if (boolean11 == False)
                                                    goto INSN_181A35643
                                                endif

		                                        .Add()
		                                        local22 += 1

		                                        INSN_181A35633:

		                                        INSN_181A3563B:
		                                    endif
                                            
		                                    local22 += 1
		                                endif
                                        
		                            endif
                                    
		                            ulong local72 = 0

		                            System.Int32 length = .Length

		                            if (local72 >= length)
                                        goto INSN_181A35764
                                    endif

		                            ProjectM.PrefabGUID item3 = .Item
		                            System.Int32 local75 = item3.GuidHash
		                            ulong local76 = 0

		                            System.Int32 length2 = .Length

		                            if (local76 >= length2)
                                        goto INSN_181A35737
                                    endif

		                            ProjectM.AchievementInProgressElement item4 = .Item
		                            ProjectM.PrefabGUID local80 = item4.AchievementPrefabGuid

		                            [instruction error - managed method being called is null]

		                            if (item4 != 0)
                                        goto INSN_181A356E6
                                    endif
		                            local76 += 1

		                            INSN_181A356E6:
		                            ProjectM.AchievementProgressSetType progressSetType = progressAchievementEvent.ProgressSetType

		                            if (progressSetType == constant137)
                                        goto INSN_181A35700
                                    endif

		                            if (progressSetType != constant138)
                                        goto INSN_181A35712
                                    endif
		                            System.Int32 progressAmount = progressAchievementEvent.ProgressAmount

		                            INSN_181A35700:
		                            System.Int32 progressAmount2 = progressAchievementEvent.ProgressAmount

		                            INSN_181A35712:

		                            .set_Item(local76, item4) //(Int32 index, T value)
		                            local72 += 1

		                            INSN_181A35737:
		                            System.Int32 progressAmount3 = progressAchievementEvent.ProgressAmount

		                            System.Int32 int32 = .Add(local75) //(T elem)
		                            local72 += 1

		                            INSN_181A35764:

		                            .Dispose()

		                            if (local5 != 0)
                                        goto INSN_181A357AA
                                    endif
		                        endif
                                
		                        return

		                        INSN_181A3579F:

		                        INSN_181A357AA:



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ProgressAchievementSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.commandBuffer = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> subAchievements = displayClass.subAchievements
		this.subAchievements = subAchievements
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> achievements = displayClass.achievements
		this.achievements = achievements
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ProgressAchievementSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		displayClass.commandBuffer = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> subAchievements = this.subAchievements
		displayClass.subAchievements = subAchievements
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> achievements = this.achievements
		displayClass.achievements = achievements
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ProgressAchievementEventV2 progressAchievementEventV2 = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ProgressAchievementSystem componentSystem, ProjectM.ProgressAchievementSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ProgressAchievementSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.AchievementInProgressElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.AchievementInProgressElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_AchievementInProgressElement_0 = constant11
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.AchievementClaimedElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AchievementClaimedElement>()
		  = bufferFromEntity2.
		this._BufferFromEntity_AchievementClaimedElement_1 = constant13
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000690$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProgressAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


