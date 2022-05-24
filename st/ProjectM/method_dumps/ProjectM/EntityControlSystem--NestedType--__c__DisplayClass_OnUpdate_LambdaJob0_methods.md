Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.EntityInput& entityInput, ProjectM.Controller& controller, Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>& inputCommandBuffer)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length != 0)

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (length2 == 0)
		            local4 += 1
		              = .
		              = .
		            entityInput.Movement = constant21
		            entityInput.AimPosition.z = 
		            entityInput.AimDirection = constant21
		            entityInput.AimPositionPlane = 
		            entityInput.HoveredEntity.Version = constant21
		            entityInput.State = 
		            entityInput.State.InputsDown = constant21
		            entityInput.State.InputsPressedInThisContext = 
		            entityInput.State.InputsPressedInThisContext = constant21
		            entityInput.State.InputsPressedInThisContext = 
		            entityInput.State.InputsPressedInThisContext = constant21
		            entityInput.State.InputsPressedInThisContext = 
		            entityInput.State.InputsPressedInThisContext = constant21
		            entityInput.State.InputsPressedInThisContext = 

		            System.Int32 length3 = .Length
		        endif
                
		        entityInput.State.InputsPressed = local4
		        entityInput.State.InputsDown = local4
		        entityInput.State.InputsUp = local4

		        System.Boolean boolean = controller.TryGetSyncedEntity(local4) //(Entity& entity)

		        if (boolean == False)
                    goto INSN_1847586ED
                endif

		        System.Boolean boolean2 = this.HasComponent(local4) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_1847586ED
                endif

		        this.set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EntityControlSystem/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		this.getEntityInput = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EntityControlSystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.getEntityInput = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Network.InputCommandBufferElement> runtime_inputCommandBuffer = runtimes.runtime_inputCommandBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.EntityInput entityInput = runtimes.For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EntityControlSystem componentSystem, ProjectM.EntityControlSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EntityControlSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000884$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


