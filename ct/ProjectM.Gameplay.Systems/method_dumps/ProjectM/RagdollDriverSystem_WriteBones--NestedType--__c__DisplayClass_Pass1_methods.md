Type: <>c__DisplayClass_Pass1


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HybridRagdollComponent& hybridRagdollComponent, Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneTransformElement>& transformBuffer, ProjectM.RagdollDriver& ragdollDriver)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		        //UNKNOWN CLASS OFFSET READ HERE
		          = .
		        //UNKNOWN CLASS OFFSET READ HERE

		        local8.SetPositionAndRotation()
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.HybridRagdollComponent hybridRagdollComponent = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.RagdollDriver ragdollDriver = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1
	System.Void ScheduleTimeInitialize(ProjectM.RagdollDriverSystem_WriteBones componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(RagdollDriverSystem_WriteBones componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1 <>c__DisplayClass_Pass1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass1>()
		return


