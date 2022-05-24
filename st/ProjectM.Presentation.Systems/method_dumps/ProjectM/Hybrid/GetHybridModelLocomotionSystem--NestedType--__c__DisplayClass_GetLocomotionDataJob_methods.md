Type: <>c__DisplayClass_GetLocomotionDataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelLocomotionData& locomotionData, ProjectM.Hybrid.HybridModel& hybridModel)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.MoveVelocity item = .Item

		    T item2 = .Item
		      = .

		    T item3 = .Item
		      = .

		    T item4 = .Item
		      = .
		    locomotionData.MoveVelocity = 
		    ulong local10 = 0
		    locomotionData.IsInCombat = False
		    locomotionData.Velocity = local10

		    [instruction error - managed method being called is null]
		    locomotionData.AimDirection.z = 0

		    [instruction error - managed method being called is null]
		    locomotionData. = 0

		    if (locomotionData.AdditiveTurnSupport != False)

		        T item5 = .Item
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		          = .
		          = .
		          =  * .
		          =  * .

		        if (constant55 <= local17)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item5 != 0)
                    goto INSN_180AC6DA1
                endif

		        INSN_180AC6DA1:

		        [instruction error - managed method being called is null]

		        if (item5 != 0)
                    goto INSN_180AC6DBC
                endif

		        if (local17 <= 0x3F800000)
                    goto INSN_180AC6DBF
                endif

		        INSN_180AC6DBC:

		        INSN_180AC6DBF:
		        ulong local27 = 0
		        System.Boolean local28 =  != local27
		        System.Single local30 =  * 10

		        System.Single single = UnityEngine.Mathf.MoveTowards()
		        locomotionData.AdditiveTurn = single
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelLocomotionData hybridModelLocomotionData = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetHybridModelLocomotionSystem componentSystem, ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetHybridModelLocomotionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Velocity_0 = constant16
		this._ComponentDataFromEntity_Velocity_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveVelocity> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.MoveVelocity>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_MoveVelocity_1 = constant20
		this._ComponentDataFromEntity_MoveVelocity_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_TargetDirection_2 = constant24
		this._ComponentDataFromEntity_TargetDirection_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_3 = constant28
		this._ComponentDataFromEntity_Translation_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Rotation_4 = constant30
		this._ComponentDataFromEntity_Rotation_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob/ProjectM.Hybrid.RunWithoutJobSystem_0000009B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob <>c__DisplayClass_GetLocomotionDataJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob>()
		return


