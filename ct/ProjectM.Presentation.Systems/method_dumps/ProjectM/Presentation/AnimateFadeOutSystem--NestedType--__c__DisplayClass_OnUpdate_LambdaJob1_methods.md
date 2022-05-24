Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Presentation.AnimateDitherAlpha& animateDitherAlpha, ProjectM.Presentation.ShaderProperty_DitherAlpha& dither)
		System.Boolean fadeOut = animateDitherAlpha.FadeOut
		System.Single local5 =  * 4
		System.Single local6 = local5 * this.timeDeltaTime

		if (fadeOut != False)
		else
		    ulong local7 = 0
		endif
        

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1821F85B7
        endif

		if (local6 <= 0x3F800000)
            goto INSN_1821F85BA
        endif

		INSN_1821F85B7:

		INSN_1821F85BA:

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1821F85CD
        endif

		if (local7 <= 0x3F800000)
            goto INSN_1821F85D0
        endif

		INSN_1821F85CD:

		INSN_1821F85D0:

		if (local7 == 0x3F800000)
            goto INSN_1821F85F9
        endif

		.SetComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()

		INSN_1821F85F9:
		animateDitherAlpha.FadeOut = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)
		System.Single timeDeltaTime = displayClass.timeDeltaTime
		this.timeDeltaTime = timeDeltaTime
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.timeDeltaTime = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Presentation.AnimateDitherAlpha animateDitherAlpha = .For(local5) //(Int32 i)

		    ProjectM.Presentation.ShaderProperty_DitherAlpha shaderProperty_DitherAlpha = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.AnimateFadeOutSystem componentSystem, ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnimateFadeOutSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Presentation.RunWithoutJobSystem_00000146$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


