Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.WalkBackAndForth& walkBackAndForth, ProjectM.EntityInput& entityInput, Unity.Transforms.Translation& translation)

		if ( == 0)
		      = translation.
		    ulong local4 = 0

		    ..ctor(walkBackAndForth) //(T value)
		    walkBackAndForth.StartPosition.has_value = local4
		endif
        

		if (walkBackAndForth.Left != False)
            goto INSN_18187B1F0
        endif
		entityInput.AimDirection.z = local5

		Unity.Mathematics.float2 value = .Value

		if (constant15 <= constant16)
            goto INSN_18187B237
        endif
		walkBackAndForth.Left = True

		INSN_18187B1F0:
		entityInput.AimDirection.z = value

		Unity.Mathematics.float2 value2 = .Value

		if (value2 <= constant21)
            goto INSN_18187B237
        endif
		walkBackAndForth.Left = False

		INSN_18187B237:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.WalkBackAndForth walkBackAndForth = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(walkBackAndForth, entityInput, translation) //(WalkBackAndForth& walkBackAndForth, EntityInput& entityInput, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.WalkBackAndForthSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(WalkBackAndForthSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.WalkBackAndForthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


