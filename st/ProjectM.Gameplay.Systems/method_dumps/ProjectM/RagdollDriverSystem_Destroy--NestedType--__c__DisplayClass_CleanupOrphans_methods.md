Type: <>c__DisplayClass_CleanupOrphans


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HybridRagdollComponent& hybridRagdollComponent)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    ProjectM.Shared.DestroyUtility.Destroy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void ReadFromDisplayClass(ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)
		this.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void WriteToDisplayClass(ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)
		displayClass.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.HybridRagdollComponent hybridRagdollComponent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	System.Void ScheduleTimeInitialize(ProjectM.RagdollDriverSystem_Destroy componentSystem, ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RagdollDriverSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans <>c__DisplayClass_CleanupOrphans = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans>()
		return


