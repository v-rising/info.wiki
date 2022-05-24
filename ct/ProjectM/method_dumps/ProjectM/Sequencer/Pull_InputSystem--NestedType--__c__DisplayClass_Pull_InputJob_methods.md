Type: <>c__DisplayClass_Pull_InputJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_Input& pullInput)

		..ctor()

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>()

		T item = .Item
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

		T item2 = .Item
		  = .

		if (pullInput.ToAimDirectionRegister != -1)

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		    System.Single single = float3.z

		    .WriteRegister<Unity.Mathematics.float3>()
		endif
        

		if (pullInput.ToMovementDirectionRegister == -1)
            goto INSN_181A3A985
        endif
		ulong local23 = 0

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		System.Single single2 = float32.z

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		System.Single single3 = float33.z

		.WriteRegister<Unity.Mathematics.float3>()

		INSN_181A3A985:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_Input pull_Input = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_InputSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(Pull_InputSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityInput_0 = constant13
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant15
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DD5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob <>c__DisplayClass_Pull_InputJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob>()
		return


