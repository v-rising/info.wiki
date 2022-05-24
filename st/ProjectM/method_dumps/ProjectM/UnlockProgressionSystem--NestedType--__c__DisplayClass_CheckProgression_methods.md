Type: <>c__DisplayClass_CheckProgression


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ProgressionTree progressionTreeTemp)
		this.progressionTree = progressionTreeTemp



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void ReadFromDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		this.progressionTree = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void WriteToDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.progressionTree = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.ProgressionTree progressionTree = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	System.Void ScheduleTimeInitialize(ProjectM.UnlockProgressionSystem componentSystem, ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnlockProgressionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression <>c__DisplayClass_CheckProgression = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression>()
		return


