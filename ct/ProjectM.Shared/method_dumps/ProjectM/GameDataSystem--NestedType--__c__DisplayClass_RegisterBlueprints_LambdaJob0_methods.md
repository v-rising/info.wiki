Type: <>c__DisplayClass_RegisterBlueprints_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.BlueprintData& blueprintData, ProjectM.RegisterPrefabEvent& registerEvent)
		blueprintData.DismantleFraction = constant4
		System.Boolean requiresSuccessfullPathfinding = blueprintData.RequiresSuccessfullPathfinding
		ProjectM.SequenceGUID invalidPlaceSequence = blueprintData.InvalidPlaceSequence
		ProjectM.SequenceGUID dismantledSequence = blueprintData.DismantledSequence

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass65_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.BlueprintData> blueprintHashLookupMap = displayClass.blueprintHashLookupMap
		this.dismantleResourceModifier = constant1
		this.blueprintHashLookupMap = blueprintHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass65_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.BlueprintData> blueprintHashLookupMap = this.blueprintHashLookupMap
		displayClass.dismantleResourceModifier = constant1
		displayClass.blueprintHashLookupMap = blueprintHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.BlueprintData blueprintData = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterPrefabEvent registerPrefabEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass65_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass65_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B67$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0 <>c__DisplayClass_RegisterBlueprints_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0>()
		return


