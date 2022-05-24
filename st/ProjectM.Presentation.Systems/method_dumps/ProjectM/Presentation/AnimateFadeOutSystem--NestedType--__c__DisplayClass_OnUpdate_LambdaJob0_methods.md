Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Presentation.CanFadeOut& canFadeOut)
		ulong local3 = 0

		if (canFadeOut.FadeOut != local3)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local5 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.Presentation.FadeOutBuffer item2 = .Item

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)

		            T item3 = .Item
		              = .

		            System.Single single = Unity.Mathematics.math.min()

		            .set_Item()
		        endif
                
		        local5 += 1

		        System.Int32 length2 = .Length
		        canFadeOut.FadeOut = False
		        return
		    endif
            
		    canFadeOut.FadeOut = local5
		endif
        
		canFadeOut.FadeOut = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getFadeOutBuffer = constant1
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getAnimateDitherAlpha.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.AnimateDitherAlpha> getAnimateDitherAlpha = displayClass.getAnimateDitherAlpha
		this.getAnimateDitherAlpha = getAnimateDitherAlpha
		this.getAnimateDitherAlpha.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getFadeOutBuffer = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAnimateDitherAlpha.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.AnimateDitherAlpha> getAnimateDitherAlpha = this.getAnimateDitherAlpha
		displayClass.getAnimateDitherAlpha = getAnimateDitherAlpha
		displayClass.getAnimateDitherAlpha.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Presentation.CanFadeOut canFadeOut = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.AnimateFadeOutSystem componentSystem, ProjectM.Presentation.AnimateFadeOutSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnimateFadeOutSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_0000013D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.AnimateFadeOutSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


