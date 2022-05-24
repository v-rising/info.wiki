Type: <>c__DisplayClass_NetworkEventLogging


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkEventType& networkEventType, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		if (constant15 == local4)
		    System.Boolean logAdminEvents = this.logAdminEvents

		    if (networkEventType.IsAdminEvent == logAdminEvents)
		        System.Boolean logDebugEvents = this.logDebugEvents

		        if (networkEventType.IsDebugEvent == logDebugEvents)
                    goto INSN_181BF3AA4
                endif
		    endif
            
		    ulong local7 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_181BF375E
            endif

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    INSN_181BF375E:
		    System.Object[] local10 = new System.Object[8]

		    System.String networkEventName = NetworkEvents.GetNetworkEventName()

		    if (networkEventName == 0)
                goto INSN_181BF37C8
            endif

		    if (networkEventName == 0)
                goto INSN_181BF3AC2
            endif

		    INSN_181BF37C8:
		    local10[0] = networkEventName

		    if (networkEventType.IsAdminEvent != False)
                goto INSN_181BF3801
            endif

		    INSN_181BF3801:

		    if ("" == 0)
                goto INSN_181BF381E
            endif

		    if ("Got {0} {1}{2}event from user: {3}:{4} (PlatformId: {5} CharacterName: {6}) Event: {7}" == 0)
                goto INSN_181BF3AE2
            endif

		    INSN_181BF381E:
		    local10[1] = ""
		    string local14 = networkEventType.IsDebugEvent != False ? "debug " : ""

		    if (local14 == 0)
                goto INSN_181BF3867
            endif

		    if ("Got {0} {1}{2}event from user: {3}:{4} (PlatformId: {5} CharacterName: {6}) Event: {7}" == 0)
                goto INSN_181BF3B02
            endif

		    INSN_181BF3867:
		    local10[2] = local14

		    if (constant49 == 0)
                goto INSN_181BF38BD
            endif

		    if (constant49 == 0)
                goto INSN_181BF3B22
            endif

		    INSN_181BF38BD:
		    local10[3] = constant49
		      = fromCharacter.

		    if (constant49 == 0)
                goto INSN_181BF3910
            endif

		    if (constant49 == 0)
                goto INSN_181BF3B42
            endif

		    INSN_181BF3910:
		    local10[4] = constant49

		    if (constant49 == 0)
                goto INSN_181BF395D
            endif

		    if (constant49 == 0)
                goto INSN_181BF3B62
            endif

		    INSN_181BF395D:
		    local10[5] = constant49

		    if (constant49 == 0)
                goto INSN_181BF39CB
            endif

		    if (constant49 == 0)
                goto INSN_181BF3B82
            endif

		    INSN_181BF39CB:
		    local10[6] = constant49
		    ProjectM.ServerBootstrapSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		    System.String entityInfo = debug.GetEntityInfo(entity) //(Entity entity)

		    if (entityInfo == 0)
                goto INSN_181BF3A40
            endif

		    if (entityInfo == 0)
                goto INSN_181BF3BA2
            endif

		    INSN_181BF3A40:
		    local10[7] = entityInfo

		    System.String string = System.String.Format(local13, local10) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_181BF3AA4:
		    return
		    throw new System.NullReferenceException()

		    INSN_181BF3AC2:

		    INSN_181BF3AE2:

		    INSN_181BF3B02:

		    INSN_181BF3B22:

		    INSN_181BF3B42:

		    INSN_181BF3B62:

		    INSN_181BF3B82:

		    INSN_181BF3BA2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass80_0& displayClass)
		this.logAllNetworkEvents = constant1
		System.Boolean logAdminEvents = displayClass.logAdminEvents
		this.logAdminEvents = logAdminEvents
		System.Boolean logDebugEvents = displayClass.logDebugEvents
		ProjectM.ServerBootstrapSystem <>4__this = displayClass.<>4__this
		this.logDebugEvents = logDebugEvents
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass80_0& displayClass)
		displayClass.logAllNetworkEvents = constant1
		System.Boolean logAdminEvents = this.logAdminEvents
		displayClass.logAdminEvents = logAdminEvents
		System.Boolean logDebugEvents = this.logDebugEvents
		displayClass.logDebugEvents = logDebugEvents
		ProjectM.ServerBootstrapSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkEventType networkEventType = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass80_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass80_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_User_0 = constant10
		this._ComponentDataFromEntity_User_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging <>c__DisplayClass_NetworkEventLogging = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging>()
		return


