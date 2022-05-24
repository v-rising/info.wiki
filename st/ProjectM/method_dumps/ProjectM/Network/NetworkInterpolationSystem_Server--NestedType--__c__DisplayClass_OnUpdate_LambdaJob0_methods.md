Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkInterpolated_Shared& shared, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, ProjectM.MoveVelocity& moveVelocity, ProjectM.EntityInput& entityInput)

		if (shared.Simulate == False)
		      = translation.
		    shared.ServerRotation = 
		    shared.ServerVelocity.y = 
		    shared.ServerVelocity = 
		    shared.ServerMoveVelocity = get_Item
		    shared.Movement = 
		    shared.Movement.y = 
		else

		    if (shared.Simulate <= False)
                goto INSN_1848BE8AB
            endif
		    Unity.Mathematics.Random random = this.random
		    System.UInt32 local9 = random.state
		    this.random = local9
		    System.Single local10 =  * 0.4
		      = translation.
		endif
        

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
            goto INSN_1848BE865
        endif
		shared.LastClientCommandTime = constant11

		INSN_1848BE865:

		T item = .Item
		  = .

		T item2 = .Item

		INSN_1848BE8AB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.NetworkInterpolationSystem_Server/<>c__DisplayClass2_0& displayClass)
		this.currentTime = constant1
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.NetworkInterpolationSystem_Server/<>c__DisplayClass2_0& displayClass)
		displayClass.currentTime = constant1
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Velocity> runtime_velocity = runtimes.runtime_velocity
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    ProjectM.MoveVelocity moveVelocity = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.NetworkInterpolationSystem_Server componentSystem, ProjectM.Network.NetworkInterpolationSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(NetworkInterpolationSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandDataProxy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.InputCommandDataProxy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_InputCommandDataProxy_0 = constant13
		this._ComponentDataFromEntity_InputCommandDataProxy_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.InputCommandData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_InputCommandData_1 = constant15
		this._ComponentDataFromEntity_InputCommandData_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002A14$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.NetworkInterpolationSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


