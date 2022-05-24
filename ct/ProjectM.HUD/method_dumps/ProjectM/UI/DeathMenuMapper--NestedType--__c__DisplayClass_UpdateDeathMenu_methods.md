Type: <>c__DisplayClass_UpdateDeathMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.DeathMenu deathMenu)

		.NeedToDoThisBecauseOtherwiseWeGetInvalidILCodeException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void ReadFromDisplayClass(ProjectM.UI.DeathMenuMapper/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void WriteToDisplayClass(ProjectM.UI.DeathMenuMapper/<>c__DisplayClass21_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.DeathMenu deathMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	System.Void ScheduleTimeInitialize(ProjectM.UI.DeathMenuMapper componentSystem, ProjectM.UI.DeathMenuMapper/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeathMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu <>c__DisplayClass_UpdateDeathMenu = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu>()
		return


