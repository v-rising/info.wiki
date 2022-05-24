Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.EntityAimData& aimData, Unity.Transforms.Rotation& rotation, ProjectM.TargetDirection& targetDirection, ProjectM.EntityInput& entityInput, Unity.Transforms.Translation& translation, ProjectM.Network.NetworkInterpolated_Shared& networkInterpolatedShared)
		ulong local7 = 0

		if (constant4 == local7)
		endif
        

		if (constant7 == 0)
            goto INSN_184741907
        endif
		System.Single rotationSpeed = targetDirection.RotationSpeed
		System.Boolean currentCanRotate = targetDirection.CurrentCanRotate
		ProjectM.ModifiableFloat3 forcedDirection = targetDirection.ForcedDirection
		System.Single single = targetDirection.Direction.z
		System.Single deltaTime = this.deltaTime

		ProjectM.Network.CommandUtility.DoRotationAndAim()

		INSN_184741907:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RotateTowardsTargetDirection_Server/<>c__DisplayClass2_0& displayClass)
		this.isServer = constant1
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RotateTowardsTargetDirection_Server/<>c__DisplayClass2_0& displayClass)
		displayClass.isServer = constant1
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TargetDirection> runtime_targetDirection = runtimes.runtime_targetDirection
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.EntityAimData entityAimData = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.TargetDirection targetDirection = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RotateTowardsTargetDirection_Server componentSystem, ProjectM.RotateTowardsTargetDirection_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RotateTowardsTargetDirection_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001022$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


