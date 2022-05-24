Type: <>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Buff& buff, ProjectM.AbsorbBuff& absorbBuff)

		[instruction error - managed method being called is null]

		if (buff == 0)
		    System.Single absorbValue = absorbBuff.AbsorbValue
		    this.totalAbsorb = absorbValue
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.TargetInfoParentSystem/<>c__DisplayClass18_0& displayClass)
		this.pickedUnit = constant1
		System.Single totalAbsorb = displayClass.totalAbsorb
		this.totalAbsorb = totalAbsorb
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.TargetInfoParentSystem/<>c__DisplayClass18_0& displayClass)
		displayClass.pickedUnit = constant1
		System.Single totalAbsorb = this.totalAbsorb
		displayClass.totalAbsorb = totalAbsorb
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Buff buff = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbsorbBuff absorbBuff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(buff, absorbBuff) //(Buff& buff, AbsorbBuff& absorbBuff)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.TargetInfoParentSystem componentSystem, ProjectM.UI.TargetInfoParentSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TargetInfoParentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_0000103F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0 <>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0>()
		return


