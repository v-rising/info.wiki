Type: <>c__DisplayClass_OnUpdate_LambdaJob11


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.AiPrioritization_State& aiPrioritization)

		System.Boolean boolean = .Skip(entity) //(Entity entity)

		if (boolean == False)
		      = translation.

		    System.Boolean boolean2 = .TryGetDistanceSqToClosestUser()

		    if (boolean2 != False)
                goto INSN_181ADB791
            endif

		    UnityEngine.Color yellow = UnityEngine.Color.yellow
		      = translation.

		    [instruction error - managed method being called is null]

		    System.String string = .ToString()
		    ulong local16 = 0

		    ProjectM.StunDebug.StunDebug.DrawString()
		endif
        
		return

		INSN_181ADB791:

		UnityEngine.Color red = UnityEngine.Color.red
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void ReadFromDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_1& displayClass)
		ProjectM.ShowAiSystem/<>c__DisplayClass2_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.<>4__this = cS$<>8__locals1
		  = displayClass.
		this.userActivityGrid = constant1
		  = displayClass.
		this.userActivityGrid.BitMaskGrid = 
		  = displayClass.
		this.userActivityGrid.UserPositionFromUserIndex = constant1
		  = displayClass.
		this.userActivityGrid.UserEntityFromUserIndex = 
		  = displayClass.
		this.userActivityGrid.ControlledEntityFromUserIndex = constant1
		  = displayClass.
		this.userActivityGrid.UserEntityNetworkIdFromUserIndex = 
		  = displayClass.
		this.userActivityGrid.ControlledEntityNetworkIdFromUserIndex = constant1
		  = displayClass.
		this.userActivityGrid.InputDataEntityNetworkIdFromUserIndex = 
		this.userActivityGrid.Offset = constant1
		Unity.Collections.NativeList`1<System.Int32> userList = displayClass.userList
		this.userList = userList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void WriteToDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_1& displayClass)
		displayClass.CS$<>8__locals1 = constant2
		ProjectM.Network.UserActivityGrid userActivityGrid = this.userActivityGrid
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = this.userActivityGrid.BitMaskGrid
		displayClass.userActivityGrid = userActivityGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = this.userActivityGrid.UserPositionFromUserIndex
		displayClass. = bitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = this.userActivityGrid.UserEntityFromUserIndex
		displayClass. = userPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = this.userActivityGrid.ControlledEntityFromUserIndex
		displayClass. = userEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = this.userActivityGrid.UserEntityNetworkIdFromUserIndex
		displayClass. = controlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = this.userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		displayClass. = userEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = this.userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		displayClass. = controlledEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = this.userActivityGrid.Offset
		displayClass. = inputDataEntityNetworkIdFromUserIndex
		displayClass. = offset
		Unity.Collections.NativeList`1<System.Int32> userList = this.userList
		displayClass.userList = userList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.AiPrioritization_State aiPrioritization_State = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem, ProjectM.ShowAiSystem/<>c__DisplayClass2_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11 <>c__DisplayClass_OnUpdate_LambdaJob11 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11>()
		return


