Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(System.Int32 entityInQueryIndex, Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.Controller& controller)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		  = this.
		local5.m_value = entity
		  = translation.
		  = this.
		local5.m_value = 
		local5. = local5
		  = this.
		  = translation.
		Unity.Collections.NativeList`1<System.Int32> cells = this.cells

		this.GetCellsInRadius()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 current = .Current

		    [instruction error - managed method being called is null]
		    current += current
		      = this.
		    current = entityInQueryIndex

		    .SetUserBit(current) //(Int32 userIndex)
		      = this.
		    current.m_value = local15
		endif
        

		.Dispose()

		if (local17 != 0)
            goto INSN_18469A0CD
        endif
		return

		INSN_18469A0CD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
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

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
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

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    System.Int32 int32 = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.Entity entity = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Network.UserActivityGridSystem componentSystem, ProjectM.Network.UserActivityGridSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UserActivityGridSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Network.RunWithoutJobSystem_00002B6C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


