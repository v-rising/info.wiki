Type: <>c__DisplayClass_UpdateLatency_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ConnectedUser& connectedUser)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		if (local3 < local4)
		    local3 += local3
		    local3 += 1
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_181BFC88D
        endif

		.set_Item()

		INSN_181BFC88D:

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181BFC8F8
        endif

		T item = .Item

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181BFC8F8
        endif

		.set_Item()

		INSN_181BFC8F8:
		return
		 += constant34
		boolean3 += constant17
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass90_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Latency> getLatency = displayClass.getLatency
		Unity.Entities.LookupCache m_Cache = displayClass.getLatency.m_Cache
		this.getLatency = getLatency
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> getController = displayClass.getController
		this.getLatency.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getController.m_Cache
		this.getController = getController
		this.getController.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass90_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Latency> getLatency = this.getLatency
		Unity.Entities.LookupCache m_Cache = this.getLatency.m_Cache
		displayClass.getLatency = getLatency
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> getController = this.getController
		displayClass.getLatency.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getController.m_Cache
		displayClass.getController = getController
		displayClass.getController.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ConnectedUser connectedUser = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass90_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass90_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0 <>c__DisplayClass_UpdateLatency_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0>()
		return


