Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.FadeToBlack& fadeToBlack, ProjectM.Age& age, ProjectM.LifeTime& lifeTime)

		[instruction error - managed method being called is null]

		if ( == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if ( != 0)
            goto INSN_18195D088
        endif

		if (local6 <= 0x3F800000)
            goto INSN_18195D08B
        endif

		INSN_18195D088:
		ulong local7 = 0

		INSN_18195D08B:
		  = fadeToBlack.
		fadeToBlack.CurrentValue = 0x3F800000

		if (constant5 > local7)
            goto INSN_18195D0D6
        endif

		INSN_18195D0D6:

		System.Single single = .Evaluate()
		fadeToBlack.CurrentValue = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)
		this.curveMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.curveMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.FadeToBlack fadeToBlack = runtimes.For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(fadeToBlack, age, lifeTime) //(FadeToBlack& fadeToBlack, Age& age, LifeTime& lifeTime)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.FadeToBlackSystem_Client componentSystem, ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FadeToBlackSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001381$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


