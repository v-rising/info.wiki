Type: <>c__DisplayClass_GetFadeToBlack


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void OriginalLambdaBody(ProjectM.FadeToBlack& fadeToBlack, ProjectM.EntityOwner& entityOwner)

		[instruction error - managed method being called is null]

		if ( == 0)
		    ulong local4 = 0
		      = this.

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_180665A55
            endif
		      = this.

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_180665A55
            endif
		endif
        
		System.Single currentValue = fadeToBlack.CurrentValue

		if (currentValue <= this.fadeToBlackAlpha)
            goto INSN_180665A55
        endif
		this.fadeToBlackAlpha = currentValue

		INSN_180665A55:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void ReadFromDisplayClass(ProjectM.UI.UICanvasSystem/<>c__DisplayClass8_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.localUserData = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		this. = 
		System.Single fadeToBlackAlpha = displayClass.fadeToBlackAlpha
		this.fadeToBlackAlpha = fadeToBlackAlpha
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void WriteToDisplayClass(ProjectM.UI.UICanvasSystem/<>c__DisplayClass8_0& displayClass)
		  = this.
		  = this.
		displayClass.localUserData = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		displayClass. = 
		System.Single fadeToBlackAlpha = this.fadeToBlackAlpha
		displayClass.fadeToBlackAlpha = fadeToBlackAlpha
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.FadeToBlack fadeToBlack = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(fadeToBlack, entityOwner) //(FadeToBlack& fadeToBlack, EntityOwner& entityOwner)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	System.Void ScheduleTimeInitialize(ProjectM.UI.UICanvasSystem componentSystem, ProjectM.UI.UICanvasSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UICanvasSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack/ProjectM.UI.RunWithoutJobSystem_00001412$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack <>c__DisplayClass_GetFadeToBlack = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack>()
		return


