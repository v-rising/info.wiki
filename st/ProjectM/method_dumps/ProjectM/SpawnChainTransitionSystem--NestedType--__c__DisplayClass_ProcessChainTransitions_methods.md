Type: <>c__DisplayClass_ProcessChainTransitions


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_ProcessChainTransitions
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ulong local7 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            while (this.spawnChainDebug != False)
		                ulong local10 = 0

		                [instruction error - managed method being called is null]

		                System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		                if (boolean2 != False)

		                    ProjectM.PrefabGUID item3 = .Item
		                    System.Int32 local13 = item3.GuidHash
		                endif
                        
		                System.Object[] local14 = new System.Object[7]
		                  = this.
		                local14[0] = local14
		                local14[1] = local14
		                local14[2] = item
		                local14[3] = item

		                T item4 = .Item
		                  = .
		                local14[4] = item4

		                T item5 = .Item
		                  = .
		                local14[5] = item5

		                T item6 = .Item
		                  = .
		                local14[6] = item6

		                System.String string = System.String.Format("{0}.ProcessChainTransitions - Process Chain {1}:{2} (GUID: {3} - Request {4} for ElementIndex {5} targeting "MultiStep" ElementIndex {6}", local14) //(String format, Object[] args)

		                UnityEngine.Debug.Log(string) //(Object message)

		                T item7 = string.Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                .Execute()
		                local7 += 1

		                System.Int32 length3 = .Length
		            endwhile
                    
		            goto INSN_184730F12
                    

		            .Clear()
		        else
		              = this.

		            System.String string2 = System.String.Format("{0}.ProcessChainTransitions - Missing QueuedRequests despite registered for processing this frame? SpawnChain: {1}:{2}", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.LogError(string2) //(Object message)
		        endif
                
		        local2 += 1

		        System.Int32 length4 = this.Length
		    endif
            

		    this.Clear()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_ProcessChainTransitions
	System.Void ReadFromDisplayClass(ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> chainsToProcess = displayClass.chainsToProcess
		System.Boolean spawnChainDebug = displayClass.spawnChainDebug
		  = displayClass.
		this.spawnChainDebug = spawnChainDebug
		this.chainsToProcess = chainsToProcess
		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnChainData/QueuedTransitionRequests> getQueuedRequests = displayClass.getQueuedRequests
		this.getQueuedRequests = getQueuedRequests
		this. = 
		  = displayClass.
		Unity.Collections.FixedString64 systemName = displayClass.systemName
		this.systemName = systemName
		System.Byte byte0014 = displayClass.systemName.bytes.offset0016.byte0014
		this. = 
		System.Byte byte00142 = displayClass.systemName.bytes.offset0032.byte0014
		this.systemName.bytes.offset0016.byte0014 = byte0014
		this.systemName.bytes.offset0032.byte0014 = byte00142
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_ProcessChainTransitions
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_ProcessChainTransitions
	System.Void ScheduleTimeInitialize(ProjectM.SpawnChainTransitionSystem componentSystem, ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)
		return


