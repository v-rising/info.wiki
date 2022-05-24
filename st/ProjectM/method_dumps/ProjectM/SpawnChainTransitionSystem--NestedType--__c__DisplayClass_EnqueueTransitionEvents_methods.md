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
                            goto INSN_18472AABD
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
                        goto INSN_18472AAAF
                    endif

		            .Add()

		            INSN_18472AAAF:
		            return

		            INSN_18472AABD:
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.
		              = transitionEvent.

		            .set_Item()
		        endif
                

		        if (constant58 == 0)
                    goto INSN_18472AAAF
                endif
		        System.Object[] local42 = new System.Object[10]
		        Unity.Collections.FixedString64 systemName = this.systemName
		          = this.

		        if (local42 == 0)
                    goto INSN_18472ABAC
                endif

		        if (local42 == 0)
                    goto INSN_18472B103
                endif

		        INSN_18472ABAC:
		        local42[0] = local42
		        Unity.Entities.Entity spawnChain3 = transitionEvent.SpawnChain

		        if (spawnChain3 == 0)
                    goto INSN_18472AC01
                endif

		        if (spawnChain3 == 0)
                    goto INSN_18472B123
                endif

		        INSN_18472AC01:
		        local42[1] = spawnChain3
		        System.Int32 version = transitionEvent.SpawnChain.Version

		        if (version == 0)
                    goto INSN_18472AC56
                endif

		        if (version == 0)
                    goto INSN_18472B143
                endif

		        INSN_18472AC56:
		        local42[2] = version
		          = transitionEvent.

		        if (version == 0)
                    goto INSN_18472ACAE
                endif

		        if (version == 0)
                    goto INSN_18472B163
                endif

		        INSN_18472ACAE:
		        local42[3] = version
		        System.Int32 fromSpawnChainElementIndex = transitionEvent.FromSpawnChainElementIndex
		        version = fromSpawnChainElementIndex

		        if (fromSpawnChainElementIndex == 0)
                    goto INSN_18472AD03
                endif

		        if (fromSpawnChainElementIndex == 0)
                    goto INSN_18472B183
                endif

		        INSN_18472AD03:
		        local42[4] = version

		        if (constant95 == 0)
                    goto INSN_18472AD55
                endif

		        if (constant95 == 0)
                    goto INSN_18472B1A3
                endif

		        INSN_18472AD55:
		        local42[5] = constant95
		        Unity.Entities.Entity fromSpawnChainChild2 = transitionEvent.FromSpawnChainChild

		        if (fromSpawnChainChild2 == 0)
                    goto INSN_18472ADA6
                endif

		        if (fromSpawnChainChild2 == 0)
                    goto INSN_18472B1C3
                endif

		        INSN_18472ADA6:
		        local42[6] = fromSpawnChainChild2
		        System.Int32 version2 = transitionEvent.FromSpawnChainChild.Version

		        if (version2 == 0)
                    goto INSN_18472ADF7
                endif

		        if (version2 == 0)
                    goto INSN_18472B1E3
                endif

		        INSN_18472ADF7:
		        local42[7] = version2

		        if (constant117 == 0)
                    goto INSN_18472AE4E
                endif

		        if (constant117 == 0)
                    goto INSN_18472B203
                endif

		        INSN_18472AE4E:
		        local42[8] = constant117

		        if (constant125 == 0)
                    goto INSN_18472AEA5
                endif

		        if (constant125 == 0)
                    goto INSN_18472B223
                endif

		        INSN_18472AEA5:
		        local42[9] = constant125
		    else

		        if (constant134 != 0)
		            System.Object[] local54 = new System.Object[5]
		            Unity.Collections.FixedString64 systemName2 = this.systemName
		              = this.

		            if (local54 == 0)
                        goto INSN_18472AF42
                    endif

		            if (local54 == 0)
                        goto INSN_18472B249
                    endif

		            INSN_18472AF42:
		            local54[0] = local54
		            Unity.Entities.Entity spawnChain4 = transitionEvent.SpawnChain

		            if (spawnChain4 == 0)
                        goto INSN_18472AF97
                    endif

		            if (spawnChain4 == 0)
                        goto INSN_18472B269
                    endif

		            INSN_18472AF97:
		            local54[1] = spawnChain4
		            System.Int32 version3 = transitionEvent.SpawnChain.Version

		            if (version3 == 0)
                        goto INSN_18472AFEC
                    endif

		            if (version3 == 0)
                        goto INSN_18472B289
                    endif

		            INSN_18472AFEC:
		            local54[2] = version3
		              = transitionEvent.

		            if (version3 == 0)
                        goto INSN_18472B044
                    endif

		            if (version3 == 0)
                        goto INSN_18472B2A9
                    endif

		            INSN_18472B044:
		            local54[3] = version3
		            System.Int32 fromSpawnChainElementIndex2 = transitionEvent.FromSpawnChainElementIndex

		            if (fromSpawnChainElementIndex2 == 0)
                        goto INSN_18472B099
                    endif

		            if (fromSpawnChainElementIndex2 == 0)
                        goto INSN_18472B2C9
                    endif

		            INSN_18472B099:
		            local54[4] = fromSpawnChainElementIndex2
		        endif
                

		        System.String string = System.String.Format("{0}.EnqueueTransitionEvents - Ignoring request for {1}:{2} due to Chain not existing. TransitionId: '{3}', Request: {4}", local54) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)
		        return
		        throw new System.NullReferenceException()

		        INSN_18472B103:

		        INSN_18472B123:

		        INSN_18472B143:

		        INSN_18472B163:

		        INSN_18472B183:

		        INSN_18472B1A3:

		        INSN_18472B1C3:

		        INSN_18472B1E3:

		        INSN_18472B203:

		        INSN_18472B223:

		        INSN_18472B249:

		        INSN_18472B269:

		        INSN_18472B289:

		        INSN_18472B2A9:

		        INSN_18472B2C9:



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

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_18472A775
        endif

		ProjectM.SpawnChainTransitionEvent spawnChainTransitionEvent = runtimes.For(local5) //(Int32 i)
		local5 += 1

		INSN_18472A775:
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

		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents <>c__DisplayClass_EnqueueTransitionEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents>()
		return


