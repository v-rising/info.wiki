Type: <>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkState)

		userEntityNetworkState.ResizeUninitialized()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		System.Int32 oldCount = this.oldCount

		if (oldCount < userEntityNetworkState)
		    userEntityNetworkState -= oldCount
		    Unity.Entities.BufferHeader* local5 = userEntityNetworkState.m_Buffer
		    ulong local6 = 0
		    local4. = local6

		    if (oldCount == userEntityNetworkState)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.SetupNetworkIdSystem/<>c__DisplayClass12_0& displayClass)
		this.newLength = constant1
		System.Int32 oldCount = displayClass.oldCount
		this.oldCount = oldCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.SetupNetworkIdSystem/<>c__DisplayClass12_0& displayClass)
		displayClass.newLength = constant1
		System.Int32 oldCount = this.oldCount
		displayClass.oldCount = oldCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.SetupNetworkIdSystem componentSystem, ProjectM.Network.SetupNetworkIdSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupNetworkIdSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002B95$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0 <>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0>()
		return


