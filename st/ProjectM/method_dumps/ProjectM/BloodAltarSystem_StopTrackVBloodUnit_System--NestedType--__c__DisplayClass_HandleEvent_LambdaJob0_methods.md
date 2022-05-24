Type: <>c__DisplayClass_HandleEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		  = this.

		[instruction error - managed method being called is null]

		if (buff != 0)
		    EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		    ulong local6 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(destroyCommandBuffer, entity, local6) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/<>c__DisplayClass4_0& displayClass)
		this.fromCharacter = constant1
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/<>c__DisplayClass4_0& displayClass)
		displayClass.fromCharacter = constant1
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System componentSystem, ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BloodAltarSystem_StopTrackVBloodUnit_System componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0/ProjectM.RunWithoutJobSystem_00000771$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0 <>c__DisplayClass_HandleEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0>()
		return


