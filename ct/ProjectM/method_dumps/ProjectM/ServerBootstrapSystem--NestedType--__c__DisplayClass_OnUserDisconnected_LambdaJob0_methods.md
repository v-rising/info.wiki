Type: <>c__DisplayClass_OnUserDisconnected_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.UpToDateUserBitMask& upToDateMask)

		upToDateMask.RemoveUserBit()
		return
		ulong local3 = 0
		ulong local5 = 0

		if ( > local3)
		    ulong local7 = 0
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    if (constant10 != 0)

		        System.Int32 length = .Length
		          = upToDateMask.
		          = upToDateMask.

		        UnsafeChunkUtility.AppendChunksForArchetype()

		        System.Int32 value = local10.Value
		        local6 += value

		        local10.Value = local6

		        local10.Add()
		    endif
            
		    local5 += 1
		    local7 += 8
		endif
        

		System.Int32 length2 = .Length
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0

		System.Int32 length3 = .Length

		if (local14 >= length3)
            goto INSN_181BE9DDB
        endif

		T item = .Item
		local14 += 1
		local17 += item

		if (local15 == 3)
            goto INSN_181BE9DC7
        endif

		if (local17 >= )
            goto INSN_181BE9DDB
        endif

		INSN_181BE9DC7:

		System.Int32 length4 = .Length

		INSN_181BE9DDB:
		local14 -= local14
		local15 += 1
		  = upToDateMask.
		local14. = local17
		local16 += 12
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass99_0& displayClass)
		this.approvedUserIndex = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass99_0& displayClass)
		displayClass.approvedUserIndex = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.UpToDateUserBitMask upToDateUserBitMask = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(upToDateUserBitMask) //(UpToDateUserBitMask& upToDateMask)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass99_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass99_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0/ProjectM.RunWithoutJobSystem_000003A5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0 <>c__DisplayClass_OnUserDisconnected_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0>()
		return


