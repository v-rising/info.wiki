Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.VolumeCompanion& companion, ProjectM.VolumeCompanionSphereCollider& companionCollider, Unity.Transforms.LocalToWorld& localToWorld)

		.<OnUpdate>b__6_1()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.VolumeCompanion volumeCompanion = .For(local6) //(Int32 i)

		    ProjectM.VolumeCompanionSphereCollider volumeCompanionSphereCollider = .For(local6) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local6) //(Int32 i)

		    .OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.VolumeCompanionSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(VolumeCompanionSystem componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


