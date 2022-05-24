Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ConnectedUser& connectedUser, ProjectM.Controller& controller, ProjectM.Network.InputCommandDataProxy& inputCommandDataProxy, Unity.Transforms.Translation& translation)
		ulong local7 = 0
		ulong local8 = 0
		  = this.

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.String string = System.String.Format("userIndex: {0} is already set. Multiple users with the same id!", local7) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		  = this.
		local7.m_value = entity
		  = this.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_18469721B
        endif

		ProjectM.Network.NetworkId item = .Item
		  = this.
		this._ComponentDataFromEntity_NetworkId_0 = item

		INSN_18469721B:
		  = controller.

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_184697259
        endif
		  = controller.
		  = this.
		this._ComponentDataFromEntity_NetworkId_0 = boolean2
		  = controller.

		ProjectM.Network.NetworkId item2 = .Item
		  = this.
		this._ComponentDataFromEntity_NetworkId_0 = item2

		INSN_184697259:
		  = controller.

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_184697293
        endif

		ProjectM.Network.NetworkId item3 = .Item
		  = this.
		this._ComponentDataFromEntity_NetworkId_0 = item3

		INSN_184697293:
		Unity.Collections.NativeList`1<System.Int32> cells = this.cells

		this.GetCellsInRadius()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_18469737E
        endif

		System.Int32 current = .Current

		[instruction error - managed method being called is null]
		current += current
		  = this.

		.SetUserBit()
		  = this.
		current.m_value = local29

		INSN_18469737E:

		.Dispose()

		if (local31 != 0)
            goto INSN_1846973CC
        endif
		return

		INSN_1846973CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.UserActivityGridSystem/<>c__DisplayClass16_0& displayClass)
		  = displayClass.
		this.userActivityGrid = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		Unity.Collections.NativeList`1<System.Int32> cells = displayClass.cells
		this.cells = cells
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.UserActivityGridSystem/<>c__DisplayClass16_0& displayClass)
		  = this.
		displayClass.userActivityGrid = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		Unity.Collections.NativeList`1<System.Int32> cells = this.cells
		displayClass.cells = cells
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Controller> runtime_controller = runtimes.runtime_controller
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ConnectedUser connectedUser = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)

		    ProjectM.Network.InputCommandDataProxy inputCommandDataProxy = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.UserActivityGridSystem componentSystem, ProjectM.Network.UserActivityGridSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UserActivityGridSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_NetworkId_0 = constant10
		this._ComponentDataFromEntity_NetworkId_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002B63$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


