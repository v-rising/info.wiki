Type: <>c__DisplayClass_EnqueueTransitionEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void OriginalLambdaBody(ProjectM.SpawnChainTransitionEvent& transitionEvent)
		ulong local2 = 0
		System.Int32 96 = 96
		Unity.Entities.Entity spawnChain = transitionEvent.SpawnChain

		System.Boolean boolean = .HasComponent(spawnChain) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    if (transitionEvent.FromSpawnChainElementIndex == constant26)
		          = .
		        Unity.Entities.Entity fromSpawnChainChild = transitionEvent.FromSpawnChainChild

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            Unity.Entities.DynamicBuffer`1<T> item2 = fromSpawnChainChild.Item
		            ulong local14 = 0

		            System.Int32 length = .Length

		            if (length > 0)

		                T item3 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = transitionEvent.
		                  = transitionEvent.

		                System.Boolean boolean2 = .Equals()

		                if (boolean2 != False)
                            goto INSN_181C1A2FD
                        endif
		                local14 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.

		            System.Int32 int32 = .Add()
		            Unity.Entities.Entity spawnChain2 = transitionEvent.SpawnChain

		            System.Boolean boolean3 = .HasComponent(spawnChain2) //(Entity entity)

		            if (boolean3 != False)
                        goto INSN_181C1A2EF
                    endif

		            .Add()

		            INSN_181C1A2EF:
		            return

		            INSN_181C1A2FD:
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.

		            .set_Item()
		        endif
                

		        if (constant58 == 0)
                    goto INSN_181C1A2EF
                endif
		        System.Object[] local42 = new System.Object[10]
		        Unity.Collections.FixedString64 systemName = this.systemName
		          = this.

		        if (local42 == 0)
                    goto INSN_181C1A3EC
                endif

		        if (local42 == 0)
                    goto INSN_181C1A943
                endif

		        INSN_181C1A3EC:
		        local42[0] = local42
		        Unity.Entities.Entity spawnChain3 = transitionEvent.SpawnChain

		        if (spawnChain3 == 0)
                    goto INSN_181C1A441
                endif

		        if (spawnChain3 == 0)
                    goto INSN_181C1A963
                endif

		        INSN_181C1A441:
		        local42[1] = spawnChain3
		        System.Int32 version = transitionEvent.SpawnChain.Version

		        if (version == 0)
                    goto INSN_181C1A496
                endif

		        if (version == 0)
                    goto INSN_181C1A983
                endif

		        INSN_181C1A496:
		        local42[2] = version
		          = transitionEvent.

		        if (version == 0)
                    goto INSN_181C1A4EE
                endif

		        if (version == 0)
                    goto INSN_181C1A9A3
                endif

		        INSN_181C1A4EE:
		        local42[3] = version
		        System.Int32 fromSpawnChainElementIndex = transitionEvent.FromSpawnChainElementIndex
		        version = fromSpawnChainElementIndex

		        if (fromSpawnChainElementIndex == 0)
                    goto INSN_181C1A543
                endif

		        if (fromSpawnChainElementIndex == 0)
                    goto INSN_181C1A9C3
                endif

		        INSN_181C1A543:
		        local42[4] = version

		        if (constant95 == 0)
                    goto INSN_181C1A595
                endif

		        if (constant95 == 0)
                    goto INSN_181C1A9E3
                endif

		        INSN_181C1A595:
		        local42[5] = constant95
		        Unity.Entities.Entity fromSpawnChainChild2 = transitionEvent.FromSpawnChainChild

		        if (fromSpawnChainChild2 == 0)
                    goto INSN_181C1A5E6
                endif

		        if (fromSpawnChainChild2 == 0)
                    goto INSN_181C1AA03
                endif

		        INSN_181C1A5E6:
		        local42[6] = fromSpawnChainChild2
		        System.Int32 version2 = transitionEvent.FromSpawnChainChild.Version

		        if (version2 == 0)
                    goto INSN_181C1A637
                endif

		        if (version2 == 0)
                    goto INSN_181C1AA23
                endif

		        INSN_181C1A637:
		        local42[7] = version2

		        if (constant117 == 0)
                    goto INSN_181C1A68E
                endif

		        if (constant117 == 0)
                    goto INSN_181C1AA43
                endif

		        INSN_181C1A68E:
		        local42[8] = constant117

		        if (constant125 == 0)
                    goto INSN_181C1A6E5
                endif

		        if (constant125 == 0)
                    goto INSN_181C1AA63
                endif

		        INSN_181C1A6E5:
		        local42[9] = constant125
		    else

		        if (constant134 != 0)
		            System.Object[] local54 = new System.Object[5]
		            Unity.Collections.FixedString64 systemName2 = this.systemName
		              = this.

		            if (local54 == 0)
                        goto INSN_181C1A782
                    endif

		            if (local54 == 0)
                        goto INSN_181C1AA89
                    endif

		            INSN_181C1A782:
		            local54[0] = local54
		            Unity.Entities.Entity spawnChain4 = transitionEvent.SpawnChain

		            if (spawnChain4 == 0)
                        goto INSN_181C1A7D7
                    endif

		            if (spawnChain4 == 0)
                        goto INSN_181C1AAA9
                    endif

		            INSN_181C1A7D7:
		            local54[1] = spawnChain4
		            System.Int32 version3 = transitionEvent.SpawnChain.Version

		            if (version3 == 0)
                        goto INSN_181C1A82C
                    endif

		            if (version3 == 0)
                        goto INSN_181C1AAC9
                    endif

		            INSN_181C1A82C:
		            local54[2] = version3
		              = transitionEvent.

		            if (version3 == 0)
                        goto INSN_181C1A884
                    endif

		            if (version3 == 0)
                        goto INSN_181C1AAE9
                    endif

		            INSN_181C1A884:
		            local54[3] = version3
		            System.Int32 fromSpawnChainElementIndex2 = transitionEvent.FromSpawnChainElementIndex

		            if (fromSpawnChainElementIndex2 == 0)
                        goto INSN_181C1A8D9
                    endif

		            if (fromSpawnChainElementIndex2 == 0)
                        goto INSN_181C1AB09
                    endif

		            INSN_181C1A8D9:
		            local54[4] = fromSpawnChainElementIndex2
		        endif
                

		        System.String string = System.String.Format("{0}.EnqueueTransitionEvents - Ignoring request for {1}:{2} due to Chain not existing. TransitionId: '{3}', Request: {4}", local54) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)
		        return
		        throw new System.NullReferenceException()

		        INSN_181C1A943:

		        INSN_181C1A963:

		        INSN_181C1A983:

		        INSN_181C1A9A3:

		        INSN_181C1A9C3:

		        INSN_181C1A9E3:

		        INSN_181C1AA03:

		        INSN_181C1AA23:

		        INSN_181C1AA43:

		        INSN_181C1AA63:

		        INSN_181C1AA89:

		        INSN_181C1AAA9:

		        INSN_181C1AAC9:

		        INSN_181C1AAE9:

		        INSN_181C1AB09:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void ReadFromDisplayClass(ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0& displayClass)
		Unity.Collections.FixedString64 systemName = displayClass.systemName
		System.Boolean spawnChainDebug = displayClass.spawnChainDebug
		  = displayClass.
		this.spawnChainDebug = spawnChainDebug
		this.systemName = systemName
		System.Byte byte0014 = displayClass.systemName.bytes.offset0016.byte0014
		this. = 
		System.Byte byte00142 = displayClass.systemName.bytes.offset0032.byte0014
		this.systemName.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.NativeList`1<Unity.Entities.Entity> chainsToProcess = displayClass.chainsToProcess
		this.systemName.bytes.offset0032.byte0014 = byte00142
		this.chainsToProcess = chainsToProcess
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void WriteToDisplayClass(ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0& displayClass)
		Unity.Collections.FixedString64 systemName = this.systemName
		  = this.
		displayClass.spawnChainDebug = constant1
		displayClass.systemName = systemName
		System.Byte byte0014 = this.systemName.bytes.offset0016.byte0014
		displayClass. = 
		System.Byte byte00142 = this.systemName.bytes.offset0032.byte0014
		displayClass.systemName.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.NativeList`1<Unity.Entities.Entity> chainsToProcess = this.chainsToProcess
		displayClass.systemName.bytes.offset0032.byte0014 = byte00142
		displayClass.chainsToProcess = chainsToProcess
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpawnChainTransitionEvent spawnChainTransitionEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	System.Void ScheduleTimeInitialize(ProjectM.SpawnChainTransitionSystem componentSystem, ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnChainTransitionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/ActiveChildElement> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpawnChainData/ActiveChildElement>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ActiveChildElement_0 = constant13
		this._ComponentDataFromEntity_ActiveChildElement_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnChainData/QueuedTransitionRequests> bufferFromEntity = .GetBufferFromEntity<ProjectM.SpawnChainData/QueuedTransitionRequests>()
		  = bufferFromEntity.
		this._BufferFromEntity_QueuedTransitionRequests_1 = constant17
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Disabled_2 = constant19
		this._ComponentDataFromEntity_Disabled_2.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents/ProjectM.RunWithoutJobSystem_000018AA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents <>c__DisplayClass_EnqueueTransitionEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents>()
		return


