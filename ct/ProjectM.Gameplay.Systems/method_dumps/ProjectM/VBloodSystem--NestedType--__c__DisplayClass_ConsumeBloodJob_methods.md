Type: <>c__DisplayClass_ConsumeBloodJob


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.ControlledBy item = .Item

		if ( > local3)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (item != 0)
		        ProjectM.VBloodSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		        if (boolean != False)
		            ProjectM.VBloodSystem <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		            ProjectM.VBloodSystem <>4__this3 = this.<>4__this

		            System.Boolean boolean2 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		            if (boolean2 == False)
		                ProjectM.VBloodSystem <>4__this4 = this.<>4__this
		                ulong local21 = 0

		                Unity.Entities.EntityManager entityManager3 = <>4__this4.EntityManager

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.UnlockedVBlood>()

		                if (boolean3 != False)
		                    ProjectM.VBloodSystem <>4__this5 = this.<>4__this
		                    System.Collections.Generic.HashSet`1<ProjectM.PrefabGUID> allVBloods = <>4__this5.AllVBloods

		                    System.Boolean boolean4 = allVBloods.Contains(local21) //(T item)

		                    if (boolean4 != False)
		                        ProjectM.VBloodSystem <>4__this6 = this.<>4__this
		                        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this6._PrefabCollectionSystem
		                        ulong local30 = 0

		                        ProjectM.ProgressionUtility/UpdateUnlockedJobData updateUnlockedJobData = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		                        System.Int32 5 = 5
		                        Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap = updateUnlockedJobData.ProgressionDependencyMap
		                        allVBloods. = constant46
		                        allVBloods. = progressionDependencyMap
		                        allVBloods. = constant46
		                        allVBloods. = progressionDependencyMap
		                        allVBloods. = constant46
		                        allVBloods. = progressionDependencyMap
		                        allVBloods. = constant46
		                        allVBloods. = progressionDependencyMap

		                        if (<>4__this6 == 0)
		                            allVBloods. = constant46
		                            allVBloods._buckets = progressionDependencyMap
		                            allVBloods._count = constant46
		                            ProjectM.VBloodSystem <>4__this7 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager4 = <>4__this7.EntityManager
		                            ProjectM.VBloodSystem <>4__this8 = this.<>4__this
		                            Unity.Entities.SystemState* m_StatePtr = _PrefabCollectionSystem.m_StatePtr
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = constant52
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = m_StatePtr
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = constant52
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = m_StatePtr
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = constant52
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = m_StatePtr
		                              = _PrefabCollectionSystem.
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = constant52
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = m_StatePtr

		                            if (<>4__this8 != 0)
                                        goto INSN_181A1E970
                                    endif
		                            Unity.Entities.SystemState* m_StatePtr2 = _PrefabCollectionSystem.m_StatePtr
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = constant53
		                            System.UInt64 __seqno = _PrefabCollectionSystem._RegisterPrefabQuery.__seqno
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = m_StatePtr2
		                            <>4__this7.<>ConsumeBloodJob_profilerMarker = __seqno

		                            ProjectM.VBloodSystem.UnlockProgression()
		                            ProjectM.VBloodSystem <>4__this9 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager5 = <>4__this9.EntityManager

		                            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodProgressionUnlockData>()

		                            if (boolean5 == False)
                                        goto INSN_181A1EC28
                                    endif
		                            ProjectM.VBloodSystem <>4__this10 = this.<>4__this
		                            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = <>4__this10._PrefabCollectionSystem

		                            Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem2.NetworkedSequencePrefab

		                            Unity.Entities.Entity entity = .Instantiate(networkedSequencePrefab) //(Entity e)
		                            ulong local57 = 0

		                            [instruction error - managed method being called is null]
		                              = local57.

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]
		                            ProjectM.VBloodSystem <>4__this11 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager6 = <>4__this11.EntityManager

		                            Unity.Transforms.Translation componentData = <>4__this11.GetComponentData<Unity.Transforms.Translation>()
		                              = componentData.

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]
		                            ProjectM.VBloodSystem <>4__this12 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager7 = <>4__this12.EntityManager

		                            Unity.Transforms.Rotation componentData2 = <>4__this12.GetComponentData<Unity.Transforms.Rotation>()

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            INSN_181A1EC28:

		                            System.Int32 int32 = .Add(entity) //(T elem)

		                            T item2 = .Item
		                              = .
		                              = .
		                              = .
		                              = .
		                              = .
		                              = .
		                              = .

		                            Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		                        endif
                                
		                        item += 1
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void ReadFromDisplayClass(ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.VBloodConsumed> eventBuffer = displayClass.eventBuffer
		this.eventBuffer = eventBuffer
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = displayClass.prefabMapping
		this.prefabMapping = prefabMapping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void WriteToDisplayClass(ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.eventBuffer = constant1
		ProjectM.VBloodSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = this.prefabMapping
		displayClass.prefabMapping = prefabMapping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	System.Void ScheduleTimeInitialize(ProjectM.VBloodSystem componentSystem, ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ControlledBy_0 = constant13
		this._ComponentDataFromEntity_ControlledBy_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant15
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob <>c__DisplayClass_ConsumeBloodJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob>()
		return


