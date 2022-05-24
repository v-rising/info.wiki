Type: <>c__DisplayClass_GetDebugInfo


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> priorityEntitiesToSerializeBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkState, ProjectM.Network.ConnectedUser& connectedUser)
		this.lastUserPriorityEntitiesToSerializeBuffer = constant14

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		ulong local5 = 0

		if ( > 0)

		    Unity.Entities.Entity item = .Item

		    ProjectM.Network.FrameChanged item2 = .Item
		    System.Int32 local10 = item2.Value

		    ProjectM.Network.FrameChanged item3 = .Item
		    System.Boolean local13 = item3 <= local10

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        if (local13 != False)
		        endif
                

		        System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_1846D1397
                endif

		        if (local13 == False)
                    goto INSN_1846D1397
                endif
		        System.Int64 local16 = 4
		        System.Object[] local17 = new System.Object[4]
		        ProjectM.Network.PrioritizeSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, item) //(EntityManager entityManager, Entity entity)
		        local17[0] = debugName
		          = .
		          = .
		        local17[1] = debugName
		        local17[2] = debugName
		        local17[3] = constant48

		        System.String string = System.String.Format("Always networked with latest state {0} Priority: {1}. FrameChanged {2} Latest Ack: {3}", local17) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)

		        INSN_1846D1397:
		        local5 += 1

		        if (local5 >= )
                    goto INSN_1846D13B0
                endif

		        INSN_1846D13B0:
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void ReadFromDisplayClass(ProjectM.Network.PrioritizeSystem/<>c__DisplayClass14_0& displayClass)
		System.Int32 latestStateCount = displayClass.latestStateCount
		this.latestStateCount = latestStateCount
		System.Int32 totalCount = displayClass.totalCount
		this.totalCount = totalCount
		System.Int32 attachedCount = displayClass.attachedCount
		this.attachedCount = attachedCount
		System.Int32 attachedWithLatestState = displayClass.attachedWithLatestState
		this.attachedWithLatestState = attachedWithLatestState
		System.Int32 alwaysNetworked = displayClass.alwaysNetworked
		this.lastUserPriorityEntitiesToSerializeBuffer = constant1
		this.alwaysNetworked = alwaysNetworked
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMap = displayClass.networkIdMap
		System.Int32 alwaysNetworkedWithLatestState = displayClass.alwaysNetworkedWithLatestState
		ProjectM.Network.PrioritizeSystem <>4__this = displayClass.<>4__this
		this.alwaysNetworkedWithLatestState = alwaysNetworkedWithLatestState
		this.networkIdMap = networkIdMap
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void WriteToDisplayClass(ProjectM.Network.PrioritizeSystem/<>c__DisplayClass14_0& displayClass)
		System.Int32 latestStateCount = this.latestStateCount
		displayClass.latestStateCount = latestStateCount
		System.Int32 totalCount = this.totalCount
		displayClass.totalCount = totalCount
		System.Int32 attachedCount = this.attachedCount
		displayClass.attachedCount = attachedCount
		System.Int32 attachedWithLatestState = this.attachedWithLatestState
		displayClass.attachedWithLatestState = attachedWithLatestState
		System.Int32 alwaysNetworked = this.alwaysNetworked
		displayClass.lastUserPriorityEntitiesToSerializeBuffer = constant1
		displayClass.alwaysNetworked = alwaysNetworked
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMap = this.networkIdMap
		System.Int32 alwaysNetworkedWithLatestState = this.alwaysNetworkedWithLatestState
		displayClass.alwaysNetworkedWithLatestState = alwaysNetworkedWithLatestState
		displayClass.networkIdMap = networkIdMap
		ProjectM.Network.PrioritizeSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.Network.ConnectedUser connectedUser = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	System.Void ScheduleTimeInitialize(ProjectM.Network.PrioritizeSystem componentSystem, ProjectM.Network.PrioritizeSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PrioritizeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.FrameChanged> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.FrameChanged>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_FrameChanged_0 = constant14
		this._ComponentDataFromEntity_FrameChanged_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attached> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Attached>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Attached_1 = constant18
		this._ComponentDataFromEntity_Attached_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.AlwaysNetworked> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.AlwaysNetworked>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_AlwaysNetworked_2 = constant20
		this._ComponentDataFromEntity_AlwaysNetworked_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo <>c__DisplayClass_GetDebugInfo = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo>()
		return


