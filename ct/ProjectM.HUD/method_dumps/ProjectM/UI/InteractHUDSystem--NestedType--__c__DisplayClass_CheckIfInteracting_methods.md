Type: <>c__DisplayClass_CheckIfInteracting


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void OriginalLambdaBody(ProjectM.EntityOwner& owner, ProjectM.SpellTarget& spellTarget)
		  = this.

		[instruction error - managed method being called is null]

		if (spellTarget != 0)

		    [instruction error - managed method being called is null]

		    if (spellTarget != 0)
		        this.interactingWithTarget = True
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void ReadFromDisplayClass(ProjectM.UI.InteractHUDSystem/<>c__DisplayClass9_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.interactor = constant1
		  = displayClass.
		this. = 
		this. = constant1
		this. = 
		Unity.Entities.Entity localControlledEntity = displayClass.localControlledEntity
		this.localControlledEntity = localControlledEntity
		System.Boolean interactingWithTarget = displayClass.interactingWithTarget
		this.interactingWithTarget = interactingWithTarget
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void WriteToDisplayClass(ProjectM.UI.InteractHUDSystem/<>c__DisplayClass9_0& displayClass)
		  = this.
		  = this.
		displayClass.interactor = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		displayClass. = 
		Unity.Entities.Entity localControlledEntity = this.localControlledEntity
		displayClass.localControlledEntity = localControlledEntity
		System.Boolean interactingWithTarget = this.interactingWithTarget
		displayClass.interactingWithTarget = interactingWithTarget
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.EntityOwner entityOwner = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(entityOwner, spellTarget) //(EntityOwner& owner, SpellTarget& spellTarget)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	System.Void ScheduleTimeInitialize(ProjectM.UI.InteractHUDSystem componentSystem, ProjectM.UI.InteractHUDSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractHUDSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting/ProjectM.UI.RunWithoutJobSystem_00000DC2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting <>c__DisplayClass_CheckIfInteracting = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting>()
		return


