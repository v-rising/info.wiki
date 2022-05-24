Type: TryClaimFreeCastleWorkstation


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstation
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		T item = .Item
		ulong local7 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2
		  = .

		..ctor(local7, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		if ( > local4)

		    T item2 = .Item
		      = .

		    System.Boolean isEnemies = .IsEnemies()

		    if (isEnemies == False)

		        ProjectM.WorkstationAssignedServant item3 = .Item
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item3 == 0)

		            ProjectM.PrefabGUID item4 = .Item
		            System.Int32 local18 = item4.GuidHash
		            ulong local20 = 0

		            if (item4 > 0)

		                [instruction error - managed method being called is null]

		                if (item4 != 0)
                            goto INSN_182280BD4
                        endif
		                local20 += 1
		                 += 4
		            endif
                    

		            .Add()
		        endif
                
		    endif
            
		    local4 += 1
		    local4 += 8
		endif
        

		System.Int32 length = .Length

		System.Int32 length2 = .Length

		INSN_182280BD4:

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Succeed()
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstation
	ProjectM.Behaviours.BehaviourTreeResult Succeed(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Collections.NativeArray`1<Unity.Entities.Entity> candidates)
		System.Int32 80 = 80

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.UInt32 local7 = random.state
		System.UInt32 local8 = random.state
		System.UInt32 local10 = random.state
		System.UInt32 local11 = random.state

		jobData.SetRandom()
		System.Int32 m_Length = candidates.m_Length
		System.UInt32 local13 = local8 * m_Length
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.WorkstationAssignedServant item = .Item

		.set_Item()
		Unity.Entities.Entity subject = context.Subject

		ProjectM.ServantAssignedWorkstation item2 = .Item

		.set_Item()
		  = context.
		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> _BlackboardBuffer = context._BlackboardBuffer
		Unity.Collections.NativeHashSet`1<System.UInt16> abortedNodes = context.AbortedNodes
		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> runningNodesForSubject = context.RunningNodesForSubject

		.WriteToBlackboard<Unity.Entities.Entity>()
		ulong local23 = 0
		return local23



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstation
	System.Boolean IsPreferred(ProjectM.PrefabGUID workstationPrefabGuid, Unity.Collections.NativeArray`1<ProjectM.ServantPreferredWorkstationsBuffer> preferredWorkstations)
		System.Int32 m_Length = preferredWorkstations.m_Length
		System.Int32 local4 = workstationPrefabGuid.GuidHash

		if (m_Length > 0)
		    ulong local5 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (m_Length != 0)
                goto INSN_182280CB3
            endif
		    local5 += 1
		     += 4
		endif
        
		ulong local7 = 0
		return local7

		INSN_182280CB3:


