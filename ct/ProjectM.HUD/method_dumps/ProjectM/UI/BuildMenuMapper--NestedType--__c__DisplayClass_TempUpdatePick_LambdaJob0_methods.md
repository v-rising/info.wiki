Type: <>c__DisplayClass_TempUpdatePick_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.UI.BuildMenuWallpaperOperation& operation)

		System.Boolean isHovered = .IsHovered()
		System.Boolean local5 = isHovered == False
		operation.Active = local5
		System.Single single = this.mousePos.z
		translation. = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass50_0& displayClass)
		this.<>4__this = constant1
		System.Single single = displayClass.mousePos.z
		this.mousePos.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass50_0& displayClass)
		displayClass.<>4__this = constant1
		System.Single single = this.mousePos.z
		displayClass.mousePos.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.BuildMenuWallpaperOperation buildMenuWallpaperOperation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(translation, buildMenuWallpaperOperation) //(Translation& translation, BuildMenuWallpaperOperation& operation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuMapper componentSystem, ProjectM.UI.BuildMenuMapper/<>c__DisplayClass50_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuildMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass50_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0 <>c__DisplayClass_TempUpdatePick_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0>()
		return


