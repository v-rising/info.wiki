Type: <>c__DisplayClass_GetLocomotionStrafeDataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelStrafeLocomotionData& locomotionStrafeData, ProjectM.Hybrid.HybridModel& hybridModel)
		ulong local3 = 0
		locomotionStrafeData.Turn180 = local3

		T item = .Item
		  = .

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z
		locomotionStrafeData. = single
		System.Int64 local13 = 1

		if (local13 == 0)
		endif
        

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		T item3 = single.Item
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]
		  = .
		  =  * .

		Unity.Mathematics.float3 forward = .Forward
		System.Single single2 = forward.z
		  = locomotionStrafeData.
		  =  * .
		  =  * .
		System.Single local26 =  * -1
		System.Single local27 = local26 * 0.5

		if (local27 <= 0.20000000298023224)
            goto INSN_180AC7547
        endif
		locomotionStrafeData.Turn180 = True

		INSN_180AC7547:
		Unity.Mathematics.float2 smoothInput = locomotionStrafeData.SmoothInput
		System.Single single3 = locomotionStrafeData.SmoothInput.y

		System.Single single4 = Unity.Mathematics.math.length()
		System.Single local33 =  * 4

		[instruction error - managed method being called is null]

		if (single2 != 0)
            goto INSN_180AC7598
        endif

		if (single4 <= local33)
            goto INSN_180AC759B
        endif

		INSN_180AC7598:
		single4 = local33

		INSN_180AC759B:
		Unity.Mathematics.float2 slowSmoothInput = locomotionStrafeData.SlowSmoothInput
		System.Single single5 = locomotionStrafeData.SlowSmoothInput.y

		System.Single single6 = Unity.Mathematics.math.length()
		single4 = single6

		[instruction error - managed method being called is null]

		if (single2 != 0)
            goto INSN_180AC75FF
        endif

		if (single4 <= constant30)
            goto INSN_180AC7602
        endif

		INSN_180AC75FF:

		INSN_180AC7602:
		locomotionStrafeData.SmoothInput = smoothInput
		locomotionStrafeData.MovementKeyPressed = local13
		locomotionStrafeData.SmoothInput.y = single3
		locomotionStrafeData.SlowSmoothInput = slowSmoothInput
		locomotionStrafeData.SlowSmoothInput.y = single5

		if (local13 == 0)
            goto INSN_180AC7646
        endif
		locomotionStrafeData.NoZeroInstantInput = 0
		locomotionStrafeData.NoZeroInstantInput.y = 0

		INSN_180AC7646:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass3_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelStrafeLocomotionData hybridModelStrafeLocomotionData = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetHybridModelLocomotionSystem componentSystem, ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetHybridModelLocomotionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Velocity_0 = constant14
		this._ComponentDataFromEntity_Velocity_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityInput_1 = constant18
		this._ComponentDataFromEntity_EntityInput_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LocalToWorld_2 = constant20
		this._ComponentDataFromEntity_LocalToWorld_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob/ProjectM.Hybrid.RunWithoutJobSystem_000000B6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob <>c__DisplayClass_GetLocomotionStrafeDataJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob>()
		return


