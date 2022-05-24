Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ChunkWaypointSequence& chunkWaypointSequence, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local5 = 0
		  = translation.
		  = this.
		  = this.
		Unity.Entities.Entity localUserEntity = this.localUserEntity

		System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		if (isWaypointUnlocked != False)

		    System.Boolean isEmpty = localUserEntity.IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)
		              = translation.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        System.Boolean isEmpty2 = localUserEntity.IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_184700A82
                endif

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)
                    goto INSN_18470098C
                endif

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_18470098C:
		        ulong local30 = 0
		    else

		        System.Boolean isEmpty3 = localUserEntity.IsEmpty

		        if (isEmpty3 != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 != False)
		                  = translation.

		                ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            System.Boolean isEmpty4 = localUserEntity.IsEmpty

		            if (isEmpty4 != False)
                        goto INSN_184700A82
                    endif

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 == False)
                        goto INSN_184700A77
                    endif

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_184700A77:

		            INSN_184700A82:

		            System.Boolean isEmpty5 = .IsEmpty

		            if (isEmpty5 != False)
                        goto INSN_184700B04
                    endif

		            System.Boolean boolean5 = .HasComponent()

		            if (boolean5 == False)
                        goto INSN_184700AD9
                    endif
		            ulong local56 = 0

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_184700AD9:

		            .SetComponent<ProjectM.ChunkWaypointSequence>(entity, local56) //(Entity e, T component)

		            INSN_184700B04:

		            System.Boolean isEmpty6 = .IsEmpty

		            if (isEmpty6 != False)
                        goto INSN_184700B7F
                    endif

		            System.Boolean boolean6 = .HasComponent()

		            if (boolean6 == False)
                        goto INSN_184700B51
                    endif

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_184700B51:
		            ulong local67 = 0
		        endif
                

		        .SetComponent<ProjectM.ChunkWaypointSequence>()

		        INSN_184700B7F:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.ChunkWaypointSequenceSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		  = displayClass.
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this. = 
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		this.commandBuffer = commandBuffer
		this.localUserEntity = localUserEntity
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = displayClass.getUnlockedWaypoints
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		this.getUnlockedWaypoints = getUnlockedWaypoints
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = displayClass.getWaypoint
		this.getWaypoint = getWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		this.getWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		this.serverDebugSettings = serverDebugSettings
		this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		this.serverDebugSettings._Initialized = _Initialized
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.ChunkWaypointSequenceSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		  = this.
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass. = 
		Unity.Entities.Entity localUserEntity = this.localUserEntity
		displayClass.commandBuffer = commandBuffer
		displayClass.localUserEntity = localUserEntity
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = this.getUnlockedWaypoints
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		displayClass.getUnlockedWaypoints = getUnlockedWaypoints
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = this.getWaypoint
		displayClass.getWaypoint = getWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		displayClass.getWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		displayClass.serverDebugSettings = serverDebugSettings
		displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = this.serverDebugSettings._Initialized
		displayClass.serverDebugSettings._Initialized = _Initialized
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ChunkWaypointSequence chunkWaypointSequence = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.ChunkWaypointSequenceSystem componentSystem, ProjectM.Sequencer.ChunkWaypointSequenceSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChunkWaypointSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> componentDataFromEntity = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInstance>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SequenceInstance_0 = constant10
		this._ComponentDataFromEntity_SequenceInstance_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00001C73$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.ChunkWaypointSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


