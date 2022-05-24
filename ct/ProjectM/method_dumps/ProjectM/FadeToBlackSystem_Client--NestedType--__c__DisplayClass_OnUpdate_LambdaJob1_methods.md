Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.FadeToBlack& fadeToBlack, ProjectM.FadeToBlack_Manual& manual)

		if (constant1 != 0)

		    if (constant1 != 2)

		        if (constant1 == 1)
		            manual.NormalizedValue = 1
		        else
		        else
		        endif
                
		        manual.NormalizedValue = constant6
		    endif
            
		    System.Single normalizedValue = manual.NormalizedValue

		    [instruction error - managed method being called is null]

		    if (constant1 != 0)
                goto INSN_18195DB75
            endif

		    if (normalizedValue <= 0x3F800000)
                goto INSN_18195DB78
            endif

		    INSN_18195DB75:

		    INSN_18195DB78:

		    [instruction error - managed method being called is null]
		    ulong local7 = 0

		    if (constant1 != 0)
                goto INSN_18195DB8E
            endif

		    if (local7 <= 0x3F800000)
                goto INSN_18195DB91
            endif

		    INSN_18195DB8E:
		    ulong local8 = 0

		    INSN_18195DB91:
		    ProjectM.CurveCollection curveMap = this.curveMap
		    manual.NormalizedValue = local8

		    System.Single single = .Evaluate(local8, curveMap) //(Single t, CurveCollection curveCollection)
		    fadeToBlack.CurrentValue = single
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		this.curveMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveMap = this.curveMap
		displayClass.deltaTime = constant1
		displayClass.curveMap = curveMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.FadeToBlack fadeToBlack = runtimes.For(local5) //(Int32 i)

		    ProjectM.FadeToBlack_Manual fadeToBlack_Manual = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(fadeToBlack, fadeToBlack_Manual) //(FadeToBlack& fadeToBlack, FadeToBlack_Manual& manual)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.FadeToBlackSystem_Client componentSystem, ProjectM.FadeToBlackSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FadeToBlackSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_0000138A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FadeToBlackSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


